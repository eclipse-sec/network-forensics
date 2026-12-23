# Methodology

This directory holds the methods the team applies to every investigation. It is
intended to be stable: methods change deliberately, not per investigation.

## Documents

| Document | Purpose |
|---|---|
| [`investigation-workflow.md`](investigation-workflow.md) | The end-to-end sequence, from intake to published report |
| [`evidence-handling.md`](evidence-handling.md) | Acquisition, hashing, storage, chain of custody, sanitization |
| [`network-analysis-methodology.md`](network-analysis-methodology.md) | How packet, flow, and alert data are turned into findings |
| [`reporting-standards.md`](reporting-standards.md) | Structure, language, and labeling rules for reports |
| [`Eclipse_Sec_Network_Forensics_Playbook_v2.pdf`](Eclipse_Sec_Network_Forensics_Playbook_v2.pdf) | Operational v2.0 PCAP playbook (team standard, PDF companion) |

## Operational companion

The team's operational PCAP playbook is published as a PDF:
[`Eclipse_Sec_Network_Forensics_Playbook_v2.pdf`](Eclipse_Sec_Network_Forensics_Playbook_v2.pdf)
(v2.0, 23 December 2026). It is the controlled working standard; these Markdown pages
summarize the same method. Where they differ, the playbook governs operational
procedure, and a difference should be noted in any investigation that relies on it.

## Guiding principles

1. **Evidence first.** A conclusion is written only after the observation that
   supports it is recorded.
2. **Reproducible.** Another analyst with the same inputs and tool versions reaches
   the same observations.
3. **Honest about limits.** Scope, gaps, and unknowns are part of the result.
4. **No fabrication.** If the data is not there, the document says it is not there.
5. **Multiple views.** One tool's output is a view, not the whole picture.

## Applying these documents

- Start each investigation with [`investigation-workflow.md`](investigation-workflow.md).
- Record every artifact through [`evidence-handling.md`](evidence-handling.md) before
  analysis.
- Use [`network-analysis-methodology.md`](network-analysis-methodology.md) when turning
  captures, flows, and alerts into findings.
- Write the final report to [`reporting-standards.md`](reporting-standards.md).
