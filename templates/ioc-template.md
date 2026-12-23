# Indicators of compromise template

Copy into `investigations/NF-XXX/indicators-of-compromise.md`.

## Rules

- Only values derived from the investigation.
- `observed` = present in the evidence; include the source.
- `hypothesized` = inferred; include the basis and what would validate it.
- Never include a value merely because it is plausible or commonly associated with a
  technique.
- Do not publish sensitive values (credentials, keys, personal data) — document that
  they exist and how they were handled.

## Observed indicators

| # | Type | Value | Context (where/when) | Source | Confidence |
|---|---|---|---|---|---|
| 1 | [ipv4/domain/uri/hash/...] | [value] | [artifact, time] | [artifact + id] | [high/moderate/low] |

## Hypothesized indicators

| # | Type | Value | Basis for hypothesis | What would validate it |
|---|---|---|---|---|
| 1 | [type] | [value] | [reasoning] | [test/evidence needed] |

## Notes

[False-positive considerations, related values that are not IOCs, distribution
restrictions, and any indicator that should not be shared.]
