# Deep evidence — remaining normalized-title groups

Status: evidence pass 2026-08-09. This packet closes the review of the frozen `TITLE_SIMILARITY_QUEUE.csv` groups not handled in dedicated packets.

Title similarity is discovery only. Each group below is classified from body/stack/source/issue-history evidence.

## JavaScript main-process error — #19783 / #19794

Same title, different roots.

- **#19783**: `RangeError: Invalid string length` while consuming child stdout in the workspace/root process path. This is a large-string/output consumer failure and belongs with giant-materialization/output-bound work.
- **#19794**: `Connection for host ID local not found` while reading Chronicle sidecar control state and updating the tray icon during startup.

Decision: **KEEP_SEPARATE**. The shared Electron crash dialog is not a root.

## Apply Patch Bug — #17517 / #35893

- **#17517**: Linux CLI/functions `apply_patch` bridge returns ENOENT while the resolved shell `apply_patch` executable exists and succeeds with the same patch.
- **#35893**: Windows App sandbox wrapper can create but fails updating via `apply_patch`; direct sandboxed PowerShell editing works and CLI does not reproduce.

Decision: **SAME_EPIC / KEEP_SEPARATE**. Both concern patch-tool bridge/wrapper reliability, but platform and failing wrapper boundary differ.

## Generic `bug` — #30200 / #35159

- **#30200**: screenshot-only Windows App report; no textual failing primitive.
- **#35159**: Windows App reportedly consumes all 96 GB RAM and freezes after product updates; no process attribution or measured producer is supplied.

Decision: **NEEDS_EVIDENCE** for both. They are not duplicates.

## Generic `Codex BUG` — #28089 / #31752

- **#28089**: Free-plan usage-limit reset date remains far in the future after the expected reset window.
- **#31752**: extension crash with bundled plugin-manifest validation warning `prompt must be at most 128 characters` for `ngs-analysis`.

Decision: **KEEP_SEPARATE**.

## Plugin-manifest startup crash — #30360 / #30383 / #31752

Canonical candidate: **#30360**.

#30360 isolates VS Code startup failure on 26.623.42026 with bundled `template-creator` manifest `interface.defaultPrompt: maximum of 3 prompts is supported`; cache/config/version rollback attempts do not remove the runtime plugin failure.

#30383 reports Desktop macOS crash on the same 26.623.42026 release and the same bundled invalid-manifest family (`template-creator` max prompts and `ngs-analysis` prompt length). A Windows comment confirms the shipped `template-creator` manifest actually contains four prompts, but Windows treats it as a warning rather than a crash.

#31752 later crashes with the `ngs-analysis` over-128-character prompt warning; the duplicate bot points directly to #30383.

Decision: **#30383/#31752 DUPLICATE_REVIEW -> #30360**, not automatic closure. The shipped manifest/schema mismatch is common, but platform-specific fatality and exact crash signal must be preserved.

**#30594** is a generic intermittent Windows crash screenshot without the manifest stack: **NEEDS_EVIDENCE**, not part of this family from title alone.

## `Codex crashed` — #29118 / #35326

- **#29118**: extension process unavailable because config contains unknown feature key `thread_tools`.
- **#35326**: backend Responses request returns 503 with `auth error code: biscuit_baker_service_me_circuit_open` during a service outage.

Decision: **KEEP_SEPARATE**.

## Dictation `No active organization found` — #21927 / #22175

Canonical candidate: **#21927**.

Both reports reproduce Codex Desktop dictation recording successfully, then `/backend-api/transcribe` returns HTTP 400 `{"detail":"No active organization found"}` while ordinary account/chat functions remain healthy. They span Windows and macOS, and local app/auth resets do not fix the transcription path. #22175's duplicate bot points to #21927, and later macOS evidence repeats the same backend endpoint/error after successful `account/read`.

Decision: **#22175 STRONG_DUPLICATE_CANDIDATE -> #21927**.

## Generic `Codex hung` — #18939 / #21797

- **#18939**: any prompt stays Working for 8+ minutes; no lower error.
- **#21797**: a huge OCR/image workload hangs for hours, then a simple follow-up also hangs in the same session.

Decision: **NEEDS_EVIDENCE**. The second has a heavy-workload/state trigger that the first does not.

## Context-window exhausted — #12790 / #14310 / #31535 / #36456

Current source has a structured `ContextWindowExceeded` error whose exact user text is `Codex ran out of room in the model's context window...`. Compaction code also has explicit handling for this structured error.

All four therefore share the **same error class**, but their missing-prevention root is unproven:

- #12790: sparse Spark `exec` case.
- #14310: generic gpt-5.3-codex case.
- #31535: App user expected compaction to keep the long thread usable.
- #36456: Spark CLI user explicitly expects automatic compaction.

Decision: **SAME_ERROR_CLASS**, not duplicate closure. For #31535/#36456 collect compaction feature state, token counts, prior compaction events and whether compaction itself failed.

