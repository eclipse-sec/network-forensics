# Investigation report — NF-001 (example format)

> **Example only.** No investigation was performed. This skeleton demonstrates the
> required 13-section structure. Replace every placeholder with evidence-derived
> content; leave a section only as "Not performed" with a reason.

## 1. Executive summary

[Link to `executive-summary.md`. One paragraph, no new claims.]

## 2. Investigation objectives

- [Question 1, written as an answerable question.]
- [Question 2.]

Objectives were defined before analysis. [Note if they changed and why.]

## 3. Scope and methodology

- **Time range:** [UTC, from the artifact; "Not recorded" if unknown.]
- **Hosts / networks:** [In scope.]
- **Out of scope:** [Explicitly excluded.]
- **Capture point / data source:** [Where the data came from and what it covers.]
- **Data completeness:** [Full packets / headers only / metadata; known gaps.]
- **Tools and versions:** [Tool — version — purpose.]
- **Filters and queries:** [Exact filters/queries used; exclusions noted.]

## 4. Evidence inventory

| Artifact | Type | Size | SHA-256 | Source | Acquired (UTC) | Handling notes |
|---|---|---|---|---|---|---|
| [filename] | [PCAP/etc.] | [bytes] | [hash] | [source] | [time] | [copy, read-only, derived files] |

If no artifacts were supplied, write: "No artifacts supplied; no analysis performed."

## 5. Technical findings

Each finding: ID, statement, evidence references, and confidence basis.

### F-01 — [Title]

- **Observed:** [What the artifact shows, with source identifier.]
- **Evidence-supported conclusion:** [Inference, and the reasoning.]
- **Interpretation / hypothesis:** [If any; label clearly.]
- **Confidence:** [High / moderate / low, with basis.]

Repeat for each finding. If there are no findings, write: "No findings — no analysis
was performed."

## 6. Timeline

See `timeline.md`. Include only sourced events in UTC, with gaps marked as unknown.

## 7. Indicators of compromise

See `indicators-of-compromise.md`. Separate observed values from hypothesized ones.

## 8. Attack reconstruction

[Describe the sequence only where evidence supports each step. If not supported, write:
"Not supported by available data; no reconstruction is offered."]

## 9. MITRE ATT&CK mapping

[Map only where justified. For each technique: ID, name, the evidence that supports the
mapping, and confidence. If none is justified, write: "No mapping justified by the
available evidence."]

## 10. Findings and conclusions

- **Findings:** [F-01, ...]
- **Conclusions:** [What the findings mean, with reasoning.]
- **Unresolved:** [Open questions and why.]

## 11. Recommendations

| Priority | Recommendation | Addresses |
|---|---|---|
| [High/Medium/Low] | [Action] | [Finding ID] |

Recommendations must be actionable and tied to findings. Include detection and response
actions where relevant.

## 12. Limitations

- [Data gaps, capture completeness, tool limitations, assumptions, sample size.]
- [Anything that would change the conclusion.]

## 13. References and appendices

- [Sources, tool documentation, sanitized excerpts, artifact hashes.]
- [Appendix: filters/queries, log extracts, extraction lists.]

---

*Review before commit: traceability, labels, UTC timestamps, tool versions, no secrets,
links, and index consistency.*
