# Deep evidence — IDE extension `couldn't load its resources`

Status: evidence pass updated 2026-08-09 UTC against the frozen 11,813-issue corpus plus current `openai/codex` issue state.

## Executive decision

The frozen corpus contains five current reports with the exact visible startup screen:

`#37458 #37508 #37517 #37521 #37543`

The screen is a **30-second webview-ready watchdog fallback**, not a root-cause error. Do not duplicate-close these solely from the text `The extension couldn't load its resources`.

At least two independent roots are already proven, and a third compatibility/release-regression bucket remains unresolved.

## Family A — extension 26.803.41515 renderer/webview startup regression

Umbrella canonical: **#37458**.

Strong evidence:

- first broken version is repeatedly `openai.chatgpt 26.803.41515`;
- downgrade to earlier extension versions restores the sidebar without changing the machine/server/project;
- reproduces on native Windows and Remote-SSH/Linux;
- clean profile and signed-VSIX file/hash checks rule against a simple corrupt installation;
- the extension host activates and the failure is the renderer/webview failing to send `ready` before the watchdog.

### CSP warning is not yet a proven root

**#37517** is valuable because it identifies a shipped `data:font/woff2;base64,...` resource blocked by the webview CSP (`font-src 'self' https://*.vscode-cdn.net`). That is a real packaging/security-policy mismatch and should be fixed.

However, a controlled #37458 reproduction locally bypassed that CSP restriction and the same webview timeout remained. Therefore the current evidence does **not** prove that the font block causes the full startup failure.

Decision for #37517: **SAME_RELEASE_REGRESSION / CSP child**, not verified exact duplicate and not yet the single canonical root.

Acceptance:

1. Shipped webview resources comply with the extension's own CSP; no blocked font/resource warnings are produced.
2. The renderer reaches route mount and sends `ready` on native and Remote-SSH hosts.
3. A blocked non-critical font must not prevent the whole application from mounting.
4. The watchdog reports the actual unresolved startup gate rather than the generic resource screen.

### #37543 — strong release-regression duplicate review, root still unknown

#37543 provides a clean Linux Remote-SSH A/B:

- 26.803.41515 -> fails consistently;
- earlier versions -> work in the same server environment.

It does not identify a lower-level failing gate. A #37458 comment independently reports the same Remote-SSH/Linux regression and downgrade success.

Decision: **high-confidence duplicate-review candidate to #37458 as a release-regression umbrella**, but only if maintainers intentionally use #37458 to track the broad 26.803.41515 renderer-startup regression rather than a specific CSP root.

### Live #37458 delta — the umbrella is now explicitly mixed

Fresh 2026-08-09 comments add three different signals:

- Remote-SSH/Linux and Debian users again report that downgrade restores startup, strengthening the broad 26.803.41515 release-regression boundary.
- Deleting `auth.json` temporarily restores startup for one user, but the failure returns after a workspace change; another reproduction logs a post-login Statsig bootstrap error. This supports an account/identity-state startup path but does not prove the exact indefinitely-pending request root documented in #37521.
- A Windows comment reports multi-GB Desktop/app-server memory growth. That is unrelated to proving the webview-ready startup root and must not be absorbed into Family A.

Decision: keep #37458 as an umbrella only. Split or label the identity-state and unrelated memory comments before using #37458 for duplicate closure.

## Family B — pending account/identity requests deadlock startup

Canonical: **#37521**.

This is a separately demonstrated root and must not be closed into #37458/#37517 merely because the final screen matches.

Controlled network matrix:

- working proxy -> Codex starts normally;
- network requests fail quickly -> account lookup reaches error and the existing degraded/offline route mounts;
- proxy accepts TCP but leaves CONNECT pending -> account lookup never settles, routes never mount, `ready` is never sent, then the 30-second outer watchdog replaces the page with the generic resource error.

The key failure is timeout-budget mismatch:

- Statsig bootstrap has a bounded timeout/fallback;
- account identity and `/wham/accounts/check` can remain pending without a deadline/AbortSignal;
- the webview watchdog times out later but only replaces the HTML; it does not abort the stuck identity promises or transition to offline fallback.

Fix shape:

1. Give every startup-critical account/identity/network query a deadline shorter than the outer webview watchdog.
2. Abort pending requests on timeout and transition query state to a recoverable error.
3. Mount offline/degraded routes after timeout exactly as for immediate network rejection.
4. Reserve the outer watchdog as a final diagnostic guard and include the unresolved startup gate in its error.

Regression: simulate connect-success + indefinitely pending CONNECT/HTTP promise and assert the renderer still mounts degraded mode and sends `ready` before 30 seconds.

## Family C — old VS Code/macOS compatibility boundary

**#37508** uses macOS 11.7 and VS Code 1.101.2, with the same 26.803.41515 -> 26.727.40816 downgrade boundary.

This could be the broad Family A release regression, but the older host runtime creates an independent compatibility possibility. The issue specifically asks either for support or for Marketplace minimum-version gating.

Decision: **VERIFY BEFORE DUPLICATE**.

Needed evidence:

- reproduce 26.803.41515 and previous version on the same old host with renderer console/extension logs;
- identify whether the first failing primitive is the same webview-ready gate as current VS Code, a JS/Chromium feature unsupported by the old host, or package compatibility metadata;
- if unsupported by design, fix Marketplace/engine minimum requirements and user-facing compatibility error instead of treating it as a renderer bug.

## Historical #3801 is not a current canonical

#3801 (`VS Code Extension doesn't load`) was a 2025 mixed umbrella containing config syntax, auth, startup setting and other unrelated causes. A 2026 comment appended the new resource screen, but the maintainer had already closed the issue after the older causes were addressed.

Do not merge the 26.803.41515 regression into #3801.

## Fix status

Searches by #37517/#37521/#37543, `font-src`, and `Webview did not finish starting` found no merged public `openai/codex` PR proving these current extension failures fixed. The IDE extension implementation may also live outside the public Codex tree, so lack of a public PR is not proof that no deployment fix exists.

Current action: keep the family open until a newer extension build is A/B tested against the exact 26.803.41515 reproductions.

## Maintainer action summary

1. Use **#37458** only as the broad 26.803.41515 renderer/webview startup regression umbrella.
2. Keep **#37521** separate: pending account/identity bootstrap is a proven independent root.
3. Keep **#37517** as CSP/resource-policy evidence but do not claim CSP is the sole startup root; a controlled bypass did not restore startup.
4. #37543 is a strong duplicate-review candidate to the #37458 release-regression umbrella once root scope is stated clearly.
5. Verify #37508's old-host compatibility boundary before duplicate closure.
6. Never use the generic `couldn't load its resources` watchdog text as a duplicate key.
7. Treat the new #37458 auth-state evidence as SAME_EPIC with identity bootstrap until the actual pending/failed request is captured; do not convert it into an exact #37521 duplicate from the workaround alone.
