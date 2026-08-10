# Deep evidence — MCP `connection closed: initialize response`

Status: evidence pass updated 2026-08-09 UTC against the frozen 11,813-issue corpus plus current `openai/codex` issue/PR state.

## Executive decision

The frozen corpus contains **17** open issues whose serialized title/body contains the exact `connection closed: initialize response` text:

`#5619 #6020 #10325 #11308 #16229 #17024 #17068 #18995 #19372 #19582 #20183 #22461 #22856 #24070 #24439 #31145 #36685`

These are not one duplicate family. The terminal handshake error is a wrapper around failures before, during, and even after MCP initialization.

At least these engineering roots are demonstrated: Streamable HTTP protocol/session negotiation, strict stdio framing, Windows launcher/shim resolution, Codex-side stdio initialization lifecycle, plugin path-placeholder resolution, native macOS runtime compatibility, IDE/ACP forwarding, plus product/diagnostic requests and incidental warnings.

## Family A — Streamable HTTP initialize/initialized interoperability

### Historical fixed subcase: HTTP 204 on initialized notification

**#5208** (closed, outside frozen 17) is a verified historical fix and should not be used as a generic canonical for later handshake failures.

Verified fix:
- PR **#5542** (`[MCP] Update rmcp to 0.8.3`), merged 2025-10-24, commit `abccd3e367296462c15cce54e2dea5f71b1ebfde`.
- PR body explicitly states the dependency update accepts HTTP **204** for MCP initialize notifications instead of only **202**, fixing #5208.

Later failures are not automatically regressions of that exact bug.

### Current protocol-negotiation / initialized-stage reports

**#5619** is the strongest protocol-compatibility canonical.

Evidence:
- fresh 2026 reproduction shows Codex requests protocol `2025-03-26` while the server returns `2024-11-05`;
- manual sequence `initialize -> notifications/initialized -> tools/list` succeeds against the same endpoint;
- Codex instead closes at/after the initialized notification;
- the later reproduction occurs long after #5208/#5542, so the old 204-status fix is insufficient.

**#21903** (not one of frozen 17, but high-value supporting current report) is a related Streamable HTTP interoperability case with a different edge:
- direct initialize succeeds and returns SSE;
- direct `notifications/initialized` receives HTTP 202;
- Codex/RMCP still closes at initialized;
- `mcp-remote` also receives an HTTP 400, suggesting exact session/header/request-shape interoperability rather than the old 204-vs-202 bug.

Decision: SAME_EPIC, not proven exact duplicates. Preserve protocol-version negotiation and request/session-shape subcases until the same failing request and fix are demonstrated.

## Family B — stdout contamination / strict stdio JSON-RPC framing

The broad **#6020** thread contains several unrelated failures, but one repeatedly demonstrated root is MCP servers writing non-JSON diagnostics to stdout.

Strong external confirmation comes from **#18486** (outside frozen 17): a Unity MCP server worked directly, while Codex Desktop closed the transport when the server emitted a status/debug line on stdout before the JSON-RPC response. Moving diagnostics to stderr restored native Codex MCP calls.

Decision:
- do not use #6020 as a single engineering canonical; it is a historical umbrella with Node-version, deprecated endpoint, auth, npm-cache, env, and stdout-contamination cases;
- for stdout contamination, the fix boundary is server compliance plus better Codex diagnostics identifying the first non-JSON stdout line/byte rather than generic `Transport closed`.

## Family C — Windows stdio launcher/shim resolution

Canonical candidate: **#16229**.

Evidence:
- on Windows, MCP launch through `corepack`/`npx` fails;
- replacing the launcher/shim path with absolute `node.exe` plus the exact server script succeeds;
- the same MCP server works with another official MCP client;
- this isolates process launch / `.cmd` / shim handling rather than server protocol logic.

No merged PR or commit was located by issue/launcher searches that proves #16229 fixed.

Do not merge **#18995** into this family merely because both are Windows stdio:
- #18995 uses Laravel Boost/PHP;
- manual stdio works;
- absolute PHP path and longer timeout do not fix Codex;
- Streamable HTTP works as a workaround.

The different remediation disproves an exact launcher-shim duplicate at current evidence quality.

## Family D — Codex-side stdio initialize/startup lifecycle

Canonical: **#17024**.

