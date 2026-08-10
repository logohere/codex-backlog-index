# Five-group maintainer pilot

This pilot is intentionally small. It demonstrates the primary contribution: the backlog is already indexed and grouped so a maintainer can start from a coherent work area instead of manually searching thousands of issues.

No bulk closure is required for the pilot. The requested maintainer action is simply to spot-check the grouping, representative issue, and evidence/workflow fields.

## SESSION_HISTORY/app/STATE_OR_PERSISTENCE

- Indexed reports: **416**
- Representative issue: [#17540](https://github.com/openai/codex/issues/17540) — Windows app: older local threads disappear from sidebar and sidebar search after restart while still present on disk
- Curated/deep/manual evidence rows: **2**
- Needs-information/current-repro rows: **77**
- Evidence-backed close/already-closed rows: **1**
- Protected/verification rows: **2**

Pilot ask: spot-check the grouping and representative issue, then use ISSUE_INDEX.csv to review the group instead of rediscovering related reports one by one.

## PERFORMANCE_CRASH/app/PERFORMANCE

- Indexed reports: **209**
- Representative issue: [#25715](https://github.com/openai/codex/issues/25715) — Codex App is Unusable Slow with WSL as Agent environment
- Curated/deep/manual evidence rows: **1**
- Needs-information/current-repro rows: **29**
- Evidence-backed close/already-closed rows: **0**
- Protected/verification rows: **1**

Pilot ask: spot-check the grouping and representative issue, then use ISSUE_INDEX.csv to review the group instead of rediscovering related reports one by one.

## COMPUTER_USE_BROWSER/app/STATE_OR_PERSISTENCE

- Indexed reports: **205**
- Representative issue: [#37509](https://github.com/openai/codex/issues/37509) — [Windows] Computer Use screenshots fail with 0x80070424 under CodexSandboxOffline; launch_app times out
- Curated/deep/manual evidence rows: **1**
- Needs-information/current-repro rows: **26**
- Evidence-backed close/already-closed rows: **1**
- Protected/verification rows: **0**

Pilot ask: spot-check the grouping and representative issue, then use ISSUE_INDEX.csv to review the group instead of rediscovering related reports one by one.

## SANDBOX_EXECUTION/app/PROCESS_LAUNCH_PATH_FAILURE

- Indexed reports: **152**
- Representative issue: [#26896](https://github.com/openai/codex/issues/26896) — Windows sandbox: CreateProcessAsUserW failed: 5 - unfixable on Windows 11 Enterprise (Dell)
- Curated/deep/manual evidence rows: **21**
- Needs-information/current-repro rows: **1**
- Evidence-backed close/already-closed rows: **2**
- Protected/verification rows: **9**

Pilot ask: spot-check the grouping and representative issue, then use ISSUE_INDEX.csv to review the group instead of rediscovering related reports one by one.

## CONNECTIVITY_TRANSPORT/app/TRANSPORT_STREAM_FAILURE

- Indexed reports: **80**
- Representative issue: [#32297](https://github.com/openai/codex/issues/32297) — Built-in image generation repeatedly fails with network error after July 9 desktop update
- Curated/deep/manual evidence rows: **12**
- Needs-information/current-repro rows: **11**
- Evidence-backed close/already-closed rows: **6**
- Protected/verification rows: **5**

Pilot ask: spot-check the grouping and representative issue, then use ISSUE_INDEX.csv to review the group instead of rediscovering related reports one by one.

## What success looks like

If maintainers can inspect these five groups and quickly understand where reports belong, which issues are representative, which ones lack evidence, and which ones already have stronger closure evidence, the index is doing its job. Cleanup policy can be decided separately.
