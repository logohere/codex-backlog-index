# Deep evidence — Responses-Lite routing families

Status: evidence pass updated 2026-08-08/09 UTC against the frozen 11,813-issue corpus plus current `openai/codex` GitHub state.

## Executive decision

The exact error `This model is not supported when using X-OpenAI-Internal-Codex-Responses-Lite` is not one duplicate family.

At least four roots must remain separate:

1. GPT-5.5 on the official ChatGPT/Codex route receives remote model metadata with `use_responses_lite=true`, then the backend rejects GPT-5.5 on the Lite route.
2. Guardian / automatic-approval reviewer (`codex-auto-review`) receives or uses Lite metadata and the reviewer request is rejected before policy evaluation.
3. Azure / custom-provider GPT-5.6 models inherit bundled Lite / multi-agent metadata that is incompatible with the provider.
4. GPT-5.6 Lite tool-exposure / request-shape failures where Lite is accepted but required tools become unreachable.

The frozen raw corpus contains 24 issue rows whose serialized issue data contains the exact Responses-Lite error string. Symptom equality is not sufficient for duplicate closure.

## Family A — GPT-5.5 official ChatGPT route incorrectly sent to Responses Lite

Canonical: **#31150** — https://github.com/openai/codex/issues/31150

Why canonical:
- ChatGPT auth, no API key, official `chatgpt.com/backend-api/codex` route.
- Minimal fresh `codex exec` reproduction.
- Same-machine controls: GPT-5.4 and GPT-5.4-mini succeed.
- Re-login and VPN/proxy bypass do not change the failure.
- Client metadata shows GPT-5.5 `use_responses_lite=true` while working controls are `false`.

Root: clients receive capability/routing metadata that selects Responses Lite for GPT-5.5 even though the serving path rejects GPT-5.5 with `unsupported_value` on Lite.

