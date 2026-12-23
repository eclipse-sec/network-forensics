# Investigation workflow

This is the sequence the team follows from intake to published report. Steps may be
revisited, but they are never skipped silently: if a step is not performed, the report
says why.

## 1. Intake and registration

Record, before analysis:

- Investigation ID (next unassigned).
- Title.
- Artifact filename(s) and type (PCAP, Zeek log, Suricata alert, flow export, etc.).
- SHA-256 hash, file size, and acquisition source/date if known.
- Analyst(s).
- Date of analysis.
- Tools and versions.
- Objectives: the specific questions the investigation must answer.
- Scope: time range, hosts, networks, and anything explicitly out of scope.

Objectives should be written as answerable questions, e.g. "Did host X contact host Y
on port Z during the window, and what was transferred?" Not "investigate the incident."

If any intake field is unknown, record "Not recorded." Do not infer it.

## 2. Evidence intake and integrity

1. Copy the artifact to working storage; never analyze the only copy.
2. Compute SHA-256 of the original and of the working copy; compare.
3. Record the hash in the evidence log.
4. Note read-only handling where the platform allows it.
5. If the artifact arrives from another party, record who supplied it and when.

See [`evidence-handling.md`](evidence-handling.md).

## 3. Scoping and triage

- Establish the time range from the artifact itself, not from a guess.
- Identify interfaces, capture point, and any known capture gaps.
- Determine whether the data is full packets, headers only, or metadata.
- List what the capture can and cannot answer. A partial capture limits conclusions.
- Produce a short scope statement to anchor the report.

## 4. Analysis

Use multiple views:

- Packet-level (e.g. Wireshark, tcpdump) for protocol behavior and payloads when needed.
- Flow/connection logs (e.g. Zeek) for volume, duration, and session patterns.
- Signature alerts (e.g. Suricata) for candidate activity — treated as leads.
- Extraction (e.g. NetworkMiner) for hosts, files, and artifacts.

For each observation record: what was seen, where (file, log, packet/connection
identifier), and the tool/version used. Observations go into the analysis notes, not
straight into the executive summary.

See [`network-analysis-methodology.md`](network-analysis-methodology.md).

## 5. Correlation

Compare across tools and note:

- **Agreements** — independent sources that point the same way.
- **Contradictions** — where sources disagree; resolve or document as unresolved.
- **Gaps** — what one tool sees that another does not, and why (different data
  sources, logging scope, timestamps).

An IDS alert is not proof of a successful intrusion. A connection is not proof of
intent. State the inference explicitly.

## 6. Reconstruction

Build the timeline from evidence entries, ordered by UTC time. Each entry cites its
source. Distinguish:

- Events observed directly.
- Inferences about sequence or intent.
- Periods with no data (unknowns, not "nothing happened").

Do not fill gaps with plausible narrative. If the order cannot be established, say so.

## 7. Conclusions and findings

Separate:

- **Findings** — supported by evidence, with references.
- **Conclusions** — what the findings mean, with the reasoning stated.
- **Interpretations** — meaning assigned to the data.
- **Hypotheses** — not yet supported, listed as such.
- **Unknowns** — unavailable or out of scope.

Every finding gets an identifier (F-01, F-02, ...) so it can be referenced in the
executive summary, timeline, and recommendations.

## 8. Reporting

Produce, at minimum:

1. Executive summary (readable by a non-technical reader).
2. Objectives.
3. Scope and methodology.
4. Evidence inventory.
5. Technical findings.
6. Timeline.
7. Indicators of compromise.
8. Attack reconstruction, where supported (otherwise state that it is not).
9. MITRE ATT&CK mapping, where justified — not by default.
10. Findings and conclusions.
11. Recommendations.
12. Limitations.
13. References and appendices.

Templates live in [`templates/`](../templates/). See
[`reporting-standards.md`](reporting-standards.md).

## 9. Review before commit

Check:

- Every finding is traceable to evidence.
- No fabricated values; unknown fields say "Not recorded."
- UTC timestamps and ISO 8601 format.
- Tool versions present.
- Links resolve; investigation index is current.
- No secrets, credentials, personal data, or raw captures.
- Consistency of IDs, timestamps, and terminology across documents.
- Multiple-testing disclosure if more than one variant was tested.

## 10. Publish and maintain

- Commit with a descriptive message: `docs(NF-00X): <summary>`.
- Do not overwrite or delete prior investigations without explicit approval.
- Update the investigation index only when real information is available.
- Record what remains unresolved so a future analyst can continue rather than restart.
