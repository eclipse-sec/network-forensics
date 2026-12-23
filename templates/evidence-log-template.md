# Evidence log template

Copy into `investigations/NF-XXX/evidence/README.md`.

## Intake record

| # | Original filename | Type | Size (bytes) | SHA-256 | Acquisition source | Acquired (UTC) | Supplied by | Handling notes |
|---|---|---|---|---|---|---|---|---|
| 1 | [filename] | [type] | [bytes] | [hash] | [source] | [time] | [party] | [notes] |

Unknown values: "Not recorded." Do not estimate.

## Integrity checks

| Artifact | Hash at intake | Hash after analysis | Match | Notes |
|---|---|---|---|---|
| [filename] | [hash] | [hash] | [yes/no] | [mismatch action] |

## Derived artifacts

| File | Derived from | Method | SHA-256 | Created (UTC) | Notes |
|---|---|---|---|---|---|
| [file] | [source] | [filter/extract] | [hash] | [time] | [labeled derived] |

## Redaction / sanitization log

| Artifact | Redaction applied | Reason | Authorized by | Date (UTC) |
|---|---|---|---|---|
| [artifact] | [what was changed] | [why] | [who] | [time] |

## Handling notes

- Originals preserved; never modified.
- Working copies hashed and compared before analysis.
- Derived files named distinctly and labeled.
- Custody/transfer records where required: from, to, date/time UTC, purpose.
- Retention/disposal per policy; no deletion during an active investigation.
