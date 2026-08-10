# Deep evidence — repeated approvals / permission state families

Status: evidence pass updated 2026-08-09 UTC against the frozen 11,813-issue corpus plus current `openai/codex` issue/PR/source state.

## Executive decision

The frozen corpus has 186 open issue titles containing `approval`, but repeated prompts are not one root.

The investigated high-value reports split into at least these engineering boundaries:

1. session approval cache identity is too narrow because `cwd` is part of the key;
2. displayed/executed command translation and shell wrappers produce unstable command identities;
3. durable prefix rules can be too narrow for equivalent commands or too broad across sessions/workspaces;
4. sandbox policy intentionally forces escalation for protected paths such as `.git`;
5. thread/resume/Goal hydration can restore stale or default permission state;
6. reviewer state can be lost across compaction/fork/review-thread boundaries;
7. TUI permission selection can mutate global reviewer config when only session state should change;
8. generic approval UX threads mix command, file-change, network, reviewer, sandbox, and policy-state defects.

Never duplicate-close from the visible approval prompt alone.

## Family A — session grant key includes `cwd`

Canonical: **#37603 — `cwd` in `UnifiedExecApprovalKey` makes `ApprovedForSession` grants silently directory-scoped**.

This is the cleanest current session-cache root.

Evidence:

- current `main` still defines `UnifiedExecApprovalKey` with `environment_id`, `command`, `cwd`, `tty`, `sandbox_permissions`, and `additional_permissions`;
- `ApprovedForSession` is held in the session's approval store;
- the live session and store remain stable, but changing working directory changes the full key and causes a cache miss;
- persistent exec-policy amendments do not show the same cwd sensitivity.

No fixing PR was found for #37603 and current source still includes `cwd`.

### Security boundary for the fix

Do **not** implement the issue's broadest suggestion by blindly dropping every execution-context field.

Merged PR **#28738** (`Scope command approvals by execution environment`, 2026-06-17) intentionally added `environment_id` because otherwise approval for a local `/workspace` command could be reused for the same path/command on a remote executor.

The correct shape is separate identities/scopes:

- a session-wide semantic command grant that is stable across ordinary `cd`;
- an exact execution-context key for properties that materially change authority;
- preserve `environment_id`;
- preserve distinctions when sandbox/additional permissions represent a broader grant;
- do not let a tty/non-tty or permission-profile change silently widen what was approved unless that equivalence is explicitly proven safe.

Acceptance:

1. Same semantic command in the same execution environment remains approved after `cd`.
2. Same command on a different execution environment prompts again.
3. A later request asking for broader sandbox/additional permissions does not inherit a narrower grant.
4. Session-only approval expires with the live session and does not become a durable rule.
5. Regression tests cover cwd change, remote-environment change, and permission-profile change independently.

## Family B — displayed/executed command translation and shell wrapper identity

### Windows translated command canonical: #4212

The original #4212 report has a concrete root:

- UI/model command identity differs from the PowerShell-wrapped vector actually executed on native Windows;
- the session cache remembers only one form;
- the next equivalent command arrives in the other form and misses.

Two direct fix attempts were closed **unmerged**:

- PR #4213 — remember both displayed and executed vectors;
- PR #5602 — strip Windows/Unix shell wrappers and use RAW -> STRIPPED -> CANONICAL multi-key lookup.

Therefore the original Windows command-translation root remains open unless an equivalent later change is proven.

The long #4212 thread now contains unrelated file-change, macOS/Linux, WSL and policy-mode complaints. Keep the original command-vector root as the engineering scope; do not use the entire thread as one generic approval canonical.

### Unix/macOS shell-wrapper prefix canonical: #12095

#12095 shows a related but distinct persistent-rule problem:

- one turn invokes `xcodebuild ...` directly;
- another invokes `/bin/zsh -lc 'xcodebuild ...'`;
- `don't ask again for commands that start with ...` binds to the literal wrapper/prefix;
- the same underlying action prompts again.

Decision: **SAME_EPIC, not proven exact duplicate of #4212**.

Reason: #4212 is specifically session-cache identity between displayed and executed Windows vectors. #12095 is persistent/prefix rule matching across direct versus shell-wrapped command forms. They may share a normalization primitive, but storage scope and security semantics differ.

## Family C — persistent prefix-rule scope is simultaneously too narrow and too broad

### Under-broad matching

Examples:

- #12095 — wrapper changes hide the underlying `xcodebuild` family;
- #29406 — exact/near-exact command and file-edit shapes do not generalize to recurring operational command families;
- #32862 August comment — changing temporary paths causes repeated prompts within one session, explicitly separate from resume-policy rehydration.

