# Deep evidence — Windows `CreateProcessAsUserW failed: 5`

Status: evidence pass updated 2026-08-09 UTC against the frozen 11,813-issue corpus plus current `openai/codex` issue/PR state.

## Executive decision

The frozen corpus contains **26** open issues whose serialized title/body contains the exact `CreateProcessAsUserW failed: 5` string.

They are not one duplicate family. The exact Win32 symptom appears after failures in different process-launch, identity, ACL, permission-state, packaging, runtime, and fallback layers.

The strongest currently demonstrated roots are below.

## Family A — packaged/MSIX PowerShell cannot be launched by the Windows sandbox

Canonical: **#35871** — Windows sandbox: `CreateProcessAsUserW` fails with error 5 when the resolved shell is the MSIX/Store build of `pwsh`.

Evidence:
- controlled shell matrix in #35871: Store/MSIX PowerShell fails while Windows PowerShell 5.1, `cmd`, and Git Bash succeed;
- same-version packaged-vs-unpackaged testing isolates packaging/location rather than PowerShell language behavior;
- the failure occurs before the command body runs;
- #36508 independently reproduced the same root on ARM64 and the reporter explicitly closed it as duplicate of #35871;
- #10090's original report and later controlled follow-ups resolve `pwsh` inside `WindowsApps`; replacing it with a non-packaged install removes the failure;
- #26803 explicitly changes from Store PowerShell to MSI and reports all failing commands working afterward.

High-confidence same-root action:
- **#26803 -> #35871**: duplicate candidate; same packaged shell boundary and same effective fix.
- **#10090 -> #35871 for the original report only**: same root, but the long thread later accumulates unrelated DLL/runtime/setup failures. Preserve those later reports before any closure.
- **#36508 -> #35871**: already reporter-verified/closed duplicate; useful external confirmation, although not one of the frozen 26 open rows.

Same family, more verification required:
- **#37592**: `pwsh` resolves through WindowsApps and error 5 reproduces, but the reporter sees failure in `unelevated` mode as well. #35871's controlled report narrowed one environment to elevated + packaged shell. Run a non-packaged same-version A/B before exact duplicate closure.
- **#25436**: thread contains many WindowsApps/MSIX confirmations, but the original body says PowerShell was MSI-installed and later comments include app-server/delegation behavior. Treat as mixed, not a wholesale duplicate.

Fix status: **OPEN / no verified fixing PR found for #35871**.
Searches for #35871, `WindowsApps pwsh`, Store PowerShell, and CreateProcessAsUserW+PowerShell did not locate a merged PR that implements packaged-shell detection/fallback. Do not close Family A.

Fix shape:
1. resolve the executable Codex will actually launch;
2. detect WindowsApps/MSIX/App Execution Alias targets that the sandbox identity cannot execute;
3. choose a compatible non-packaged shell when available;
4. return an actionable error naming the rejected shell and path if no fallback exists.

Regression:
- same PowerShell version packaged and unpackaged;
- elevated and unelevated sandbox modes;
- x64 and ARM64;
- verify command executes under the intended sandbox identity, not via silent unsandboxed fallback.

## Family B — bundled Node / `cua_node` runtime lacks sandbox execute ACLs

Canonical report: **#28753** — normal sandboxed shell works, but minimal `node_repl` startup fails with error 5 and breaks Chrome.

Strong supporting reports:
- **#27313**: ordinary shell commands work; only MCP/Node REPL/browser helper startup fails.
- **#27792** (closed, outside frozen 26): Chrome/native-host checks pass while `node_repl` exits with error 5; later comment independently reports normal shell works while Chrome/Computer Use helper startup fails.
- **#27987** contains a controlled comment separating a fixed WindowsApps shell layer from a still-broken Node REPL runner layer.
- **#28934/#29059** have matching Computer Use/Node REPL startup symptoms but not enough root-cause controls for exact duplicate closure.

Verified code fix:
- **PR #28943 — `[codex] Fix Windows sandbox runtime ACL refresh`**, merged 2026-06-18, commit `afbb69a2fb52d7cb9b2f4fa1c50948dcb6d5a029`.
- The PR states the exact cause: Desktop repaired read/execute ACLs for `%LOCALAPPDATA%\OpenAI\Codex\bin` but Computer Use launches bundled Node from `%LOCALAPPDATA%\OpenAI\Codex\runtimes`; `CodexSandboxUsers` could therefore fail to execute Node and `CreateProcessAsUserW` returned error 5.
- Fix: apply inherited read/execute ACL repair to both `bin` and `runtimes`.

Closure decision: **code-fixed family, but do not bulk-close every Node/Computer Use error-5 report**.

Reason:
- later reports prove additional Node/Computer Use roots: #29189/#29303 involve missing `sandboxPolicy`; #37029 is an `EPERM lstat` runtime/path permission failure; #37509/#37629 involve capture/runtime API failures.
- #28753 is a good closure-review candidate against #28943, but first establish the Desktop build/release containing that commit and verify no later same-root runtime-ACL reproduction on that build.
- #27313 is likely same family but should receive the same release/smoke confirmation.
- #27987 is mixed and should not be closed solely from #28943.

Regression:
- fresh Windows profile where runtime directories are newly extracted;
- verify sandbox identity RX/traverse on full runtime path;
- normal shell and minimal Node REPL smoke in the same session;
- Chrome and Computer Use discovery;
- upgrade path and clean-install path.

## Family C — sandbox account / credential / identity provisioning failures

