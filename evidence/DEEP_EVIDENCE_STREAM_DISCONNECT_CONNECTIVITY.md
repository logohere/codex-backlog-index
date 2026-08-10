# Deep evidence — `stream disconnected before completion`

Status: evidence pass 2026-08-09 against the frozen open-issue corpus plus current `openai/codex` source and current issue comments.

## Executive decision

`stream disconnected before completion` is a **lifecycle wrapper**, not a root cause and not a safe duplicate key.

Current `openai/codex` protocol explicitly separates at least three network stages:

- `HttpConnectionFailed` — upstream HTTP failure;
- `ResponseStreamConnectionFailed` — failure to establish the Responses SSE stream;
- `ResponseStreamDisconnected` — stream disconnect after a turn has already started, before completion.

Historical reports often predate or omit that structured classification and expose only nested transport text. Preserve the deepest measured boundary: TLS handshake, request-send, body decode, server response/request ID, authenticated egress policy, remote compaction, or model/output-size behavior.

Exact-title groups reviewed here:

- generic wrapper: `#11735 #14877 #19107 #27677 #27684 #35526`;
- decode-body wrapper: `#9872 #10904 #14670 #21362 #23842 #29087`;
- request-send wrapper: `#10985 #12766 #13245 #26900 #30958`.

The duplicate-bot evidence also pulled in the June 11 cluster `#27668 #27675 #27676 #27678 #27679 #27681 #27682`; these are included because they materially define the incident boundary.

## Family A — large structured output / decode-stall reproduction

Canonical candidate: **#9872**.

#9872 contains a controlled A/B on the same model, schema, runtime and prompt class:

- large deeply nested structured JSON: first token takes roughly 10–14 minutes and stream errors recur around 15/30 minutes;
- the behavior reproduces with both WebSocket and SSE transports;
- minimal JSON using the same schema completes in seconds with no stream errors.

That is materially stronger than the shared text `error decoding response body`; it isolates output size/complexity and long response timing as the trigger boundary.

Related exact-text issues:

- **#10904** — overnight/tmux recurrence only; insufficient output-size evidence.
- **#14670** — exact text only; insufficient root evidence.
- **#23842** — very long reconnect with current doctor showing healthy HTTP/WebSocket reachability at diagnostic time; does not prove the #9872 output-size root.
- **#29087** — long repository/streaming tasks make the same decode failure more likely and retries may succeed, but no controlled small-output A/B.

Decision: #10904/#14670/#23842/#29087 are **SAME_ERROR_CLASS**, not duplicate-closure candidates to #9872 yet.

**#21362 is SPLIT_MIXED**: decode-body reconnects are combined with independent performance/rate-window and memory-loss complaints.

## Family B — maintainer-confirmed local connectivity / routing

Anchor: **#13245**.

For the original #13245 reporter, an OpenAI maintainer inspected logs and explicitly classified the failure as basic network connectivity, noting VPN/proxy/firewall and flaky local connection as common causes. The reporter used Tailscale; later commenters show that the same thread also collected different environments and disputed attributions.

Decision: use #13245 as a **connectivity family anchor**, not as a symptom-only duplicate sink. A new issue belongs here only when diagnostics identify the same network boundary.

Related:

- **#14877** has an explicit `tls handshake eof` on WebSocket followed by HTTPS request-send failure. Keep it separate as a TLS/transport-negotiation case unless the same failing hop is proven.
- **#12766** contains environment metadata but no useful transport diagnostics beyond the title. `NEEDS_EVIDENCE`.
- **#10985** became a mixed umbrella: comments include SOCKS proxy configuration, suspected MCP startup, native-vs-Alpine differences, Wi-Fi-vs-hotspot routing, later Windows healthy doctor results, and a status-incident period. Do not canonicalize the whole thread.

## Family C — authenticated ChatGPT stream / egress-class boundary

#11735 is historically mixed, but later comments provide a strong isolated boundary:

- identical account/client/model succeeds from residential macOS egress;
- identical pinned client fails with zero tokens from multiple US datacenter/VPS egresses;
- direct OpenAI API succeeds from the VPS;
- OAuth and usage reads are healthy;
- moving only the ChatGPT-backed app-server execution to trusted residential egress restores successful calls.

The author explicitly frames this as either authenticated-stream egress policy/reputation or a backend path that fails to return an actionable status.

Decision: **#11735 is SPLIT_MIXED / evidence umbrella**, because its original Feb 13 comments also document a short service outage and later unrelated recurrences. The egress-class evidence should be preserved as a separate connectivity root rather than closing the entire thread into a generic network issue.

Historical #11743 is a closed VPS/OAuth report from the Feb 13 window; maintainers requested logs rather than confirming its root, so it is not proof that all VPS cases share the later #11735 egress-class isolation.

## Family D — June 11 service-degradation cluster

Incident anchor: **#27675**.

Strong duplicate candidates: **#27668 #27676 #27677 #27684**.

Evidence:

- all were created within roughly 30 minutes on 2026-06-11;
- reports span CLI/App, Windows/macOS and multiple subscriptions;
- the shared backend message includes request IDs and `An error occurred while processing your request`;
- #27675 shows both WebSocket and HTTPS fallback failing;
- a #27675 comment explicitly notes that service degradation had appeared on the OpenAI status page.

