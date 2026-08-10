# Codex backlog audit — public maintainer handoff

This directory is a public-safe derivative of the frozen openai/codex backlog audit. It contains **no private repository source and no copied raw issue-body corpus**. Each row links back to the public upstream GitHub issue.

Snapshot: openai/codex; **11,813 open issues** at the frozen collection boundary.

## Start here

1. **ISSUE_INDEX.csv** — one report row for every frozen issue. This is the complete indexed handoff.
2. **RETAINED_OPEN_SET.csv** — the 1,091 issues retained by the 90% campaign.
3. **CONSOLIDATION_QUEUE.csv** — the 10,722 issues proposed to close/consolidate, with policy/outcome fields.
4. **TRACKER_INDEX.csv** — the 969 retained engineering/product/docs taxonomy trackers.
5. **TAXONOMY_INDEX.csv** — all 1,081 taxonomy groups with counts and retained tracker where applicable.
6. **EVIDENCE_INDEX.csv** and **evidence/** — 14 deep technical evidence packets.
7. **METHODOLOGY.md** — how to interpret mapping, review depth, duplicate authority, and the 90% policy layer.
8. **CHECKSUMS.sha256** — integrity hashes for the bundle.

## Review-depth field

The bundle does not claim every issue received the same depth of manual root-cause analysis. review_depth is explicit:

- MANUALLY_PROMOTED_EVIDENCE — manually reviewed evidence changed/promoted the final closure decision.
- CURATED_EVIDENCE — issue has an explicit curated evidence disposition.
- DEEP_PACKET_REFERENCED — issue is referenced in a deep technical evidence packet.
- REPORT_EVIDENCE_GATE — the final audit decision is based on the report/indexed evidence and conservative closure gates, not a proven root.

This distinction is essential: **100% indexed/mapped/actioned does not mean 100% proven root cause**.

## 90% campaign

The modeled campaign marks 10,722 / 11,813 issues for closure or administrative consolidation. Administrative taxonomy consolidation is a repository-hygiene proposal, not technical duplicate authority, and requires maintainer approval.