Strongest frozen example: **#26896**.

Evidence includes failures such as `LookupAccountNameW failed: 1332`, `CreateProcessWithLogonW failed: 1326`, sandbox-user recreation, and machine-level Windows Sandbox/account problems. That is not the packaged-shell root.

Related but not proven identical:
- #29114: generic CodexSandboxUser failure with account/security checks.
- #30047: manually recreated/missing sandbox user plus helper/resource-path inconsistency.
- #19189: PowerShell and bash both fail inside the sandbox while escalated execution works, contradicting a PowerShell-only root.

Do not merge these until the failing identity/token stage and same remediation are proven.

## Family D — standalone helper/resource resolution

**#30047** contains inconsistent runner/helper/resource lookup across AppData, standalone versioned releases, and WindowsApps plus sandbox-user state.

This overlaps the already verified standalone resource/helper canonical **#28457 / #32655 family** from the main handoff. It must not be collapsed into #35871 merely because the final spawn reports error 5.

Action: verify whether #30047's first failing boundary is helper resolution or sandbox-account provisioning; split if both are independently present.

## Family E — permission profile/state drift

**#24739** is primarily a thread-state bug:
- Full Access starts as `approval_policy=never` / `danger-full-access`;
- after interruption/manual compaction, regenerated turn context becomes `on-request` / `workspace-write`;
- error 5 appears only after the session has silently entered the sandbox path;
- a new turn restores Full Access.

Canonical engineering boundary: permission/thread state persistence across abort/compaction/resume, not Windows process creation.

Do not dedupe to any error-5 sandbox family.

## Family F — Node ancestor traversal / ACL boundary

**#34872** proves Node fails on `lstat` of workspace ancestors because the sandbox grants the workspace but insufficient traversal/read-attribute access above it. The report also contains two independent secondary symptoms:
- WindowsApps `pwsh` error 5;
- Guardian/Responses-Lite automatic-review failure.

This issue is explicitly multi-root and requires split/epic treatment. Its main Node ancestor-traversal fix is not the #35871 shell fix and not PR #28943's runtime-directory ACL fix.

## Family G — machine-wide primary-token denial

**#37086** reports a machine-wide inability to open process tokens with `TOKEN_ASSIGN_PRIMARY`, including fresh UAC-elevated and highest-privilege scheduled-task processes. Both Codex sandbox modes fail because process-token assignment itself is denied.

This is not a packaged-shell or runtime-directory ACL duplicate. It needs OS/policy/security-product diagnosis plus a clearer Codex preflight/error.

## Family H — error decoding/rendering only

**#35958** explicitly does not report the underlying denial. It shows the unelevated backend rendering wrapped error `0xC0070005` as signed decimal `-1073283067` and labelling it a Win32 error instead of decoding low Win32 code 5 / `Access is denied`.

Keep separate from #35871. The same underlying denial can exercise both issues, but the engineering fixes are orthogonal.

## Family I — limited-access fallback routing

**#36614** occurs after Windows-native setup has already failed and the user selects `Continue with limited access`. Codex still attempts the unavailable sandbox, logs error 5, then succeeds through fallback.

Root: execution-route selection after known setup failure. Fix the state machine so limited-access mode chooses its supported path directly and reports the active security model.

Not a #35871 duplicate without shell-path evidence.

## Computer Use / browser reports that must remain split or verified

- **#28084**: upgrade can leave marketplace snapshot, cache pointer, native host, runtime ACL, and `@oai/sky` exports in mixed-version state. Multi-root updater transaction issue.
- **#28005**: in-app browser process fails with error 5, but no root-cause A/B is present.
- **#27987**: thread itself demonstrates multiple layers: WindowsApps shell alias, ACL setup, Node REPL runner, and bundled package-export failures.
- **#28934**: generic Computer Use helper startup; insufficient root evidence.
- **#29059**: Node REPL/Computer Use symptom only; insufficient root evidence.
- **#37629**: explicitly multi-defect: Computer Use capture service error, later `node_repl exec context not found`, bundled `@oai/sky` API mismatch, plus a separate elevated PowerShell error 5. Split required.
  Fresh 2026-08-09 comments independently confirm the bundled skill/runtime API mismatch (`sky.documentation` absent) and add a self-contradictory window-owner identity failure after discovery succeeds. These reinforce that the Computer Use roots are independent of the separate elevated PowerShell error-5 line.

## Incidental error-5 mentions — not duplicate candidates

- **#30905**: primary issue is missing `automation_update` capability injection. It states the local shell error is separate.
- **#24739**: primary root is permission-state drift after compaction.
- **#34872**: primary root is Node ancestor traversal plus separate Guardian failure; shell error is secondary.

## Generic rows still needing root evidence

Do not close these from symptom matching alone:
- #26186
- #26644
- #28339
- #29114
- #19189
- #25436 (mixed)
- #37592 (same-family candidate, controlled A/B needed)

## Maintainer action summary

1. Keep **#35871** as the packaged/MSIX PowerShell canonical; #26803 is the cleanest frozen duplicate candidate.
2. Treat **#28753 + PR #28943** as a separate runtime-ACL family; establish release containment and current smoke before closure review.
3. Keep sandbox-account/token, helper-resolution, permission-state, Node-ancestor, limited-access, and rendering roots separate.
4. Split multi-root threads (#25436, #27987, #28084, #34872, #37629) before any closure that would hide useful evidence.
5. Never use `CreateProcessAsUserW failed: 5` alone as a duplicate key.