Decision: #27668/#27676/#27677/#27684 are **STRONG_DUPLICATE_CANDIDATE -> #27675**, subject to maintainer confirmation of the status-incident boundary.

Same time window but weaker/different evidence:

- **#27678** — screenshot/update-timing report only: `DUPLICATE_REVIEW -> #27675`.
- **#27679** — one thread stuck while other chats work: `SAME_ERROR_CLASS`, because thread-specific state remains plausible.
- **#27681** — one large resumed thread fails while other chats work: `KEEP_SEPARATE`; thread size/resume/compaction remains an independent root candidate.
- **#27682** — gpt-5.5 standard fails while high-speed works and logs show remote compaction failures: `SPLIT_MIXED`; preserve model/profile and compaction evidence.
- closed **#27673** contains the same service-window error and healthy doctor checks, but it is outside the frozen open ledger.

## Family E — generic request-ID-only disconnects

**#19107** and **#35526** contain only the generic user-facing stream failure plus request ID/screenshot context. They do not identify whether the failure occurred at upstream HTTP, stream connect, mid-stream, provider processing, or local transport.

Decision: **NEEDS_EVIDENCE**. Required minimum: structured `codexErrorInfo`, HTTP status if present, transport, retry count, request ID/timestamp, and whether any response/tool output had already arrived.

## Family F — image-generation-triggered request-send failure

**#26900** reports repeated reconnects specifically when invoking image generation, ending in request-send failure.

Decision: **SPLIT_MIXED / NEEDS ROOT**. Preserve the image/tool trigger and transport failure separately until the failed request boundary is captured. Do not merge into generic request-send connectivity from title text alone.

## Family G — remote compaction plus ordinary stream failure

**#30958** combines normal-turn request-send failures with `Error running remote compact task`. A later commenter reports context-size correlation, but another detailed recurrence was subsequently disqualified after two failed local proxy leaves were identified and repaired.

Decision: **SPLIT_MIXED**. Keep remote-compaction reliability separate from ordinary network transport, and do not use the confounded proxy reproduction as upstream proof.

## Historical #8302 is not a current canonical

#8302 used the decode-body message in December 2025, but an OpenAI maintainer said no outage was known at filing time. The thread later accumulated 502s, sandbox-policy mistakes, and other unrelated cases before maintainers closed it after believing the original bug was mitigated and explicitly requested new reports for similar behavior.

Do not reopen #8302 as a global stream-disconnect canonical.

## Fix / diagnostic boundary

Client acceptance for connectivity work should include:

1. preserve structured failure stage (`HttpConnectionFailed`, `ResponseStreamConnectionFailed`, `ResponseStreamDisconnected`) and HTTP status when available;
2. preserve the deepest transport cause such as TLS handshake EOF, body decode failure, proxy/ASN policy, or backend request ID;
3. WebSocket fallback to HTTPS must not erase the original WebSocket failure or conflate two failed stages;
4. retries must be bounded and must not duplicate tool calls or discard completed tool state;
5. long-output/large-context reproduction must be tested independently from ordinary connectivity;
6. remote compaction failures must remain distinguishable from normal turn streaming;
7. generic user-facing copy should include enough structured diagnostics for duplicate triage without exposing credentials.

## Maintainer action summary

1. Use **#9872** as the large-output/decode-stall canonical candidate; keep #10904/#14670/#23842/#29087 at SAME_ERROR_CLASS until the output-size root is reproduced.
2. Use **#13245** as a local-connectivity family anchor only when diagnostics prove that boundary; keep #14877's TLS handshake case separate.
3. Keep **#11735** as a mixed evidence umbrella; preserve its later authenticated datacenter-egress isolation as a separate root.
4. Use **#27675** as the June 11 service-incident anchor; review #27668/#27676/#27677/#27684 as strong duplicates and #27678 as duplicate-review only.
5. Keep #27679 same-error-class, #27681 separate, and split #27682's model/profile + compaction evidence.
6. Keep **#19107/#35526** at NEEDS_EVIDENCE.
7. Split **#21362/#26900/#30958** rather than closing independent performance/image/compaction evidence into connectivity.
8. Never bulk-dedupe `stream disconnected before completion`; require the measured stage/root or a date-scoped service incident.


## Exhaustive closure pass additions — 2026-08-10

Two additional frozen reports fall inside the same June 11 service-degradation boundary already anchored at **#27675**:

- **#27687 -> #27675** — created at 21:23 UTC, roughly 22 minutes after the anchor; Codex App reports the same request-ID-backed `An error occurred while processing your request` stream failure during the documented service incident.
- **#27690 -> #27675** — created at 21:27 UTC, roughly 26 minutes after the anchor; cross-platform App report with the same request-ID backend processing error inside the same status-page incident window.

Decision: both are **STRONG_DUPLICATE_CANDIDATE -> #27675**. This does not broaden the rule for generic stream failures: the closure authority is the date-scoped June 11 service incident, not the error string alone.
