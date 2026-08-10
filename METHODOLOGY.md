# Methodology and interpretation

## Frozen scope

The audit uses the frozen public open-issue snapshot described by SNAPSHOT.json. The raw issue-body corpus is intentionally not included in this public handoff; each issue is linked to its upstream public URL instead.

## Per-issue report

ISSUE_INDEX.csv merges activity metadata, hierarchy placement, final/exhaustive maintainer workflow, evidence depth, and the optional cleanup-model outcome. DATA_DICTIONARY.md defines every column.

## Mapping vs review depth

Every issue has a technical domain, surface cohort, symptom class, taxonomy, family placement, audit disposition, and workflow. Only curated/deep/manual evidence should be interpreted as deeper root/duplicate review. REPORT_EVIDENCE_GATE rows are intentionally conservative and must not be presented as proven root-cause analysis.

## Duplicate authority

Duplicate closure requires explicit evidence authority from the underlying audit. Taxonomy or family similarity alone never grants duplicate status.

## Activity fields

Created/updated timestamps, comment counts, reactions, labels, and days-since-update are included to make sorting/prioritization easier. Activity or age alone is not closure authority.

## Solution evidence

SOLUTION_INDEX.csv contains only issues with concrete resolution/fix evidence or an explicit current-verification gate. It separates verified/likely root cause, fix status/reference, evidence summary, verification requirement, and next technical action. The absence of a solution row means the audit did not establish a defensible solution.

## Optional cleanup model

Administrative consolidation uses not_planned only as a policy-gated repository-hygiene proposal and must not be represented as duplicate/fixed without independent evidence.

## Public-bundle boundary

This handoff excludes private repo history, raw full issue bodies, local usernames/paths, credentials, and unrelated workspace files. See PROVENANCE.md and LICENSE.md.
