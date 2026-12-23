# Timeline template

Copy into `investigations/NF-XXX/timeline.md`.

## Rules

- UTC, ISO 8601: `YYYY-MM-DDTHH:MM:SSZ`.
- Every row cites its source (artifact and identifier).
- `observed` = directly present in evidence.
- `inferred` = sequence or intent inferred; label and explain.
- `unknown` = data gap. Never write "no activity" for a period with no data.

## Events

| # | Time (UTC) | Actor / host | Source → destination | Description | Evidence reference | Type |
|---|---|---|---|---|---|---|
| 1 | [time] | [host] | [ip:port] → [ip:port] | [what the evidence shows] | [artifact + id] | observed |

## Gaps and unknowns

| Period (UTC) | Reason | Effect on conclusions |
|---|---|---|
| [start] → [end] | [capture gap / missing log] | [what cannot be concluded] |

## Notes

[Ordering ambiguity, clock/timezone issues, events that cannot be placed, events that
appear in one source but not another.]
