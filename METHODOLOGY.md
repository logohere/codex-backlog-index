# Methodology and interpretation

## Frozen scope

The audit uses the frozen public open-issue snapshot described by the snapshot manifest. The raw issue-body corpus is intentionally not included in this public handoff; each issue is linked to its upstream public URL instead.

## Per-issue report

ISSUE_INDEX.csv merges the hierarchy map, final/exhaustive maintainer workflow, evidence depth, and 90% campaign outcome. It is the answer to “where is the information for every indexed issue?”

## Mapping vs review depth

Every issue has a technical domain, taxonomy, family placement, audit disposition, workflow, and campaign outcome. Only curated/deep/manual evidence should be interpreted as deeper root/duplicate review. REPORT_EVIDENCE_GATE rows are intentionally conservative and must not be presented as proven root-cause analysis.

## Duplicate authority

Duplicate closure requires explicit evidence authority from the underlying audit. Taxonomy or family similarity alone never grants duplicate status. The 90% administrative campaign uses not_planned for policy-gated consolidation and must not be represented as duplicate/fixed.

## Evidence preservation

Before administratively consolidating a child issue, preserve or link materially distinct logs, reproduction details, diagnostic IDs, platform/version evidence, product-demand context, or evidence suggesting a separate root on the retained tracker.

## Public-bundle boundary

This handoff contains only derivative indexes, public issue URLs/titles, audit decisions, methodology, and deep evidence summaries. It excludes the private repo history, raw full issue bodies, local paths, credentials, and unrelated workspace files.
