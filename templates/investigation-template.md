# Investigation template

Copy this file into `investigations/NF-XXX/investigation-report.md` and replace every
placeholder. Delete guidance notes as you fill them in. Do not leave a section claiming
content that does not exist.

## 1. Executive summary

Link to `executive-summary.md`. One paragraph: what was investigated, main findings
(with finding IDs), confidence, and the recommended next step. No new claims here.

## 2. Investigation objectives

Written before analysis:

1. [Answerable question.]
2. [Answerable question.]

If objectives changed after analysis began, record the change and reason here.

## 3. Scope and methodology

- **Time range (UTC):** [...]
- **Hosts / networks in scope:** [...]
- **Out of scope:** [...]
- **Data source / capture point:** [...]
- **Data completeness:** [full packets / headers only / metadata; gaps]
- **Tools and versions:** [tool — version — purpose]
- **Filters/queries used:** [exact expressions; exclusions]

## 4. Evidence inventory

| Artifact | Type | Size (bytes) | SHA-256 | Source | Acquired (UTC) | Handling notes |
|---|---|---|---|---|---|---|
| [filename] | [type] | [bytes] | [hash] | [source] | [time] | [notes] |

If no artifacts: state that explicitly. Do not invent hashes or sizes.

## 5. Technical findings

### F-01 — [Title]

- **Observed:** [statement + source identifier (frame/connection/log line)]
- **Evidence-supported conclusion:** [inference + reasoning]
- **Interpretation / hypothesis:** [labeled; or "None"]
- **Confidence:** [high/moderate/low] — [basis]

Repeat. If there are no findings, write "No findings — no analysis was performed."

## 6. Timeline

See `timeline.md`. UTC, sourced, with gaps marked unknown. Include only evidence-backed
events plus labeled inferences.

## 7. Indicators of compromise

See `indicators-of-compromise.md`. Separate observed from hypothesized. No value without
a source.

## 8. Attack reconstruction

[Step-by-step only where each step is supported.] If not supported: "Not supported by
available data; no reconstruction is offered."

## 9. MITRE ATT&CK mapping

| Technique ID | Technique | Evidence | Confidence |
|---|---|---|---|
| [T####] | [name] | [finding/observation] | [high/moderate/low] |

If none is justified: "No mapping justified by the available evidence."

## 10. Findings and conclusions

- **Findings:** F-01, ...
- **Conclusions:** [what they mean, with reasoning]
- **Unresolved:** [questions and why they remain open]

## 11. Recommendations

| Priority | Recommendation | Addresses |
|---|---|---|
| [High/Medium/Low] | [action] | [F-01] |

## 12. Limitations

- [Data gaps / completeness]
- [Tool limitations]
- [Assumptions]
- [Sample size: <100 observations → "too few to trust"]

## 13. References and appendices

- [Sources]
- [Appendix: filters/queries, log extracts, extraction lists, hashes]

## Pre-commit check

- [ ] Every finding traceable to evidence.
- [ ] Executive summary matches the technical sections.
- [ ] No fabricated values; unknowns say "Not recorded."
- [ ] UTC/ISO 8601 timestamps.
- [ ] Tool versions recorded.
- [ ] Limitations stated.
- [ ] IOCs evidence-derived and labeled.
- [ ] No secrets, credentials, personal data, or raw captures.
- [ ] Links resolve; index updated if needed.
