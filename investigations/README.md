# Investigations

Each investigation is a folder named by its ID (`NF-001`, `NF-002`, ...). The folder
is the unit of record: it contains the report, timeline, indicators, evidence
inventory, per-tool analysis notes, and any sanitized screenshots.

## Current index

| ID | Investigation | Status | Primary focus |
|---|---|---|---|
| NF-001 | NetSupport RAT case — source material received, analysis pending | In progress | NetSupport RAT traffic attribution |

## Adding an investigation

1. Confirm the ID is unused.
2. Create `investigations/NF-XXX/` with the standard structure (see the root README
   tree).
3. Copy the templates from [`../templates/`](../templates/).
4. Complete the evidence log before analysis.
5. Write objectives and scope before conclusions.
6. Fill analysis notes per tool only where data exists.
7. Complete the report, timeline, and indicators.
8. Update this index and the root README index only when real information exists.

## Standard contents

```text
NF-XXX/
├── README.md                  # investigation summary and status
├── executive-summary.md
├── investigation-report.md
├── timeline.md
├── indicators-of-compromise.md
├── evidence/
│   └── README.md              # evidence log and integrity notes
├── analysis/
│   ├── wireshark.md
│   ├── zeek.md
│   ├── suricata.md
│   ├── tcpdump.md
│   └── networkminer.md
└── screenshots/
    └── README.md
```

Not every tool is relevant to every investigation. An analysis file that was not used
should say so briefly rather than being omitted silently.

## Rules

- Never overwrite a completed investigation. Corrections are additive and explained.
- Do not copy raw captures into the repository.
- Do not record findings that are not supported by artifacts.
- Keep IDs sequential and never reused.
