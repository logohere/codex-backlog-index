# Codex backlog index — public maintainer handoff

This is a public-safe derivative of a frozen `openai/codex` backlog audit. Its primary purpose is to save maintainer triage time by making the full backlog searchable and grouped. It contains **no private repository source and no copied raw issue-body corpus**. Every row links back to the public upstream GitHub issue.

Snapshot: `openai/codex`; **11,813 open issues** at the frozen collection boundary. The index covers **31 technical domains, 161 surface cohorts, and 1,081 taxonomy groups**.

## Start here

1. **`ISSUE_INDEX.csv`** — one row for every frozen issue: classification, grouping, evidence depth, and suggested workflow.
2. **`TAXONOMY_INDEX.csv`** — grouped backlog view for choosing a technical work area.
3. **`TRACKER_INDEX.csv`** — representative/evidence-rich issues for engineering, product, and docs groups.
4. **`PILOT_GROUPS.md`** — five concrete groups for a quick maintainer spot-check.
5. **`EVIDENCE_INDEX.csv`** and **`evidence/`** — 14 deep technical evidence packets.
6. **`RETAINED_OPEN_SET.csv`** — issues retained by the optional aggressive-cleanup model.
7. **`CONSOLIDATION_QUEUE.csv`** — optional close/consolidation recommendations; secondary to the index.
8. **`METHODOLOGY.md`** — how to interpret mapping, review depth, duplicate authority, and cleanup recommendations.
9. **`CHECKSUMS.sha256`** — integrity hashes for the published bundle.

## What the index gives a maintainer

For an individual issue, `ISSUE_INDEX.csv` provides the upstream issue URL and title, technical domain, taxonomy, family/group placement, mapping confidence and basis, review/evidence depth, audit disposition, duplicate authority where proven, deep-evidence references, recommended maintainer workflow, and optional cleanup recommendation.

For a work area, `TAXONOMY_INDEX.csv` shows the grouped backlog so a maintainer can start from related reports instead of searching the issue tracker from scratch.

## Review depth

The bundle does **not** claim every issue received the same depth of manual root-cause analysis. `review_depth` is explicit:

- `MANUALLY_PROMOTED_EVIDENCE` — manually reviewed evidence changed or promoted the final closure decision.
- `CURATED_EVIDENCE` — an explicit curated evidence disposition exists.
- `DEEP_PACKET_REFERENCED` — the issue is referenced in a deep technical evidence packet.
- `REPORT_EVIDENCE_GATE` — classification/workflow is based on the indexed report evidence and conservative closure gates, not a proven root cause.

**100% indexed, mapped, and routed does not mean 100% root-caused.** Taxonomy/family similarity also never grants duplicate authority by itself.

## Five-group pilot

`PILOT_GROUPS.md` contains five high-volume groups selected for a small maintainer spot-check. No bulk cleanup is required to evaluate the contribution: the initial question is whether the indexing/grouping lets maintainers understand a backlog area materially faster.

## Optional cleanup layer

A separate scenario models a large backlog reduction through evidence-backed closures, bounded information requests, and policy-gated administrative consolidation. That is intentionally secondary to the indexing contribution. Administrative consolidation is not a technical duplicate/fix claim and requires maintainer approval before use.