Why canonical:
- Linux local stdio server starts correctly;
- exact manually spawned environment can complete initialize and tools/list quickly;
- Codex can fail without ever delivering a protocol request or can reach a broken-pipe/closed initialize path;
- later app-server reproduction shows startup/init activity occurring too late or during teardown (`failed to initialize MCP client during shutdown`), which points to connection-manager initialization lifecycle rather than executable lookup.

Do not automatically merge #18995 or #31145:
- #18995 has a healthy manual protocol path but Windows/PHP-specific host behavior and no proven same failing lifecycle stage;
- #31145 only proves the server process stays running manually, not that a manual MCP handshake succeeds, and its attached `codex doctor` reports `config.load` failure plus provider reachability failure. It needs a bounded protocol probe before root assignment.

## Family E — stale closed stdio client retained after a healthy session

This is a different lifecycle bug from startup/initialize.

Best canonical outside the frozen exact-initialize rows: **#16899**.

Evidence:
- MCP works initially, then all later calls in the same long-lived session return `Transport closed`;
- fresh `codex exec` processes against the same servers continue to work;
- independent minimal repro in #18977 makes a stdio server exit after one successful call: installed Codex reuses the dead client and the second call fails;
- community code analysis identifies a cached closed `RunningService` remaining in `ClientState::Ready` and validates a one-reconnect/no-replay fix locally;
- 2026-07-26 evidence reports the failure still reproducible against then-current `origin/main`.

Current-source check on 2026-08-09 found no `ServiceError::TransportClosed` recovery handling in the public Codex tree and no merged PR found by issue/TransportClosed searches.

Decision: keep this family open. Never merge startup-handshake issues into it unless the server first initialized successfully and the retained client later died.

## Family F — Claude/plugin MCP path placeholder is passed literally

Canonical: **#19582**.

Root:
- Claude-compatible plugin MCP manifests use `${CLAUDE_PLUGIN_ROOT}` or equivalent root placeholders;
- Codex passed the placeholder literally in MCP command arguments and launched from the user's cwd;
- the child therefore tries to load a path containing the literal variable token and exits before initialize.

Strong later reproduction in #19582 shows the same problem with context-mode on Codex 0.130.0 and confirms no `CODEX_*`, `CLAUDE_*`, or `PLUGIN_*` root variable was provided to the MCP child.

Related **#19372** is SAME_EPIC, not exact duplicate:
- #19372's broader product bug is that Codex auto-imports/mirrors Claude marketplaces and attempts to run Claude-only plugins without explicit user selection/compatibility gating;
- fixing root-placeholder expansion would make some imported plugins runnable but would not answer whether they should have been auto-discovered/activated;
- disabling auto-mirroring would avoid some failures but would not fix explicitly installed cross-runtime plugin manifests.

Current fix status:
- PR #19705 injects `PLUGIN_ROOT`/`CLAUDE_PLUGIN_ROOT` for **plugin hooks**, not MCP child command/args, so it does not prove #19582 fixed.
- PR **#36796**, merged 2026-08-03, adds Agent Plugins v1 `mcp.json` parsing and expands **`PLUGIN_ROOT` and `PLUGIN_DATA`** for that schema.
- #36796 does not state compatibility expansion for `${CLAUDE_PLUGIN_ROOT}` in legacy/Claude `.mcp.json`; #19582 remains open and no linked fixing PR was found.

Recommendation: keep #19582 open; add shared plugin-MCP root normalization that supports the intended portable placeholder(s), sets deterministic cwd, and reports unresolved placeholders before spawn.

## Family G — native macOS Computer Use helper dies before MCP initialize

Frozen report **#20183** is not an MCP protocol bug. The bundled native Computer Use helper exits at dynamic-link/load time on an older supported macOS runtime, so Codex only sees the generic initialize connection closure.

A later related regression was independently proven in **#32032**:
- Computer Use helper `26.708.1000366` on macOS 15.x imported missing Swift concurrency symbol `_swift_task_addPriorityEscalationHandler`;
- maintainer stated a hotfix was being prepared;
- users then verified Desktop `26.707.51957`, plugin `1.0.1000387`, helper `26.710.1000387` successfully performed `list_apps`, `get_app_state`, and a real click; #32032 is closed.

