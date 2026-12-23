# NF-001 — NetSupport RAT case (source material received, findings pending)

> **Status: case in progress, not a completed investigation.** The encrypted evidence
> archive and the team's case playbooks are present. No analysis results, findings,
> timeline, or indicators have been recorded yet. Fields that describe findings remain
> placeholders.

## Purpose

This folder shows the expected structure and level of detail for a completed
investigation. A real investigation (`NF-002`, for example) replaces the placeholders
with evidence-derived content and removes this notice.

## Investigation metadata

| Field | Value |
|---|---|
| Investigation ID | NF-001 (example) |
| Title | Not recorded — no investigation performed |
| PCAP filename | Not recorded |
| PCAP SHA-256 | Not recorded |
| Investigation date | Not recorded |
| Analyst(s) | Not recorded |
| Tools and versions | Not recorded |
| Objectives | Not recorded |
| Scope | Not recorded |

## Status

**In progress.** Source material is present: an encrypted PCAP archive (password not
held in this repository) and four case playbooks. No evidence has been opened, no
analysis performed, and no findings produced. The example-folder placeholders remain
in place until the analysis is written up.

## What a completed folder would contain

- `executive-summary.md` — bottom line for a non-technical reader, with confidence and
  limitations.
- `investigation-report.md` — the full 13-section report.
- `timeline.md` — UTC, sourced events; explicit gaps.
- `indicators-of-compromise.md` — observed vs hypothesized, with context.
- `evidence/README.md` — artifact inventory, hashes, sizes, handling notes.
- `analysis/*.md` — per-tool notes with filters, queries, tool versions, and what was
  observed.
- `screenshots/README.md` — list of sanitized images and what each shows.

## How to use this example

Follow [`../../methodology/investigation-workflow.md`](../../methodology/investigation-workflow.md)
and the templates in [`../../templates/`](../../templates/). Assign the next available ID
(NF-002) rather than reusing NF-001.

## Change control

Source material may be added and the record updated as the case progresses. This
folder must not be presented as a completed investigation until findings, timeline,
and indicators have been written and reviewed. Do not reuse NF-001 for another case.
