# Evidence handling

Evidence integrity is mandatory. The rules below apply to PCAPs, logs, extracts, and
any other artifact.

## Intake record

For every artifact, record:

| Field | Notes |
|---|---|
| Original filename | As supplied, unmodified |
| SHA-256 | Computed before analysis; recomputed after any working copy is made |
| File size | Bytes, at intake |
| Artifact type | PCAP/PCAPNG, Zeek log, Suricata eve.json, flow export, etc. |
| Acquisition source | Device, capture point, or submitting party, if known |
| Acquisition date | UTC, if known |
| Supplied by | Person or system, if known |
| Handling notes | Read-only copy, working copy location, redactions applied |

Unknown values are recorded as "Not recorded." They are not filled by assumption.

## Integrity procedure

1. Work on a copy. The original is preserved and, where possible, marked read-only.
2. Hash the original and the copy; compare before analysis.
3. Record the hash in the evidence log and in the investigation's evidence inventory.
4. If a working copy is modified (filters, extraction, sanitization), keep the
   original hash separate from any derived artifact hash and label derived files as
   derived.
5. Recompute hashes after analysis and report any mismatch immediately; a mismatch
   stops the analysis until resolved.

Never silently modify original evidence. Derived artifacts are new files with their
own names and hashes.

## Storage and handling

- Store artifacts in a location with access limited to the analysis team.
- Keep a written record of where each copy lives and who has access.
- Do not copy artifacts to personal devices, cloud sync folders, or public locations
  without authorization.
- Preserve timestamps and metadata where the platform allows; note any conversion
  (e.g. PCAP to PCAPNG) as a derived step.

## Publication and sanitization

Raw PCAPs are not committed to this repository by default. Publish:

- Sanitized findings and summaries.
- Metadata necessary to reproduce the analysis (tool versions, filters, query logic,
  log schemas) without sensitive content.
- Screenshots with identifiers, addresses, and payloads redacted where required.

Before any artifact leaves the team's control:

1. Determine what is sensitive: credentials, tokens, private keys, personal data,
   internal hostnames/IPs, payloads, or confidential organizational traffic.
2. Redact or replace consistently; document what was changed and why.
3. Verify the sanitized artifact still answers the investigation question.
4. Obtain explicit authorization from the responsible party.
5. Record the authorization and the redaction log in the evidence folder.

If an artifact cannot be safely published, say so in the report and describe the
analysis at the appropriate level of abstraction instead.

## Chain of custody

Where the investigation requires a custody record, include: artifact identifier,
description, hash, each transfer (from, to, date/time UTC, purpose), and storage
location. A simple evidence log is sufficient for routine work; a formal form is used
when the matter requires it.

## Disposal

Retention and disposal follow the team's policy and any applicable legal or contractual
requirement. Do not delete evidence during an active investigation. Any disposal is
recorded with date, reason, and approver.
