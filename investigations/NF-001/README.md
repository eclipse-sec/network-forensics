# NF-001 — Example investigation folder

> **This is a format example, not an investigation.** No PCAP or artifact was
> supplied, no analysis was performed, and no findings exist. Every field below is a
> placeholder or a demonstration of where content belongs. Nothing here should be
> read as a conclusion about any network, host, or event.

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

**Pending / example only.** No evidence inventory, analysis, timeline, or indicators
have been produced.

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

This folder is a template-like example. It may be updated to improve the format, but
it must never be presented as a completed investigation or used to fill the root index
with a real entry.
