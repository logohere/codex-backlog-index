# Deep evidence — `Selected model is at capacity`

Status: evidence pass 2026-08-09 against the frozen open-issue corpus plus current `openai/codex` source and issue state.

## Executive decision

The exact message is a **source-verified error class**, not a safe global duplicate key.

Current `openai/codex` source maps upstream Responses errors with code `server_is_overloaded` to `ApiError::ServerOverloaded`, then to `CodexErrorInfo::ServerOverloaded`, whose user-facing text is:

`Selected model is at capacity. Please try a different model.`

Therefore matching text proves the same client error classification. It does **not** prove the same service incident, region/model pool, admission-control event, quota/account state, or client-side follow-up behavior.

The frozen exact-title group is:

`#28507 #28509 #28514 #28557 #29760 #30008 #30546 #30547 #30569 #30575 #33865`

## Family A — June 16 service-capacity incident

Incident anchor: **#28507**.

Strong duplicate candidates: **#28509 #28514 #28557**.

Evidence:

- all four were created on 2026-06-16 during the same outage window;
- #28507 comments repeatedly link OpenAI status incident `01KV7ZT644J4V94GSXMFPY2ANR` while reproducing the exact error across Windows/macOS and Pro tiers;
- #28557 independently links that same incident and reports both GPT-5.5 and GPT-5.3 unavailable;
- #28509/#28514 use the same App release family and reproduce within roughly one hour of #28507;
- users explicitly report substantial remaining quota, distinguishing the initial capacity signal from ordinary account exhaustion.

Decision: #28509/#28514/#28557 are **STRONG_DUPLICATE_CANDIDATE -> #28507** for the June 16 incident, subject to a maintainer confirming that the linked status incident is the intended canonical service event.

Important split: later #28507 comments append June 29 and July capacity reports. Those comments make #28507 useful as historical evidence, but they do not turn later incidents into exact duplicates of June 16.

## Family B — June 25 recurring overload / ambiguous incident

Anchor: **#29760**.

The original report starts on 2026-06-24/25 with GPT-5.4 High and remaining Pro allowance. Comments describe an active Codex incident, but explicitly note that the public incident text concerns access tokens and may not be the same root. Later comments append June 29 recurrence.

Decision: **SAME_ERROR_CLASS / KEEP SEPARATE FROM #28507**. Do not duplicate-close #29760 into the June 16 incident without backend incident correlation. Its thread is also historically mixed because later comments span a second date window.

## Family C — June 25 capacity plus quota-accounting complaint

Issue: **#30008**.

This report combines two claims:

1. App and CLI receive `ServerOverloaded`-class capacity failures on GPT-5.5/GPT-5.4.
2. Pro 20 weekly quota appears to drain unexpectedly quickly.

Decision: **SPLIT_MIXED**. The capacity observation belongs to the same error class as #29760; the quota-consumption allegation belongs in rate-limit/accounting triage and must not disappear in a capacity duplicate closure.

## Family D — June 29 service-overload cluster

Incident anchor candidate: **#30546**.

Strong duplicate candidates: **#30547 #30569 #30575**.

Evidence:

- all four were created within roughly three hours on 2026-06-29;
- #30546/#30569/#30575 report the same 26.623.61825 App build and the exact capacity error;
- #30547 is the same date/window and rate-limit/App surface;
- #30546 explicitly records substantial remaining 5-hour/weekly allowance;
- contemporaneous #28507 comments independently report the same failure on Windows/macOS, Plus/Pro, multiple GPT-5.5 reasoning levels, and both App and CLI;
- several June 29 reports pair the overload message with a generic stream-disconnected failure, which is a downstream/adjacent symptom rather than proof of a different capacity root.

Decision: **#30546 is the June 29 canonical candidate; #30547/#30569/#30575 are STRONG_DUPLICATE_CANDIDATE -> #30546**. This is a date-scoped incident family, not a duplicate of the June 16 incident solely because the client message matches.

## Family E — July 17 overload plus queued-follow-up cascade

Issue: **#33865**.

The overload itself is the same source-verified `ServerOverloaded` error class on GPT-5.6 High, but the comments add a separate client behavior: a failed prompt can be followed by an already queued dependent prompt, allowing work to continue from a partially completed state.

Current source now explicitly sets `submit_pending_steers_after_interrupt = false` in `on_server_overloaded_error`, which is the correct containment shape for that cascade. No merged PR was found by issue-number or obvious overload/queue search, so current-source presence is **not** release-containment proof for #33865.

Decision: **SPLIT_MIXED** — service overload + dependent queued-input safety behavior. Keep separate from the June incident closures.

## Root/fix boundary

For the service-capacity class, the OSS client can classify and render upstream overload, retry/back off, and protect queued-input state. It cannot by itself prove or fix the underlying service capacity incident.

Maintainer acceptance should distinguish:

1. upstream overload is surfaced as structured `serverOverloaded`, not generic rate-limit or connectivity text;
2. account usage-limit errors remain separately classified as `usageLimitExceeded`;
3. retry behavior is bounded and does not duplicate turns;
4. queued dependent input is not auto-submitted after an overload-aborted turn;
5. incident closure is based on backend/service telemetry or an explicit status incident, not matching UI text alone.

## Maintainer action summary

1. Use **#28507** only as the June 16 incident anchor; review #28509/#28514/#28557 as strong duplicates to it.
2. Keep **#29760** as same-error-class evidence for a later/ambiguous incident, not a June 16 duplicate.
3. Split **#30008** into service overload and quota-accounting concerns before closure.

4. Use **#30546** as the June 29 incident canonical candidate; review #30547/#30569/#30575 as strong duplicates to it.
5. Split **#33865** into overload and queued-follow-up safety behavior; current source contains a queue-suppression guard but no release containment was verified.
6. Never bulk-dedupe `Selected model is at capacity` across dates from the message alone; the string identifies `ServerOverloaded`, not one incident.


## Exhaustive closure pass additions — 2026-08-10

The June 29 capacity incident contains two additional frozen reports that meet the same incident boundary as **#30546**:

- **#30577 -> #30546** — App build 26.623.61825, created 13:14 UTC, exact model-at-capacity / `server_overloaded` failure across fresh sessions.
- **#30579 -> #30546** — same App build, created 13:33 UTC, exact model-at-capacity / `server_overloaded` failure interrupting ongoing sessions.

Both sit in the same June 29 backend capacity window as #30546/#30547/#30569/#30575. Decision: **STRONG_DUPLICATE_CANDIDATE -> #30546** for #30577 and #30579. Model/thread differences do not change the date-scoped backend capacity root demonstrated by the shared build, typed server-overloaded signature, and incident timing.