These are rule-shape/product-policy issues, not evidence that the session approval store was cleared.

### Over-broad matching / security inverse

Canonical: **#22181**.

#22181 proves that `(p) don't ask again for commands that start with curl` can create a durable program-name rule that survives process restart and a different workspace, allowing arbitrary later arguments without another prompt.

No fixing PR was found by issue number.

This is the critical constraint on any "normalize more aggressively" fix:

- normalization may remove syntactic wrappers only when semantics can be recovered safely;
- a rule must expose its persistence and scope before the user grants it;
- workspace/session/global scope must be explicit;
- argument-bearing commands with materially different targets or authority cannot collapse to program name by convenience.

Do not fix approval fatigue by turning session-scoped trust into machine-wide executable trust.

## Family D — sandbox policy forces escalation; cache behavior is not the root

Canonical example: **#19315**.

On Windows elevated sandbox with `workspace-write`, `.git` metadata remains protected. Normal `git worktree add`, commit, merge, remove, and prune therefore need to leave the sandbox and request approval.

This is not a cache miss. The underlying write is outside the permitted sandbox policy.

Fix choices are policy/product decisions:

- a narrow trusted-repository Git metadata permission/profile;
- a constrained Git operation surface;
- documented safer workflow;
- or explicit acknowledgment that `.git` remains protected.

Do not duplicate #19315 into #37603/#4212 merely because the user sees repeated prompts.

## Family E — approval policy / permission profile lost or overwritten on resume

This family itself has multiple subroots.

### E1 — app-server resume does not automatically restore persisted approval policy

Canonical: **#32862**.

Evidence:

- old/full-access task repeatedly resumes as `approval_mode=on-request`;
- background `send_message_to_thread` continuation is a strong trigger;
- current community source analysis identifies `merge_persisted_resume_metadata` restoring model/provider/reasoning metadata and a separate reviewer restore, but not `approval_policy`;
- current `main` still has `merge_persisted_resume_metadata`, and a search found no `merge_persisted_approval_policy` helper;
- explicit request overrides can work; the defect is the missing durable auto-restore when the client sends no approval-policy override.

Decision: **OPEN / current-source gap remains visible**.

Security caution: automatically restoring a historical broader sandbox profile is not equivalent to restoring approval policy. Approval-policy restoration and sandbox/permission-profile restoration need independent escalation review.

Acceptance:

1. Resume with no explicit approval-policy override restores the latest durable policy.
2. An explicit resume override wins over persisted history.
3. The UI displays the effective restored runtime policy, not only a selected preference.
4. Background continuation and cold resume use the same precedence rules.
5. Broader sandbox permissions are never silently restored without the intended authority rules.

### E2 — Desktop writes stale/default restrictive settings after Full Access

Strong canonicals: **#33886** and **#34453**.

#33886 supplies a timestamped account-switch/Goal case:

- Full Access (`never` / `danger-full-access`) is explicitly applied;
- 18.7 seconds later stale `on-request` / `workspace-write` ThreadSettings are written back;
- an app-server resume boundary is present.

#34453 independently reproduces a restart/abnormal-interruption path without an account switch:

- pre-restart turns are `never` / `danger-full-access`;
- resume derives `on-request` / `workspaceWrite` from defaults because current/latest permission state is absent;
- the restricted state persists across later resumes;
- August Windows evidence reproduces the state divergence on a newer Desktop build.

Decision: **SAME_EPIC / likely shared stale-resume-state class, not yet exact duplicates**.

The triggers and writeback paths differ enough that maintainers should verify whether the same client state source overwrites both before closing one into the other.

### E3 — queued/background tasks inherit stale permission snapshots

#36530 is a newer Windows/WSL Desktop report where Full Access is visible in UI but some queued/background tasks still receive approval behavior. Explicit top-level config plus restart/new task mitigates it.

Keep as a current verification child of the permission-hydration epic. It lacks the timestamped writeback proof of #33886/#34453.

### Mixed effective-authorization umbrella: #30898

#30898 combines:

- UI Full Access versus runtime `workspace-write`/restricted network divergence;
- narrow prefix matching for argument variants;
- network sandbox denial;
- piped-command classification.

Its August 5 reproduction is current, but it is multi-root. Keep as an umbrella/SAME_EPIC evidence source, not an exact duplicate canonical.

## Family F — approvals reviewer lost across durable runtime boundaries

### F1 — compaction/resume reviewer loss: #23875

#23875 reports `approvals_reviewer=auto_review` present before compaction and absent from regenerated permission context afterward, causing later escalations to route to manual approval.

A direct PR **#31309** proposed persisting the reviewer in turn context, but it was closed unmerged on 2026-07-08.

Later merged work proves reviewer persistence has been repaired in several *other* boundaries:

- #26230 preserves auto-review across config/delegation;
- #33657 restores reviewer/permission state when reloading v2 subagents;
- #34664 restores reviewer when forking persisted threads;
- #36901 propagates current approval policy, permission profile, and reviewer into review threads.

These commits do not by themselves prove the specific compaction/resume path in #23875 fixed.

Decision: **CURRENT SMOKE / source-path verification required before closure**. Do not cite adjacent reviewer fixes as blanket proof.

### F2 — reviewer persistence versus policy persistence are different fields

#32862 demonstrates why reviewer restoration does not fix approval-policy restoration: the app-server gained a dedicated persisted reviewer merge, yet approval policy can still fall back to `OnRequest`.

Do not merge reviewer-loss and policy-loss bugs solely because both produce manual prompts.

## Family G — session permission UI mutates global reviewer config

Current canonical: **#36647**.

Codex CLI/TUI 0.146.0 under WSL starts/restores Full Access and writes:

`approvals_reviewer = "auto_review"` -> `approvals_reviewer = "user"`

to global `~/.codex/config.toml` before a user prompt.

Historical lineage:

- #19297 reported the same session-only Full Access confirmation persisting `approvals_reviewer=user`;
- #19297 was closed duplicate of #19256;
- #19256 was closed completed after a maintainer said the fix would be in the next release.

The August #36647 reproduction is later than that closure and explicitly identifies the startup/settings persistence path. Therefore the old closure is **superseded evidence**, not proof the global-config mutation remains fixed.

Keep #36647 open until a current build proves Full Access can change live effective state without overwriting an explicit global reviewer preference.

## Family H — generic repeated-approval reports without root evidence

Examples such as **#24344** say equivalent commands keep prompting but do not provide enough command identity, policy, environment, resume boundary, or storage evidence to assign an exact root.

Disposition: `NEEDS_EVIDENCE`, not duplicate closure.

The minimum diagnostic bundle should include:

- approval kind: command, file change, network, MCP/app;
- selected decision/scope;
- normalized/displayed/executed command identities;
- execution environment ID and cwd;
- active approval policy, reviewer, permission profile/sandbox;
- whether a resume/restart/compaction/background continuation occurred;
- matched persisted rule or cache key and miss reason.

## Cross-reference — custom-provider Guardian model routing is not approval persistence

**#31255** is the canonical for a different approval failure: Guardian selects literal `codex-auto-review` for a custom provider that cannot serve that model id, the reviewer call errors, and fail-closed policy blocks the action. **#31732** was reporter-closed as its duplicate after supplying the provider-aware root analysis.

Post-snapshot #37664 shows the same DeepSeek-compatible symptom but reports `Codex++1.2.44`, so current official-runtime provenance is still required.

Keep this in reviewer/model-routing triage, not session grant caching, resume-policy persistence, reviewer-loss, or permission-profile state.

## Existing fixes that must not be overgeneralized

- **#28738 merged**: adds execution environment to command approval keys. Security hardening, not a repeated-prompt fix.
- **#34664 merged**: preserves reviewer on thread fork only.
- **#36901 merged**: propagates updated permissions to review threads.
- **#26230 merged**: reviewer serialization/config/delegation propagation.
- **#19256 closed completed**: 0.124 `/permissions` live-session regression; later #36647 shows at least the global reviewer persistence symptom recurred.
- **#4213/#5602 closed unmerged**: cannot be cited as fixes for #4212.

## Maintainer action summary

1. Use **#37603** for cwd-sensitive session approval identity; remove cwd sensitivity without removing environment/authority boundaries.
2. Keep **#4212** for native-Windows displayed/executed command identity and **#12095** for shell-wrapper prefix matching; share normalization primitives only where semantics are safe.
3. Use **#22181** as the security counterweight: persistent prefix rules can already be too broad.
4. Keep **#19315** in sandbox/Git-metadata policy, not approval-cache triage.
5. Use **#32862** for missing approval-policy restoration on resume; keep #33886/#34453 as richer Desktop stale-writeback/resume children until the exact client source is proven identical.
6. Keep **#23875** for reviewer loss across compaction/resume; adjacent fork/review-thread reviewer fixes are not closure proof.
7. Use **#36647** for the current global reviewer config-mutation regression; its August repro supersedes the April completed closure as current evidence.
8. Treat #30898 as mixed and #24344 as insufficient rather than forcing either into a duplicate family.
9. Any approval-key normalization must be tested in both directions: fewer false re-prompts and no broader unintended authority.
10. Route **#31255/#31732** to custom-provider Guardian model selection, not approval persistence; #37664 is same-class corroboration pending official-runtime provenance.