Do not infer that **#20183's older macOS 14 compatibility boundary** is fixed from the macOS 15 hotfix. #20183 needs a direct current build smoke on the originally affected OS/runtime before closure.

**#22856** is mixed:
- original reporter says the startup warning appears although Computer Use can still be used, suggesting a warning/state/duplicate-init UX bug;
- later comment attaches the separate macOS Swift-symbol crash root.

Preserve/split before closure.

## Family H — IDE/ACP integration loses an otherwise healthy MCP

Canonical candidate: **#22461**.

Evidence:
- in PyCharm AI Chat/ACP, Codex reports MCP startup failure;
- backend logs show successful initialize and tools/list;
- same setup works outside the IDE;
- therefore the failure boundary is IDE/ACP integration/session forwarding after a healthy server handshake, not the MCP server itself.

Do not dedupe to CLI startup issues.

Related broader IDE MCP configuration/exposure issues such as #6465 also contain multiple roots (config source, PATH/env/cwd, project vs user config, old conversation tool snapshots). Keep them separate unless the same ACP forwarding state is demonstrated.

## Product/diagnostic issues — not handshake bug duplicates

**#24070** — product request to suppress non-fatal startup warnings. The MCP warning is only an example.

**#24439** — product/DX request for bounded `codex mcp check <server>` diagnostics that separately report config, spawn, initialize, initialized notification, tools/list, and stderr/stdout. This issue exists precisely because many roots collapse into the same generic error.

These should stay in product/docs/DX queues, not duplicate-closure queues.

## Incidental/non-MCP primary issues

**#10325** — primary regression is first-message context use. Reporter removed all MCPs and the context problem remained. MCP startup warning is incidental.

**#17068** — primary issue is ChatGPT/backend 503/service availability. Firecrawl MCP warning is incidental.

Do not count either as evidence for an MCP initialize root.

## Insufficient-evidence exact-string rows

**#11308** — Playwright MCP on macOS is configured as `npx @playwright/mcp@latest --extension` and reportedly worked a few days earlier, but the report contains only the generic initialize-close wrapper. There is no captured child stderr/stdout, package-version pin A/B, manual MCP initialize probe, or browser-extension state. Keep `NEEDS_EVIDENCE`; `@latest` package drift is plausible but not proven.

**#31145** — manually keeping `mcp-nixos` running proves process startup only, not a successful MCP handshake. Its attached `codex doctor` also reports config-load and provider-reachability failures. Require a direct `initialize -> notifications/initialized -> tools/list` probe with captured stderr/stdout before assigning it to launcher, framing, or Codex lifecycle.

**#36685** — current CodeGraph report contains only the terminal `connection closed: initialize response` text and no MCP config, child diagnostics, transport, or control client. Keep `NEEDS_EVIDENCE`; it is not safe to attach to any family from the symptom alone.

## Maintainer action summary

1. Use **#5619** for current Streamable HTTP initialize/initialized interoperability; keep the historical #5208/PR #5542 204-status fix scoped to that exact old subcase.
2. Do not use **#6020** as a generic canonical. Split stdout-contamination cases and improve diagnostics to surface the first non-JSON stdout byte/line.
3. Keep **#16229** as the Windows launcher/shim candidate; do not merge #18995 without the same failing launch boundary and remediation.
4. Use **#17024** for Codex-side stdio initialization lifecycle; #31145 still needs a bounded protocol probe before root assignment.
5. Keep **#16899** as the separate post-success stale-client/`Transport closed` family; startup failures are not duplicates unless the client first initialized successfully.
6. Keep **#19582** open for plugin MCP root-placeholder normalization; #19372 is broader auto-import/compatibility behavior, and PR #36796 does not prove legacy `${CLAUDE_PLUGIN_ROOT}` compatibility fixed.
7. Treat **#20183** as an older-macOS native-helper compatibility boundary requiring a direct current smoke; split #22856's warning/state behavior from its later Swift-symbol crash evidence.
8. Keep **#22461** in IDE/ACP forwarding/integration, not CLI MCP startup triage.
9. Keep #24070/#24439 as product/diagnostic work and #10325/#17068 as incidental MCP warnings rather than handshake bug evidence.
10. Keep #11308/#31145/#36685 at `NEEDS_EVIDENCE` until the failing transport stage is measured; never dedupe from `connection closed: initialize response` alone.
