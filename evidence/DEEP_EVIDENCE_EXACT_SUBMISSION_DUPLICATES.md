# Deep evidence — exact same-author duplicate submissions

Status: deterministic duplicate-submission pass 2026-08-09 over the full frozen 11,813-open-issue corpus, followed by current-state verification.

## Method

The frozen corpus was grouped by exact `(author, title, body)` equality. Only four groups contained more than one open issue, covering nine issues total.

Exact equality here is evidence of duplicate **submission content**, not proof that a broader engineering family shares the same root. The earlier copy is kept as the submission anchor unless a stronger external canonical is already known.

A separate same-author/body scan also found #29522/#29523, but both bodies are null and titles differ; absence of content is not duplicate proof, so they are excluded.

## Group A — Chinese/i18n feature request

Anchor: **#30022**.

Duplicate: **#30025 -> #30022**.

Both are by `stevenyang1971`, use exactly the same title and body, and were created 33 minutes apart on 2026-06-25.

Decision: **STRONG_DUPLICATE_CANDIDATE**. This is content-level duplicate evidence and does not require an inferred implementation root.

## Group B — reference component-tree model-behavior request

Anchor: **#31772**.

Duplicate: **#31777 -> #31772**.

Both are by `EarFrog`, have identical title/body, and were created nine minutes apart on 2026-07-09.

Decision: **STRONG_DUPLICATE_CANDIDATE**.

## Group C — Linux authenticated interactive-TUI desktop freeze

Anchor: **#37544**.

Duplicate: **#37545 -> #37544**.

Both are by `StarkLeeSunny`, have an identical highly detailed title/body, and were created 20 seconds apart on 2026-08-08. The report already contains extensive isolation: `codex exec` works, interactive authenticated TUI freezes, fresh authenticated CODEX_HOME still reproduces, multiple terminals and 0.146.1/0.147.0 reproduce, and broad feature-disable tests do not remove the issue.

Decision: **STRONG_DUPLICATE_CANDIDATE** at submission level. Use #37544 as the engineering candidate because it is the earlier identical report.

## Group D — saved-chat wrong scroll position

Frozen-open copies: **#37290 #37291 #37292**, all by `CaliCatSvc`, identical title/body, created within 32 seconds.

This group is handled in `DEEP_EVIDENCE_DESKTOP_HISTORY_VIEWPORT.md` because an older, evidence-rich engineering family exists:
- #37290 is duplicate-review against #35431 at root level;
- #37291/#37292 are strong submission duplicates to #37290.

Historical #37286/#37287/#37288/#37289 are the same author/body and were already closed with `state_reason=duplicate`.

## Maintainer action summary

1. Close-review **#30025 -> #30022** as an exact same-author/title/body duplicate.
2. Close-review **#31777 -> #31772** as an exact same-author/title/body duplicate.
3. Close-review **#37545 -> #37544** as an exact same-author/title/body duplicate.
4. Handle #37290/#37291/#37292 through the viewport packet so submission duplication does not replace root-cause review.
5. Do not infer duplicates from null/empty bodies alone; #29522/#29523 remain unclassified by this method.
