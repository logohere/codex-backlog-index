# Deep evidence — compaction continuity families

Status: evidence pass updated 2026-08-09 UTC against the frozen 11,813-issue corpus plus current `openai/codex` issue/PR/source state.

## Executive decision

`compaction lost context` is not one duplicate family.

The investigated reports separate into host-owned state loss, destructive feature behavior, summary-quality/product requests, tool/provenance loss, and lifecycle delivery failures. Several can produce the same visible symptom — the model asks what to do or repeats old work — while requiring different fixes.

Image/media retention and permission/reviewer persistence are documented in their dedicated packets and are only cross-referenced here.

## Family A — TokenBudget compaction intentionally starts a fresh context with no summary

Canonical current reproduction: **#36642**.

Strong same-root report: **#31822**.

Design/fix request: **#36057**.

Root is code-proven:

- merged PR **#29743** (`core: reset context for token budget compaction`) intentionally changed TokenBudget compaction to call `start_new_context_window()` without normal summarization;
- current `main` still checks `Feature::TokenBudget` in manual and automatic compaction paths and routes to `compact_token_budget`;
- `compact_token_budget` still calls `start_new_context_window`;
- #31822 identifies the feature and source path from a failed rollout;
- #36642 provides a stronger current A/B: before TokenBudget 12/12 compactions healthy; with `token_budget=true` 7/7 replacement histories collapse to four boot-only messages; after disabling it and restarting, 4/4 compactions are healthy while `remote_compaction_v2` remains enabled.

Decision:

- **#31822 -> #36642** is a high-confidence duplicate candidate if #36642 is used as the current bug canonical.
- **#36057** is the implementation/product child: keep TokenBudget reminders/accounting but decouple them from destructive summary-free rollover.
- broad reports such as #36712 are not duplicates without checking the effective TokenBudget feature state and the failed replacement-history shape.

Fix status: **OPEN / current source still implements the destructive reset.**

Acceptance:

1. Automatic/manual compaction during an active task uses normal summarizing compaction unless the user explicitly requests a fresh context.
2. TokenBudget accounting/reminders do not imply task-history destruction.
3. An intentional `new_context` transition is visibly distinct from summarizing compaction.
4. Feature state is included in diagnostics.
5. Regression asserts active request, progress, and required host state survive ordinary compaction with TokenBudget enabled.

## Family B — compact SessionStart hooks were deferred until a later user turn

Canonical historical bug: **#28736**.

Verified fix:

- merged PR **#34396**, `Run compact session-start hooks before turn continuation`;
- merged 2026-07-20, commit `8c41ed33ce3e39460e7b13b14c35e0c39bb5980d`;
- fix drains pending `SessionStart` hooks immediately after successful mid-turn auto-compaction, injects hook context before sampling continues, and honors stop requests;
- tests cover repeated compactions, no stale hook leakage into the next user turn, and stop behavior;
- GitHub compare shows the fix commit is an ancestor of stable `rust-v0.145.0` and `rust-v0.146.0`.

Decision: **ALREADY_FIXED / verified code + stable release containment** for the exact hook-timing root.

Do not overgeneralize this fix to all instruction loss. It repairs hook-provided post-compaction context; it does not create durable state for explicit skills, Goals, tool manifests, or arbitrary task progress.

## Family C — explicit-only skill activation is turn-scoped and disappears after context reconstruction

Canonical: **#32169**.

Root is structurally distinct from summary quality:

- explicit `$skill` selection is resolved/injected for the current turn;
- `SkillsThreadState` stores configuration/catalog state but not a durable active-skill receipt;
- explicit-only skills are intentionally absent from implicit inventory;
- after later compactions, the model can lose the promoted supervisor/reviewer workflow and cannot recover it implicitly;
- repeating `$skill` reloads the still-installed skill and restores behavior.

No fixing PR/commit was found by skill/compaction searches.

Fix status: **OPEN / implementation-ready host-state bug.**

Fix shape: persist explicit skill activation with scope/source/fingerprint in task/thread state and re-resolve/reinject it on each context epoch; keep implicit matches turn-scoped.

Do not duplicate into generic AGENTS/instruction-loss issues. The host already knows this structured activation and can preserve it without asking the summarizer to remember it.

## Family D — active Goal contract is not reliably rehydrated after compaction

Strong canonicals: **#22644** and **#31659**.

#22644 proves an active `/goal` contained an explicit subagent/orchestrator policy, yet after a context transition the parent acted as if no delegation instruction existed until it called `get_goal`.

#31659 provides a stronger behavioral repro: a long-running Goal crosses auto-compaction and the model starts chasing stale prompts from before the Goal; `/clear` before starting the Goal avoids the problem.

Decision: **SAME_EPIC, not exact duplicates yet.**

Needed invariant: Goal state is host-owned. Every post-compaction context epoch should receive the current full Goal or a deterministic structured Goal contract before model continuation, independent of summary content.

No merged public fix was found by Goal/compaction searches.

## Family E — parent compaction can lose a later subagent completion/result

Canonical: **#26728**.

Sequence:

1. parent spawns a long-running child;
2. parent compacts while child is still running;
3. child finishes afterward;
4. parent never receives/surfaces the child completion result.

This is a mailbox/task-generation lifecycle bug, not summary quality. The completion did not exist at the time the summary was generated.

Fix shape: child completion delivery must target durable parent-thread/task identity across context epochs, with pending results replayed/surfaced after compaction rather than attached only to the replaced active task object.

No merged public fix was found by subagent-completion/compaction searches.

## Family F — configured tool/app/MCP capability manifest disappears after compaction

Canonical: **#34719**.

Evidence:

