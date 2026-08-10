# Deep evidence — memory/process/native-crash families

Status: evidence pass updated 2026-08-09 UTC against the frozen 11,813-issue corpus plus current `openai/codex` issue/PR state.

## Executive decision

Do not collapse reports that end in `memory allocation failed`, high RSS/commit, `Invalid string length`, `0xC0000409`, or process exhaustion.

The strongest investigated reports resolve into at least seven independent engineering boundaries:

1. per-thread/session/subagent MCP runtime fleets remain resident or are duplicated beyond a bounded baseline;
2. superseded stdio MCP runtimes/process handles are not deterministically shut down/reaped, leaking processes and pipe FDs;
3. one individual MCP child can run away to extreme commit independently of fleet count;
4. giant rollout/history payloads are materialized into contiguous JS/Rust strings or buffers and crash consumers;
5. legacy/older thread reconstruction can consume extreme transient memory even when the rollout is not itself hundreds of MiB;
6. Desktop prompt/startup failures can emit an allocation line as a terminal symptom of an attestation/runtime failure rather than a memory root;
7. Windows native `0xC0000409` heap/fast-fail regressions are a separate crash family, with Store-update restarts split again.

## Family A — MCP runtime fleets retained per thread/session/subagent

Operational canonical: **#30408 — `MCP server processes leak: per-thread processes never cleaned up (9+ GB RSS)`**.

Why it remains the best high-severity umbrella:

- original measurement: about 25 threads -> 133 MCP processes / about 9.3 GB RSS;
- current Windows, macOS, Linux and headless app-server reports reproduce repeated complete MCP/helper cohorts under one long-lived app-server;
- subagents/loaded threads multiply the configured local stdio fleet even when most tools are never called;
- current reports reach hundreds of children, multi-GB RSS, and process/FD exhaustion;
- August evidence still shows additional direct Node children appearing after merely loading/starting thread/subagent runtimes.

Important correction to the original wording: **not every surviving process is a permanent orphan and cleanup is not entirely absent**.

- #33531 captured stock Windows cleanup after `thread/unsubscribe`: complete MCP waves were terminated about 1800 seconds later.
- A July controlled test reported that loading an archived thread starts helpers and returning/re-archiving can release that cohort.
- Other evidence shows Desktop can keep background/sidebar threads subscribed, so the existing inactive+zero-subscriber unload condition may never become true for many visible-but-idle threads.

The durable defect is therefore bounded ownership/lifecycle, not simply "cleanup never runs": complete per-runtime fleets are created eagerly, old/idle/subagent fleets coexist for long periods, ownership is opaque, and the resource budget can be exhausted before residency/TTL cleanup catches up.

Strong same-family reports:

- **#20883** — project-scoped/shared MCP process pool proposal with repeated live black-box evidence on Desktop and headless app-server.
- **#21984** — proves configured MCP servers start eagerly even when the model never invokes a tool; separates tool availability from process admission.
- **#33531** — controlled Windows task/subagent -> complete MCP-suite timestamp correlation and delayed cleanup evidence.
- **#32797** — five retained Node/MCP batches, 147 `node.exe`, about 13.9 GiB working set under one app-server.
- **#29079** — Windows helper fleet accumulation to system memory pressure.

Related but not exact duplicate:

- **#29057** adds an independent user-safety/control failure: Stop/cancel becomes unresponsive once fleet pressure is severe. Keep that acceptance criterion separate even if Family A is the pressure source.

Fix shape:

1. Separate configured/advertised MCP capability from process admission.
2. Reuse a bounded pool where server semantics permit sharing; otherwise make per-runtime ownership explicit.
3. Start expensive stdio servers lazily/on demand where possible.
4. Release completed/subagent/inactive owners deterministically and cap overlap during the grace period.
5. Expose owner thread/session/generation, PID/process tree, last use, lease/TTL and teardown deadline in diagnostics.
6. Tie resource admission to OS process/FD/memory budget, not only logical thread count.

Regression: create N completed logical threads with K local stdio servers, then assert live process/FD/RSS returns to a bounded baseline without requiring an app restart.

## Family B — superseded stdio MCP runtime/process teardown leaks FDs

Canonical: **#26984 — `MCP stdio servers leak pipe fds + orphan child processes -> cumulative EMFILE`**.

This is narrower and more code-specific than Family A.

Evidence:

- parent Codex process reaches the macOS soft `NOFILE=256` limit with pipe FDs mapping directly to retained stdio MCP children;
- failure progresses to `Too many open files (os error 24)` on trivial spawn/open operations;
- later current stable reports reproduce on 0.144.3, 0.144.5, 0.145.0 and Linux 0.146 app-server;
- one controlled report shows 58 live stdio children x 3 parent-side pipe FDs = exactly 174 pipe FDs;
- simple Node stdio children that would exit on stdin EOF can remain alive because teardown does not reliably close/await the transport;
- partial MCP startup also needs rollback so a failed cohort does not retain half-created transports.

Relevant merged lifecycle history:

- **PR #19753**, merged 2026-04-28: added explicit stdio MCP process handles, `RmcpClient::shutdown()`, manager-level draining and process-group cleanup. This fixed demonstrated shutdown paths but did not eliminate later fleet/FD retention.
- **PR #29608**, merged 2026-06-23: explicitly swapped and shut down the superseded MCP manager on refresh because dropping an `Arc` was not a reliable shutdown boundary.
- **PR #30101**, merged 2026-06-25: pinned MCP runtimes to model steps so in-flight calls keep using the exact manager whose tools were advertised. Its documented lifetime rule says an old runtime remains while an in-flight step/request holds its `Arc`; publication moved to runtime snapshots.
- later #26984 analysis identifies a regression gap: the keep-alive half is tested, but no equivalent end-state assertion proves the superseded manager is eventually async-shut-down/reaped after the final holder releases it.

Decision: **OPEN; current evidence supersedes the older cleanup fixes**.

Do not collapse all Family A fleet retention into #26984. A correctly owned active/idling per-thread pool can consume too many processes without leaking an FD; #26984 requires a runtime that is eligible/superseded/closed but whose transport/process resources remain retained.

Acceptance:

1. Superseded runtime remains alive while a pinned in-flight step genuinely owns it.
2. After the final owner releases it, shutdown closes stdin, waits for graceful child exit, then terminates/kills the whole process tree within a bound.
3. Parent stdout/stderr/stdin pipe FDs close and return to baseline.
4. Cancelled/partially initialized clients receive the same deterministic teardown.
5. Repeated refresh/connector/subagent cycles do not grow parent FD count monotonically.

## Family C — one runaway MCP child consumes extreme commit

Canonical: **#33724 — single runaway Node MCP child reaches roughly 96-112 GB committed memory**.

This is explicitly **not** the same root as Family A/B.

Evidence:

- one `node.exe` child, not a fleet aggregate, grows to extreme committed memory and exhausts system commit;
- app-server later fails a small allocation and exits, but that is downstream pressure;
- the exact MCP package/server could not be attributed because Codex diagnostics lack child PID -> MCP server/runtime ownership;
- later large-allocation observations on the same machine are not sufficient to prove the same child or Codex ownership, and the reporter corrected over-attribution.

Decision: **NEEDS ROOT / resource-containment canonical, not duplicate closure**.

Engineering requirements:

- emit process ownership/command identity in safe diagnostics;
- monitor per-owned-child RSS/commit and growth rate;
- enforce platform-appropriate containment (for example Windows Job Object limits/termination semantics where safe);
- on abnormal child growth, terminate only the proven owned tree and preserve Codex/app-server health;
- identify the specific MCP server before assigning the application-level leak root.

## Family D — giant rollout/history payload full materialization

Canonical: **#22004 — `RangeError: Invalid string length` / giant rollout loading**.

Root family:

- Desktop/Electron and app-server paths materialize very large JSONL records/files or child stdout into contiguous strings/buffers;
- V8 hits its maximum string length around the giant-record boundary, while Rust/app-server paths can request allocations close to the full rollout size;
- image-heavy history is one common producer, but plain tool/patch output also reproduces the consumer failure.

Current evidence:

- >500 MB individual lines trigger `Invalid string length` / parser failures;
- later reports show 1+ GB and multi-GB rollout files, including image-generation payload duplication and giant patch records;
- some newer builds avoid the exact V8 crash on a 600+ MB rollout but fail the next request due to incompatible length, so producer/consumer limits remain unresolved;
- separate current Windows evidence shows an app-server trying to allocate approximately the full size of a roughly 9.8 GB rollout before `0xC0000409` exit.

This overlaps the image/history packet's loader-memory workstream but is not a duplicate of image retention: **any** record producer can create the giant materialization input.

Current post-snapshot evidence: **#37694** reports about 4.74 GiB across four image-generation-heavy transcripts, about 2,797 `image_generation_end` records, and `codex.exe` private memory rising from about 14.9 GB to 16.2 GB during restoration before a code-mode-host crash. This strengthens the giant-history consumer family, but the downstream code-mode-host crash is not yet proven to share the same failing allocation boundary. It is also not an exact duplicate of #37541, whose primary failure is Electron renderer OOM/recovery.

Acceptance:

