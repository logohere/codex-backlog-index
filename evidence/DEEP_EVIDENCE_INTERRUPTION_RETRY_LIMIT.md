# Deep evidence — generic interruption and retry-limit terminal messages

Status: evidence pass 2026-08-09 against the frozen corpus plus current `openai/codex` source and issue history.

## `Conversation interrupted` is not a root

Frozen exact-title issues:

`#14142 #20443 #23579 #35325`

Current TUI source returns the full `Conversation interrupted - tell the model what to do differently...` text as the default notice for an interrupted turn whenever the abort reason is not the separately rendered `BudgetLimited` case. Tests also intentionally preserve that notice for normal interruption/history replay.

Therefore the text proves only that the turn reached the generic interruption path. It does not identify whether the underlying reason was user interrupt, transport failure, session state, tool/runtime error, safety/retry behavior, or another abort source.

Issue evidence:

- **#14142** — task became incomplete, then generic interruption; no lower-level error captured.
- **#20443** — repeated interruption after resume and after ordinary commands, but no abort reason or structured error is included.
- **#23579** — generic interruption only.
- **#35325** — Chinese report says the conversation was interrupted; connectivity label exists but body has no transport evidence.

Decision: all four are **NEEDS_EVIDENCE**. Required minimum: `TurnAbortReason`/structured `codexErrorInfo`, final tool/event before abort, transport status if any, and whether the user or client initiated an interrupt.

Do not use the terminal notice itself as a duplicate key.

## `exceeded retry limit, last status: 429` is an error class, not one incident

Frozen exact-title issues:

`#26655 #33257 #36823`

Related current open report: **#32174**.

Current source maps `CodexErrorDetails::RetryLimit` to structured `ResponseTooManyFailedAttempts`; when the stored HTTP status is 429, the TUI rate-limit layer classifies it as a generic rate-limit error. This is deliberately distinct from structured `UsageLimitExceeded` and `ServerOverloaded`.

Thus the message means retries ended with HTTP 429. It does not prove whether the cause was a date-scoped service incident, per-account/provider rate control, entitlement state, upstream proxy/gateway behavior, or a retry/fallback path.

### Historical June 3 incident — verified, already closed

Historical canonical: **#26034** (closed/completed, outside the frozen open ledger).

OpenAI maintainer `etraut-openai` explicitly told multiple June 3 reporters that this was an active incident and repeatedly closed their issues in favor of #26034. In #26034 the maintainer stated that it was not client-side, pointed to the official status page, and later closed the issue after the incident was mitigated.

The June 3 duplicate set includes #26043/#26045/#26048/#26052/#26055/#26057/#26061 and others. One #26052 diagnostic is especially useful: WebSocket attempts returned 403 while the final client terminal message was `exceeded retry limit ... 429`, proving that the final 429 wrapper can hide an earlier transport-stage failure and should not be treated as the whole root.

### Open reports are later recurrences, not automatic #26034 duplicates

- **#26655** — June 5, after #26034's service incident had already been reported mitigated and later closed. Same error class, but no incident correlation in the issue.
- **#32174** — July 10; no lower-level evidence beyond the 429 message.
- **#33257** — July 15; no lower-level evidence beyond the 429 message.
- **#36823** — August 4; persists for a day, but no usage/account/response headers or structured cause are supplied.

Decision: **SAME_ERROR_CLASS / NEEDS BOUNDED DIAGNOSTICS**, not duplicate closure to historical #26034.

### Keep usage-limit reports separate

**#36369** reports the structured user-facing usage-limit state despite visible weekly quota remaining. Current protocol distinguishes `UsageLimitExceeded` from `ResponseTooManyFailedAttempts { 429 }`; do not merge it into retry-limit issues merely because both are labeled rate-limits.

## Acceptance / diagnostics

For retry-limit reports capture:

1. structured `codexErrorInfo` and final HTTP status;
2. response/request ID and timestamp;
3. retry count/backoff and the first failure before retry exhaustion;
4. rate-limit response headers when present;
5. visible account/5-hour/weekly usage state;
6. transport (WebSocket vs HTTPS/SSE) and any fallback failure;
7. status-incident correlation for date-scoped closures.

## Maintainer action summary

1. Keep #14142/#20443/#23579/#35325 at **NEEDS_EVIDENCE**; `Conversation interrupted` is the generic abort notice.
2. Preserve historical **#26034** as the verified June 3 429 incident canonical, but do not reopen it as a global retry-limit sink.
3. Keep #26655/#32174/#33257/#36823 at **SAME_ERROR_CLASS** until account/transport/incident evidence identifies their root.
4. Keep #36369 in structured usage-limit/accounting triage, separate from retry exhaustion.
5. Never dedupe either terminal string without the underlying structured reason or incident boundary.
