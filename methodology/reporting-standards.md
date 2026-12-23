# Reporting standards

Reports must be usable by two audiences: a non-technical reader who needs the
bottom line, and an analyst who needs to reproduce the work.

## Required structure

1. **Executive summary** — what was investigated, what was found, confidence, and
   what is recommended. No jargon without explanation. No findings that the technical
   sections do not support.
2. **Investigation objectives** — the questions asked, written before conclusions.
3. **Scope and methodology** — time range, hosts, capture point, tools/versions,
   filters used, and what was excluded.
4. **Evidence inventory** — artifacts, hashes, sizes, sources, and handling notes.
5. **Technical findings** — numbered findings, each with observations, sources, and
   reasoning. Include the analysis detail a reproducer needs.
6. **Timeline** — UTC, ordered, each entry sourced; note gaps and unknowns.
7. **Indicators of compromise** — only values actually present in the evidence; include
   type, value, context, and whether observed or hypothesized. Clearly separate the
   two.
8. **Attack reconstruction** — only where supported. If not supported, state that
   explicitly rather than inventing a narrative.
9. **MITRE ATT&CK mapping** — only where justified by evidence. Do not map technique
   IDs as a checklist; note the evidence for each mapping and the confidence.
10. **Findings and conclusions** — restate the supported findings, the conclusions, and
    what remains unresolved.
11. **Recommendations** — actionable, prioritized, and tied to the findings. Include
    detection and response actions where relevant.
12. **Limitations** — data gaps, capture completeness, tool limitations, assumptions,
    and sample-size caveats.
13. **References and appendices** — sources, tool documentation, log excerpts, and
    sanitized artifacts, with hashes where relevant.

## Labeling claims

Use these labels consistently:

- **Observed fact** — directly present in the artifact, cited.
- **Evidence-supported conclusion** — inference from observations; state the inference.
- **Interpretation** — meaning assigned; state reasoning and alternatives considered.
- **Hypothesis** — not yet supported; say what would validate it.
- **Unknown** — unavailable or out of scope.

Every significant finding gets an ID (F-01, ...) and appears in the relevant sections
with the same ID. Executive summaries must not contain a claim absent from the
technical sections.

## Language

- Prefer specific, verifiable statements over adjectives. "Host A sent 12,480 bytes to
  host B on TCP/443 between T1 and T2" beats "large data transfer."
- Do not assert intent, ownership, or malware identity without support. Use
  "consistent with," "cannot be determined," or "no evidence of" accurately.
- Do not treat an alert, a connection, or a name resolution as proof of compromise.
- State uncertainty plainly. "Not recorded" is acceptable; a guess is not.
- Use UTC and ISO 8601: `YYYY-MM-DDTHH:MM:SSZ`. If a source uses another zone, state it
  and convert for the timeline.

## Indicators of compromise

An IOC is a value observed in evidence, or a value hypothesized from evidence. For
each, record:

- Type (IPv4/IPv6, domain, URI, file hash, registry key, etc.).
- Value.
- Context: where seen, when, and in what artifact.
- Status: observed in evidence vs hypothesized.
- Confidence and any false-positive considerations.

Never include an IOC that was not derived from the investigation. A list of "possible"
IOCs should be labeled as hypotheses with the basis stated.

## Sample size and multiple testing

- Any method with fewer than 100 observations in the relevant category is labeled
  "too few to trust" and is not generalized.
- If multiple variants, thresholds, or filters were tested before selecting a result,
  disclose the count and apply a multiple-testing correction. A single standout among
  many tests is not, by itself, evidence of an effect.

## Review checklist

- [ ] Every finding traceable to evidence with an ID.
- [ ] Executive summary matches technical sections.
- [ ] No fabricated values; unknowns marked "Not recorded."
- [ ] UTC timestamps; time basis stated.
- [ ] Tool versions recorded.
- [ ] Limitations and sample-size caveats present.
- [ ] IOCs are evidence-derived and labeled observed vs hypothesized.
- [ ] No secrets, credentials, personal data, or raw captures.
- [ ] Links resolve; investigation index current.