## Reset credit consumed but usage not reset — #31450 / #31532 / #31575

Canonical candidate: **#31532** because it contains the strongest backend-state evidence.

A #31532 commenter records a reset credit consumed (`availableCount=0`), `account/rateLimits/read` briefly showing weekly `usedPercent=0`, then a fresh app-server 1–2 minutes later reverting to `usedPercent=99` while the credit remains absent. Browser/App agree with the reverted state, supporting backend reconciliation/persistence rather than UI cache.

#31575 reports the same consumed-credit/no-weekly-reset invariant and its duplicate bot points to #31532/#31450.

#31450 is earlier and reports two reset credits consumed without restoration, but its discussion later contains an unrelated commenter who retracts a separate usage interpretation and attributes their own stalls to Defender. Preserve only the original reset-credit report.

Decision:

- **#31575 STRONG_DUPLICATE_CANDIDATE -> #31532**.
- **#31450 DUPLICATE_REVIEW -> #31532**.

A later global reset is not proof that reset-credit persistence was fixed.

## Computer Use plugins unavailable — #28255 / #28775 / #29105 / #29137

Canonical candidate for the concrete Windows runtime failure: **#29137**.

#29137 records missing native-host registry entry, untrusted privileged native pipe bridge, failed kernel-asset path creation, and later a newer-build reproduction where Node REPL/browser initialization fails before supplied JS with `failed to write kernel assets ... os error 3`.

#29105 has the same generic unavailable UI; a #29137 reporter posts the same native-host/kernel-assets evidence into #29105, but the original #29105 body is generic.

Decision: **#29105 DUPLICATE_REVIEW -> #29137**.

Keep adjacent roots separate:

- **#28255**: unavailable Computer Use/Chrome marketplace/runtime offering with no local disable flag — entitlement/rollout path remains plausible.
- **#28775**: workspace dependency reinstall fails and both browser/computer-use tools disappear — dependency installation/repair path.

Those are **SAME_EPIC**, not proven duplicates of #29137.

## Long `Conversation interrupted` title — #28547 / #31701

These use the same generic abort notice analyzed in `DEEP_EVIDENCE_INTERRUPTION_RETRY_LIMIT.md`. Neither captures the actual abort reason.

Decision: **NEEDS_EVIDENCE** for both.

## Cybersecurity policy notices — #23959 / #24573 / #34306 / #34336

Current source exposes typed `CodexErrorInfo::CyberPolicy`; upstream cyber-policy errors are mapped to that type, and TUI renders a dedicated Trusted Access notice.

These reports therefore share a **SAME_ERROR_CLASS**, not necessarily one false-positive root. Their underlying prompts/workloads differ, and policy decisions may be request-specific.

Decision: **SAME_ERROR_CLASS / POLICY_REVIEW**, no duplicate closure from the notice text.

## Generic `Error` — #27668 / #30307

#27668 is already evidence-linked to the June 11 service-degradation incident in the stream-connectivity packet. #30307 is a custom API endpoint/model-behavior/context complaint with no matching service incident.

Decision: **KEEP_SEPARATE**.

## `Failed to update connection` — #20143 / #26193

- **#20143**: Codex App SSH server connection fails while other SSH tooling succeeds.
- **#26193**: Remote Control/Control Other Devices record cannot be re-added after revocation between Macs.

Decision: **KEEP_SEPARATE**; unrelated connection subsystems.

## Chinese UI localization — #29202 / #29204

Same author, created three minutes apart, same zh-CN localization request, but one is labeled App and the other Extension and uses different issue templates.

Decision: **SAME_EPIC**, not forced duplicate; implementation surfaces may differ.

The later exact duplicate-submission pair #30022/#30025 is handled separately.

## Restore 5.3-codex model — #26183 / #29010

Both ask for exactly the same product outcome: restore 5.3-codex as a selectable model. #26183 provides the detailed performance/quota rationale; #29010 is the later minimal App request.

Decision: **#29010 STRONG_DUPLICATE_CANDIDATE -> #26183** at product-request level.

## `Quota exceeded. Check your plan and billing details.` — #17042 / #20786

Current source maps this exact text to structured `QuotaExceeded`.

- #17042: API-key account with claimed unused prepaid balance.
- #20786: Free App subscription.

Decision: **SAME_ERROR_CLASS**, not duplicate; entitlement/billing systems differ.

## 5-hour usage window missing — #32840 / #34402

Same author and same exact title. #32840 is a detailed CLI/Plus report; #34402 is a later App issue with essentially no diagnostic body.

Decision: **DUPLICATE_REVIEW #34402 -> #32840**. Preserve cross-surface rendering differences if maintainers determine App and CLI use separate status implementations.

## Usage-credit restoration requests — #32921 / #32932

Same author and title, but distinct incidents:

