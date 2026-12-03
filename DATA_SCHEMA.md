# Open Parts Index — Initial Data Schema

This is a proposed schema for the pilot. It should be tested against real, lawfully sourced examples before being treated as final.

## Record fields

| Field | Meaning |
| --- | --- |
| record_id | Stable unique identifier for this relationship record |
| original_part_number | Branded or original part identifier |
| original_brand | Brand/manufacturer as stated by the source |
| candidate_part_number | Proposed replacement identifier |
| candidate_brand | Candidate brand/manufacturer as stated by the source |
| relationship | identical, equivalent or compatible |
| equipment_make | Equipment make, if supported |
| equipment_model | Exact equipment model or model range, if supported |
| specifications | Relevant dimensions and technical requirements, with units |
| evidence | List of sources and the specific claims each supports |
| status | Proposed, Under review, Verified, Rejected or Withdrawn |
| limitations | Unknowns, conflicts and restrictions |
| contributor | Public contributor identifier |
| verifier | Independent verifier identifier, when assigned |
| verified_date | Date of independent verification, if completed |
| price | Optional; include currency, source and observation date |
| license_notes | Source and contribution licensing information |

## Data rules

- Preserve identifiers exactly as shown by their sources.
- Always include units for dimensions and specifications.
- Do not infer missing equipment fitment.
- Separate multiple candidate relationships into separate records.
- Keep source evidence attached to the individual claims it supports.
- Never mark a record Verified until independent review is recorded.
- Record changes and corrections in version history.

## Format

JSON Lines or CSV may be selected for the first dataset after testing the schema against a few candidate records. The format is not yet finalized.
