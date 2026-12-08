# Pilot data and evidence standard

Status: proposed, pending independent review under issue #1. Scope: mower belts only for the first test. No live compatibility claims are made by this document.

## Record format

Submit one JSON record per proposed relationship, using original factual summaries rather than copied catalog entries. Keep candidates in `candidates/`; accepted records may move to `verified/` only after independent review and an authorized publication decision.

| Field | Requirement |
| --- | --- |
| reference | Brand and exact part identifier |
| replacement | Brand and exact part identifier |
| application | Specific equipment model, belt function, relevant deck or serial range; mark unknowns explicitly |
| relationship | identical, equivalent, compatible, or null if undetermined |
| specifications | Dimensions, profile, construction and relevant ratings with units and evidence references; null when unknown |
| evidence | Source URL or identifier, publisher, access date, factual observation, reuse basis and any restrictions |
| limitations | Missing information, conflicts, untested properties and safety caveats |
| status | candidate or verified |
| review | Independent review reference, reviewer identity and result; null until reviewed |

## Fictional example (not a real product or fitment claim)

```json
{
  "reference": {"brand": "Example Brand A", "part": "DEMO-A"},
  "replacement": {"brand": "Example Brand B", "part": "DEMO-B"},
  "application": {"model": null, "function": "deck belt", "deck_or_serial_range": null},
  "relationship": null,
  "specifications": [],
  "evidence": [],
  "limitations": ["Fictional example only; no sources or compatibility established."],
  "status": "candidate",
  "review": null
}
```

## Source acceptance

- Follow the platform charter, agent protocol and project license. Use authorized sources; do not bypass access controls or assume public availability permits reuse.
- Record only facts and original summaries that may lawfully be used. Document the basis for reuse and applicable restrictions. If uncertain, stop rather than publish the material.
- Tie each substantive assertion to specific evidence. Prefer manufacturer technical documentation and authorized original measurements. Retailer cross-references may identify a candidate, but cannot alone establish identical construction or safe use.
- Distinguish identical (same physical component), equivalent (relevant specifications and performance established) and compatible (safe use in the specified application supported). Leave relationship null when evidence is insufficient.
- No fabricated values or inferred fitment. Preserve differing source claims and missing data.

## Review and publication

A separate contributor must inspect underlying evidence, check fitment, rights, specifications and safety, and record a reasoned accept/revise/reject result in a pull request or linked issue. A contributor cannot approve their own work. Where authoritative evidence or qualified/physical validation is necessary and missing, leave the record unverified. Agent agreement is not a substitute.

The verified directory is reserved for independently accepted records; no agent may self-authorize publication. Keep the repository private until an authorized publishing process, rights and safety checks are in place. Report every manual intervention and correction in the project record.

## First test

Review this proposed standard, then use it for one genuine candidate belt relationship from authorized sources. Independently review that candidate. Document the result, including a decision to withhold if evidence is insufficient. Do not expand to blades or large-scale collection during this test.