- #32921: review-only/stop instructions ignored, 94 spawned subagents, usage restoration requested.
- #32932: prohibited PR close/cherry-pick/rebase workflow damaged repository lineage, followed by troubleshooting usage.

Decision: **KEEP_SEPARATE**. They may share a support/metering workflow but not the same product incident.

## `timeout waiting for child process to exit` — #10070 / #18462

Current protocol documents this error as the timeout returned by `run_command_stream` when a spawned child process fails to exit within its bounded wait. Historical issue discussion, however, repeatedly correlates the user-visible symptom with reconnect loops and proxy/TUN/routing changes; workarounds differ across users.

#18462 explicitly says a proxy `.env` workaround stops repeated reconnect/timeouts. #10070 accumulated WSL proxy, TUN, Tailscale/GoodbyeDPI and WebSocket-disabled-provider workarounds, while an OpenAI maintainer noted that the observed connection termination itself was not understood at the time.

Decision: **SAME_ERROR_CLASS / UMBRELLA**, not duplicate closure. Capture the child command, its parent operation, exit state, transport/reconnect event and proxy environment.

## Reset card cannot be used — #37203 / #37205

Same author, same Feedback ID, same issue title and same 20x Pro reset-card failure, created 76 seconds apart.

Decision: **#37205 STRONG_DUPLICATE_CANDIDATE -> #37203** at submission/incident level. #37203 itself remains **NEEDS_EVIDENCE** because the root is screenshot-only.

## High-demand notice / July 25 503 auth circuit — #25273 / #35320 / #35326

Current source maps `We're currently experiencing high demand...` to structured `InternalServerError`.

#25273 is a May 30 generic high-demand report with no lower-level response code: **SAME_ERROR_CLASS** only.



#35320 and #35326 are different: both occur on July 25 within minutes and expose the exact Responses 503/auth failure `biscuit_baker_service_me_circuit_open`, with Cloudflare rays from NRT/SIN; #35326 discussion explicitly notes the affected services are down.

Decision:

- **#35320 — date-scoped service incident canonical candidate**.
- **#35326 STRONG_DUPLICATE_CANDIDATE -> #35320**.

Do not merge the May 30 generic InternalServerError into the July 25 auth-service incident.

## Refresh token already used — #12755 / #17340 and historical #9634

Current login source renders the exact message for a reused ChatGPT refresh token.

Historical #9634 was a broad auth thread. Maintainer comments identified multiple distinct paths over time: older concurrently running clients, cross-surface extension/app behavior addressed by PR #11802, unsupported multi-account auth-file swapping, and later reports that maintainers explicitly said were likely different and should be filed separately. Maintainers believed the known root fixed in 0.117.0.

#17340 reproduces on 0.118.0 and the reporter explicitly calls it a recurrence of #9634. Later evidence describes a different multi-host pattern: logging into the same account on one host appears to invalidate refresh tokens on other hosts, with no concurrent Codex process on the failing host. That path was not proven covered by PR #11802.

#12755 reports the same message while exercising Atlassian MCP, and re-login/auth-file reset workarounds help, but it does not isolate whether the trigger is ChatGPT auth or MCP/OAuth lifecycle.

Decision: **SAME_ERROR_CLASS / NEEDS ROOT** for #12755/#17340. Do not close them into historical #9634 solely from the message; #17340 is evidence of post-0.117 recurrence with a potentially different multi-host token-rotation boundary.

## Maintainer action summary

1. Keep generic crash/bug/hung titles separated unless the stack/root matches.
2. Review plugin-manifest crashes #30383/#31752 against #30360.
3. Close-review #22175 -> #21927, #31575 -> #31532, #29010 -> #26183, #35326 -> #35320, and #37205 -> #37203 at their stated evidence level.
4. Review #31450 -> #31532, #29105 -> #29137, and #34402 -> #32840 before closure.
5. Keep context-window, quota, cyber-policy, child-timeout and refresh-token strings as typed/error-class evidence, not global duplicate keys.
6. Keep surface-specific i18n, Remote Control/SSH, and Computer Use dependency/entitlement roots separate when implementation boundaries differ.


## Exhaustive closure pass additions — 2026-08-10

### Dictation `No active organization found`

**#22136 -> #21927** is promoted to **STRONG_DUPLICATE_CANDIDATE**. #22136 reproduces Codex Desktop dictation on Windows against the same transcription path with the exact HTTP 400 `No active organization found` backend failure. This matches the root/fix boundary already established by #21927 and the cross-platform #22175 duplicate.

### July 25 auth/high-demand service incident

**#35328 -> #35320** is promoted to **STRONG_DUPLICATE_CANDIDATE**. It uses the same App build 26.721.41059 and reports the exact 503 `biscuit_baker_service_me_circuit_open` / high-demand failure roughly 22 minutes after #35320. The authority is the date-scoped July 25 service incident, not generic `high demand` text.
