# Data dictionary

Definitions for ISSUE_INDEX.csv.

| Column | Meaning |
|---|---|
| issue_number | Upstream GitHub issue number. |
| issue_url | Direct URL to the upstream openai/codex issue. |
| title | Upstream issue title at the frozen snapshot boundary. |
| created_at | Issue creation timestamp from the frozen snapshot. |
| updated_at | Last-updated timestamp at the snapshot boundary. |
| days_since_update | Age of the last update relative to the audit execution date; useful for sorting, not closure authority by itself. |
| comments | GitHub comment count at the snapshot boundary. |
| reactions | Total GitHub reactions at the snapshot boundary. |
| labels | Semicolon-separated upstream labels at the snapshot boundary. |
| technical_domain | Broad technical/product area assigned by the audit. |
| surface_cohort | Domain plus product surface cohort used to narrow related reports. |
| symptom_class | Normalized symptom/request class. |
| taxonomy_id | Domain/surface/symptom work-area identifier used for grouped triage. |
| family_id | More specific symptom/root-family placement. Algorithmic placement is not duplicate proof. |
| family_anchor_issue | Representative issue number for the family placement. |
| mapping_tier | How the family mapping was produced, such as curated, exact-body, or unresolved/singleton mapping. |
| mapping_confidence | Confidence in family placement, separate from root-cause certainty. |
| mapping_basis | Short explanation for the family placement. |
| review_depth | Evidence-review level: MANUALLY_PROMOTED_EVIDENCE, CURATED_EVIDENCE, DEEP_PACKET_REFERENCED, or REPORT_EVIDENCE_GATE. |
| audit_disposition | Final audit classification based on the available evidence. |
| curated_disposition | Explicit evidence-backed curated disposition when one exists. |
| duplicate_authority | Whether the audit has evidence authority to treat a relation as a duplicate; taxonomy similarity alone never sets this. |
| deep_evidence_packets | Deep technical evidence packet references, if any. |
| exhaustive_maintainer_lane | Recommended maintainer workflow from the exhaustive triage pass. |
| exhaustive_closure_state | Closure/keep state from the evidence-conservative exhaustive pass. |
| exhaustive_authority | Additional manually reviewed authority used in the exhaustive pass, if any. |
| exhaustive_basis | Basis for the exhaustive-pass decision. |
| solution_status | Pointer to the evidence-backed solution layer: RESOLVED_UPSTREAM, RESOLUTION_READY, or FIX_CANDIDATE_NEEDS_VERIFICATION; blank when no defensible solution is established. |
| solution_reference | Primary fix/resolution reference from SOLUTION_INDEX.csv, such as a merged PR or reporter confirmation; blank when unavailable. |
| ninety_pct_outcome | Outcome under the optional aggressive cleanup model. This is secondary to the index. |
| counts_toward_90pct_close | YES/NO flag for the optional cleanup model, not a statement of technical duplicate/fix certainty. |
| proposed_state_reason | Suggested GitHub close reason under the applicable closure model. |
| consolidation_tracker | Representative tracker proposed by the optional administrative consolidation model. |
| policy_class | Whether the row is baseline evidence, protected, a retained tracker, or administrative consolidation. |
| policy_gate | Human/policy condition that must be satisfied before acting on the recommendation. |
| rationale | Short rationale for the recommended workflow/outcome. |