Important source/service split: by commit `b7807380149d259f905dd23a7e188ba0148878b8` (PR #21818, 2026-07-08), bundled `models.json` already had GPT-5.5 `use_responses_lite=false`. #31717 on 2026-07-09 still reports regenerated client metadata setting it to `true`. Therefore the remote catalog/rollout layer could override the corrected bundled value. Current `main` also has GPT-5.5 `use_responses_lite=false`.

High-confidence same-root duplicate candidates:
- #30403 -> #31150: ChatGPT sign-in, official direct endpoint, GPT-5.5 fails Lite, GPT-5.4 succeeds, no custom base URL/proxy.
- #30912 -> #31150: ChatGPT/chatgpt-http path, GPT-5.5 fails while GPT-5.4 succeeds; account/IP changes do not fix it.
- #31717 -> #31150: regenerated cache repeatedly restores GPT-5.5 `use_responses_lite=true`; GPT-5.4 remains false.

Do not mark exact duplicate yet:
- #30406: strong GPT-5.5/GPT-5.4 A/B, but effective auth/provider metadata is absent.
- #31022: error string only; no model/provider/auth/control evidence.
- #30388: account-switch trigger; could be account rollout/capability state rather than the same routing assignment defect.

Mixed threads — preserve later evidence before closing:
- #30422: original June report is generic; July 23 comments describe automatic-approval failures affecting GPT-5.4 too (Guardian family).
- #30461: original June report is GPT-5.5/latest-model routing; July 23 comment says manual approval works and automatic approval fails across 5.5/5.6.
- #31705: original body uses a custom provider; July 23 comments contain controlled Guardian/codex-auto-review evidence.

Historical umbrella:
- #30224 is earlier/high-volume but mixes stock Desktop, `openai_http`, proxy/wrapper, account-specific and provider cases. It is useful history but less precise than #31150.
- #30224 was closed `completed` on 2026-08-04 with no linked fixing PR; closure state alone is not fix evidence.
- #30238 is a verified duplicate of #30224: its reporter moved the Desktop evidence to #30224 and closed #30238 as duplicate.

Fix status: **current source direction corrected; closure proof incomplete**.
- Bundled/current `models.json`: GPT-5.5 Lite=false.
- Clients later received Lite=true, so remote rollout state matters.
- A fresh stable-release + regenerated remote-catalog smoke test is still required before bulk-closing Family A.

Acceptance:
1. Fresh ChatGPT-auth catalog resolves GPT-5.5 with Lite disabled wherever backend Lite support is absent.
2. Minimal fresh GPT-5.5 request succeeds.
3. Same result after cache regeneration and restart.
4. GPT-5.6 models intentionally using Lite remain unchanged.
5. Custom providers are not silently forced to ChatGPT-specific Lite capabilities.

Regression test: inject a remote GPT-5.5 capability record that would select unsupported Lite and assert provider-aware normalization/rejection occurs before request transmission.

## Family B — Guardian / automatic-approval reviewer rejected on Lite

Canonical: **#34976** — https://github.com/openai/codex/issues/34976

Why canonical:
- SQLite evidence identifies failing turns as `model=codex-auto-review`, not the user-selected model.
- Main GPT-5.6 Sol task works.
- Failures occur before Guardian produces a policy decision.
- Success/failure reviewer calls are interleaved across processes.
- Affected client metadata reported `codex-auto-review.use_responses_lite=true`.

#34967 is high-confidence same family: automatic approval fails across user-selected models, `Ask for approval` works, and a CLI reproduction exposes the dedicated reviewer path.

July 23 comments on #30422, #30461 and #31705 belong here and must not be used as evidence that the original GPT-5.5 Family A regression persisted unchanged.

PR #37103 (`Use Luna for API-key Guardian reviews`, merged 2026-08-05) changes **API-key** Guardian to GPT-5.6 Luna while explicitly retaining `codex-auto-review` for **ChatGPT auth**. It is not proof that #34976's ChatGPT-auth path is fixed.

Current bundled `main` has `codex-auto-review.use_responses_lite=false`, while affected July clients received `true`. Remote catalog/service behavior must be included in closure verification.

Recommendation: keep #34976 open pending a current stable ChatGPT-auth Guardian smoke test; separately verify API-key Guardian on a release containing #37103.

Acceptance:
1. ChatGPT Guardian never sends `codex-auto-review` through unsupported Lite.
2. API-key Guardian uses the intended provider-aware reviewer route.
3. HTTP, WebSocket, prewarm/reuse, and reviewer compaction use the same corrected capability decision.
4. Reviewer transport/model errors are distinguishable from policy denials.
5. Policy remains fail-closed; transport correction does not auto-approve.

## Family C — custom/Azure GPT-5.6 provider incompatibility

Keep #31875/#31882 separate. Their fix shape is provider-aware capability normalization for GPT-5.6 bundled Lite/multi-agent metadata, not the GPT-5.5 route fix.

## Family D — GPT-5.6 Lite tool exposure / request shape

Keep #31894/#32086/#33679 separate. Lite is accepted, but the request/tool shape can make exec/tool-search/MCP tools unreachable. Fix request/tool exposure, not model-route eligibility.

## Family E — custom-provider Guardian chooses a non-servable preferred model

Canonical: **#31255**.

Root: Guardian/auto-review can select literal `codex-auto-review` from the general visible model catalog even when the active custom provider cannot serve that model id. The intended fallback to the active session model therefore never runs; the provider returns 400/404 and Guardian fails closed, blocking the underlying action.

**#31732** supplied the provider-aware root-cause analysis and was reporter-closed as a duplicate of #31255.

Post-snapshot **#37664** shows the same DeepSeek-compatible failure string and approval blockage, but identifies the product as `Codex++1.2.44`. Treat it as same-class corroboration / runtime-provenance required rather than proof that the current official client still has the exact path.

Do not merge this into Family B: #34976 is a first-party `codex-auto-review` Responses-Lite eligibility failure. Family E reaches a custom provider with a model id that provider cannot serve. Also keep #37009 at SAME_EPIC only: it demonstrates provider-blind preferred-model defaults in the memory writer, not the Guardian review call.

Acceptance:

1. Default Guardian model selection is scoped to capabilities of the active provider, not only global catalog visibility.
2. Custom providers fall back to the active session model unless an explicit reviewer override is configured.
3. Reviewer transport/model-selection failure is surfaced as such while policy remains fail-closed.
4. Provider-specific tests cover Azure and DeepSeek-compatible backends with no `codex-auto-review` deployment.

## Maintainer actions

1. Use #31150 as Family A engineering canonical and current-smoke before duplicate closure.
2. Use #34976 as Guardian canonical; do not treat PR #37103 as ChatGPT-auth fix proof.
3. Split/link later Guardian comments from #30422/#30461/#31705 before closing those threads.
4. Keep Azure/custom-provider and Lite-tool-exposure families independent.
5. Never dedupe remaining exact-string cases solely from the error message.
6. Keep **#31255** as the custom-provider Guardian canonical; #31732 is a verified duplicate relationship, while #37664 still needs official-runtime provenance.
7. Keep #37009 as a provider-capability SAME_EPIC only; memory-writer preferred-model leakage is a separate call site and acceptance boundary.