1. Per-record and per-field persistence bounds prevent single JSONL items from reaching consumer string limits.
2. History loading/backfill streams or incrementally parses rather than materializing the entire rollout as one string.
3. Oversized legacy records are quarantined/truncated with an explicit recoverable marker.
4. Thread listing/navigation does not eagerly parse every giant payload.
5. Producer-side image/tool/patch records use references/bounded summaries instead of embedding unbounded blobs.

### Migration integrity warning — #37673

Post-snapshot **#37673** proves that the current `migrate-rollouts --apply` path can consume and omit valid records larger than 16 MiB, continue with later records, and still report the thread as migrated without a warning. The dropped shapes include image-bearing tool outputs and `compacted.replacement_history`.

Current-main source check confirms the 16 MiB cap and silent `line: None` omission path, plus dry-run eligibility without the full scan and unqualified `Migrated` success reporting. This is therefore source-verified, not only reporter-inferred.

Decision: **SEPARATE MIGRATION-INTEGRITY ROOT.** This is not a memory-crash duplicate, but it blocks treating rollout migration as a safe remediation for giant-history families until migration is lossless or explicitly fail-closed.

## Family E — legacy/older-session reconstruction causes extreme transient memory

Canonical candidate: **#26104**.

Evidence:

- older Windows chats became blank/unusable after an update;
- one affected rollout was 624 MB, but other affected sessions were tens of MB and still triggered very large transient commit/RAM waves;
- removing the single largest rollout did not make all affected sessions healthy;
- later builds reduced the peak from roughly 100 GB commit to lower but still multi-GB waves, indicating implementation movement without proof of a complete fix;
- forking/loading affected chats can trigger the same reconstruction pressure.

Decision: **SAME_EPIC with giant-history consumers, not proven exact duplicate of #22004**.

Why separate: #22004 has a direct giant-string/materialization boundary; #26104 includes legacy migration/reconstruction/state loading where a much smaller stored file can expand dramatically in memory. It needs per-phase memory instrumentation before assigning the same fix.

The later unexpected-close/state-corruption comments in #26104 should be split rather than treated as memory-root evidence.

## Family F — prompt-trigger Desktop crash with attestation timeout

**#31764** should be removed from any generic memory-allocation duplicate bucket.

Evidence:

- Desktop fails after any prompt with `attestation generation request timed out`, then a modest allocation failure and exit code `3221226505`;
- CLI works on the same machine;
- reinstall/AppX/data reset/SFC/DISM/reboot do not isolate a memory leak;
- after update, behavior changes toward startup failure.

Automated duplicate suggestion **#31489** is not an exact duplicate: #31489 fails before startup with a specific CPU/HW-capability mismatch (`HW capability found ... but requested ...`). The shared decimal exit code is only a Windows termination code, not a root cause.

Decision: **NEEDS CURRENT REPRO / attestation-runtime classification**. Do not use the allocation line as the canonical root until a dump/stack or bounded attestation-path A/B proves it.

## Family G — Windows native `0xC0000409` app-server heap/fast-fail regression

Canonical: **#31989**.

Verified exact duplicate:

- **#32361 -> #31989** is reporter-confirmed and already closed as duplicate.
- Both reproduce the same `0xC0000409` fatal exit at `codex+0xcc24cf1`; #32361 contributed repeat dump hashes, a bogus ~372 GiB allocation request with only ~689 MB process commit, and `RtlFreeHeap / FAST_FAIL_UNEXPECTED_HEAP_EXCEPTION` evidence.

Stronger current evidence in #31989:

- later Store package `26.721.4979.0` with bundled app-server `0.146.0-alpha.3.1` entered a deterministic crash loop;
- dumps identify `FAST_FAIL_UNEXPECTED_HEAP_EXCEPTION` in `RtlFreeHeap` on a Tokio worker;
- empty config and disabled plugins did not stop the crash;
- supported `CODEX_CLI_PATH` override to global 0.145.0 stabilized Desktop, strongly isolating a bundled 0.146.x runtime regression;
- 2026-08-02 package `26.727.6591.0`, bundled `0.146.0-alpha.9.2`, still reproduced two consecutive `0xc0000409` native crashes during in-flight custom exec calls;
- no fixing PR or commit was found by issue number, `RtlFreeHeap`, or `0xc0000409` searches.

Decision: **OPEN P0/P1 native reliability canonical; current reproductions override any generic release-age assumption**.

Do not merge merely by `0xc0000409`:

- **#31353** is a broader Desktop/extension-host/node_repl crash/hang report with multiple component signatures and no exact offset/root match.
- **#31583** is primarily silent full AppX container destruction/relaunch with no WER/dump; later comments contain several distinct triggers (history hydration, GPU loss, IAB teardown). It is a reliability umbrella/SAME_EPIC, not an exact heap-crash duplicate.
- **#34907** reports high CPU/UI freeze/KERNELBASE failures and some codex `0xc0000409` events at a different offset; root is not established as #31989's heap corruption.
- **#31764** has attestation/startup behavior and no matching native signature.

### Split the Store updater failure from #31989

#31989 explicitly contains a second independent failure mode: Store update discovery/staging can destroy/restart the active AppX container without a matching native crash.

Related canonical: **#27146** — `windows-updater.node` access violation during Store update check (`0xC0000005` at updater native module).

These updater/container lifecycle failures require separate engineering ownership from the `RtlFreeHeap`/0.146.x app-server crash. Do not close one when the other is fixed.

Native-crash acceptance:

1. Symbolicate the repeated heap/fatal dumps and identify the corrupting ownership/cancellation boundary, not only the detection point.
2. Stable Desktop can repeatedly initialize/resume/plugin-list/tool-call with bundled current app-server without `0xc0000409`.
3. App-server restart cancels/join-cleans previous initialization workers and owned resources before starting a replacement.
4. Bogus external/cache/catalog lengths are bounded before allocation.
5. Crash reporting preserves a dump/correlation and missing tool outputs are repaired as interrupted, not silently corrupting the thread.

## Family H — code-mode plugin probe / helper startup storm

Post-snapshot canonical: **#37672**.

This is distinct from the per-thread/session fleet and superseded-runtime teardown families:

- about 271 helpers appear inside one minute of Desktop startup;
- about 127 are `node_repl.exe` instances despite one declared server;
- multiple MCP entry-point variants for each plugin appear to launch in parallel and survive instead of collapsing to one winner;
- setting many plugins to `enabled = false` does not reduce the helper count, and a disabled macOS-only plugin still launches on Windows;
- full app-server teardown removes the entire child tree cleanly, so the measured defect is admission/probing/in-session lifetime rather than exit cleanup.

Related evidence: #37401 shows plugin scanning despite every named plugin being disabled; #37402 shows whole-fleet kill/respawn churn and wrapper re-resolution. #37453/#37426 instead remain better evidence for Family A thread/subagent ownership. The latest #29079 comment is an impact umbrella because its repeated sidecar shapes can fit more than one admission path.

Decision: keep #37672 separate from #30408/#26984 until source ownership proves the same spawn/admission path.

Public-code boundary: searches of `openai/codex` did not expose the code-mode host/plugin-probe implementation, so do not overstate the exact source path from process observations alone.

## Maintainer action summary

1. Use **#30408** as the operational MCP fleet/lifecycle umbrella, but describe the defect as unbounded/eager ownership and delayed residency rather than claiming cleanup never runs.
2. Keep **#26984** separate for superseded stdio runtime teardown, retained child processes, and parent pipe-FD growth; prior lifecycle fixes do not close the current end-state leak.
3. Keep **#33724** as `NEEDS ROOT`: one runaway MCP child at extreme commit is not the same failure as a large retained fleet. Add PID-to-owner attribution and per-child containment before duplicate assignment.
4. Use **#22004** for giant rollout/history materialization limits across JS/Rust consumers. Image retention is one producer, not the only root; loaders still need bounded/streaming legacy-file handling.
5. Keep **#26104** at SAME_EPIC with giant-history consumers until legacy reconstruction/migration memory is instrumented well enough to prove the same fix boundary.
6. Remove **#31764** from generic memory-allocation duplicate buckets; its attestation/startup path needs a current repro and runtime classification.
7. Keep **#31989** as the current Windows `0xC0000409` native heap/fast-fail reliability canonical; #32361 is a verified exact duplicate, while #31353/#31583/#34907 remain broader or different-signature reports.
8. Split Store updater/container destruction from #31989's heap corruption; use **#27146** for the `windows-updater.node` access-violation/update-check family.
9. Never use `memory allocation failed`, high RSS/commit, `Invalid string length`, or a Windows exit code alone as a duplicate key; require the measured producer/consumer/process boundary.
10. Keep **#37672** as a separate code-mode startup/probe-storm canonical until its spawn path is proven identical to #30408; clean exit teardown does not make it a superseded-runtime leak.
11. Use **#37694** as current supporting evidence for image-heavy history restoration memory amplification, but keep app-server loader, renderer OOM, and code-mode-host crash signatures separate.
12. Treat **#37673** as a migration-integrity blocker: do not recommend bulk `migrate-rollouts` repair for oversized histories until omitted-record handling is lossless or fail-closed.