- app/MCP tools work immediately before manual compaction;
- connector cache remains healthy and populated;
- first post-compaction turn retains core tools but loses `tool_search`, deferred app tools, and configured MCP tools;
- the failure is therefore tool-manifest hydration, not connector downtime or a bad summary.

Fix status: **OPEN; no merged public fix found.**

Fix shape: rebuild effective tool inventory from runtime configuration/capability state on every context epoch and assert parity with the preceding eligible turn. Tool availability must not be encoded only in compacted conversation history.

## Family G — stale historical user prompt is mistaken for the active request

Canonical: **#27731**.

Related current report: **#34862**.

#27731 describes a clear invariant failure: after substantial work and compaction, the latest historical user prompt is surfaced as though newly submitted, causing the model to restart old instructions.

#34862 reports the same visible post-compaction behavior but supplies only a thread ID and no root evidence.

Decision:

- #34862 is a **duplicate-review candidate** to #27731, not yet evidence-grade exact duplicate.
- keep Goal-specific #31659 separate until it is proven to use the same active-request pointer/history ordering path.

Fix shape: preserve durable active-instruction identity and mark historical user messages as already acted on; do not infer current intent solely from the last user-role message retained by compaction.

## Family H — truncated tool state becomes unreachable after compaction

Canonical: **#37121**.

A complete function call remains persisted in the rollout, but its large output is truncated; after compaction the continuation receives neither the full data nor a durable reference to the persisted call/result and concludes required input is missing.

This is not ordinary summarizer forgetting. The runtime has recoverable structured state but does not expose a retrieval/reference path after context reconstruction.

Fix shape:

- retain compact references to persisted function-call/result IDs;
- mark truncated-but-recoverable artifacts in context;
- provide bounded retrieval;
- or fail compaction explicitly when required state cannot be represented.

No merged public fix was found.

## Family I — interrupted-command observations can be promoted into unverified facts

Report: **#35355**.

Important evidence grade: the issue provides a concrete deterministic test protocol and maps the risk to existing Codex failure mechanisms, but its cited documented instance is from another agent product. The report does **not** itself establish that the full end-to-end failure was reproduced in Codex.

Decision: **VALIDATION REQUIRED / do not promote to verified Codex canonical yet.**

The proposed invariant is still valuable: preserve exit status, termination signal, provenance, and verification state through compaction; partial stdout from a failed/interrupted command must not become `completed` state without artifact verification.

## Family J — AGENTS/project/task-progress continuity reports

Examples: **#25792**, **#29356**, **#36712**, **#35935**.

These are high-impact user-facing umbrella reports, but they do not isolate one root.

- #25792 reports AGENTS/custom-rule and progress-state drift.
- #29356 proposes preserving a lossless recent operational tail.
- #36712 on 0.146.0 sometimes resumes with only repository guidelines and asks for a new task.
- #35935 is broad long-task repetition/context-loss impact.

Disposition: **SAME_EPIC / diagnostic umbrellas, not duplicate canonicals.**

For each occurrence, first classify:
1. TokenBudget four-boot-message reset;
2. missing SessionStart hook context;
3. Goal/skill/tool host-state hydration;
4. stale active-request identity;
5. missing tool/result references;
6. normal summarizer-quality loss.

Only then assign a duplicate.

## Safety-policy adjacent — fail-closed mutation authority after compaction

Post-snapshot **#37699** proposes an opt-in trust-boundary policy for long-running mutable work: on an observed context-compaction event, checkpoint state, revoke mutation authority, persist that denial across restart/resume, and require explicit durable-state re-verification before writes resume.

The report includes quantitative evidence from a user-space guard observing a real `item/started + contextCompaction` app-server event and enforcing same-process and post-restart denial. The standalone implementation is not yet published for independent review.

Decision: **PRODUCT/SAFETY ENHANCEMENT, not a duplicate family and not fix proof.** It can reduce harm when continuity is uncertain, but it does not repair TokenBudget resets, stale request identity, lost Goal state, lost tool manifests, or any other reconstruction root documented above.

## Cross-references that must remain separate

Permission/reviewer persistence:
- #23875 reviewer loss after compaction;
- #24739 permission-state drift;
- #32862 approval-policy resume gap;
- #33886/#34453 stale restrictive state.

See `DEEP_EVIDENCE_APPROVAL_REPROMPT.md`.

Image/storage/context-floor:
- #23257 repeated media persistence in compaction snapshots;
- #33493 retained images create a high post-compaction context floor;
- #36446 same context-floor family.

See `DEEP_EVIDENCE_IMAGE_BASE64_HISTORY.md`.

Those may trigger more compactions or change behavior around compaction, but their engineering roots are not the continuity families above.

## Maintainer action summary

1. Use **#36642** for the current TokenBudget destructive-reset root; #31822 is the strongest duplicate candidate and #36057 is the fix/design child.
2. Mark **#28736** exact hook-timing root fixed by **#34396**, contained in stable 0.145.0+.
3. Keep **#32169** (explicit skill), **#26728** (late child result), **#34719** (tool manifest), **#27731** (active request identity), and **#37121** (recoverable tool state) as separate implementation canonicals.
4. Keep **#22644/#31659** together only at Goal-state epic level until the same hydration path is proven.
5. Treat #34862 as a duplicate-review candidate to #27731, not verified duplicate yet.
6. Keep #35355 at validation-required evidence grade until Codex itself reproduces the full observation-to-false-persistence sequence.
7. Use #25792/#29356/#36712/#35935 as impact/diagnostic umbrellas, never as symptom-only duplicate sinks.
8. Diagnose feature state and replacement-history shape before calling any new `lost context after compaction` report a duplicate.
9. Keep **#37699** as an adjacent fail-closed mutation-authority proposal; do not use it as a closure target or claim it fixes any continuity family.
