# Eclipse-Sec — Network Forensics

Documented network forensic investigations from the Eclipse-Sec team.

This repository is a working record, not a course. Each investigation folder holds
the evidence inventory, the analysis, the timeline, and the indicators a second
analyst needs to reproduce the work. Findings are written down only where they are
supported by artifacts in hand; where something is unknown, the document says so.

**Repository status:** structure and templates are in place. `NF-001` is an
in-progress case (NetSupport RAT exercise): source material is present, but no
analysis or findings are recorded yet.

## Mission

Turn raw network artifacts into defensible written conclusions.

Concretely:

- Document investigations so they can be reproduced by another analyst with the
  same inputs and the same tool versions.
- Keep the line between observed data, evidence-backed conclusion, interpretation,
  and hypothesis visible in every document.
- Preserve evidence integrity: originals are never modified, and hashes are recorded
  before any analysis.
- Publish sanitized findings, not sensitive captures.

## What this repository is

- A collection of completed and pending network forensic investigations.
- A set of reproducible analysis methods and tool configurations used by the team.
- A set of templates so new investigations start from the same structure.

## What this repository is not

- Not a tutorial collection of generic examples with invented traffic.
- Not a substitute for a formal forensic report, legal opinion, or incident
  response engagement.
- Not a place to store PCAP files, credentials, private keys, or personal data.

## Investigation index

| ID | Investigation | Status | Primary focus |
|---|---|---|---|
| NF-001 | NetSupport RAT case (source material received; no findings recorded) | In progress | NetSupport RAT traffic attribution |

New rows are added when real investigation information is available. An entry never
appears here on the basis of a hypothesis or an unfinished review.

## Tools and technologies

| Tool | Role in this repository |
|---|---|
| Wireshark | Packet-level inspection, follow-stream, protocol dissection |
| Zeek | Connection, DNS, HTTP, and protocol logs for session-level correlation |
| Suricata | Signature-based alerts; an alert is a lead, not proof of compromise |
| tcpdump | Independent packet-level capture and validation |
| NetworkMiner | Host, file, and artifact extraction from captures |

Tool versions matter for reproducibility. Every analysis note records the tool and
version used.

## Methodology overview

The team follows a fixed sequence so that conclusions do not outrun evidence:

1. **Identify and acquire** — record the artifact, its hash, size, and source.
2. **Inventory and triage** — establish scope, time range, and what the data can and
   cannot answer.
3. **Analyze** — apply multiple views (packet-level, flow-level, alert-based) and
   record each observation with its source.
4. **Correlate** — compare tools, note agreements, contradictions, and gaps.
5. **Reconstruct** — build a timeline from evidence, not from narrative.
6. **Conclude** — separate facts, conclusions, interpretations, hypotheses, and
   unknowns.
7. **Report** — executive summary, technical detail, limitations, and recommendations.
8. **Review** — check links, hashes, secrets, and internal consistency before commit.

Full detail: [`methodology/investigation-workflow.md`](methodology/investigation-workflow.md).

## Repository structure

```text
network-forensics/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── .gitignore
├── methodology/
│   ├── README.md
│   ├── investigation-workflow.md
│   ├── evidence-handling.md
│   ├── network-analysis-methodology.md
│   ├── reporting-standards.md
│   └── Eclipse_Sec_Network_Forensics_Playbook_v2.pdf
├── investigations/
│   ├── README.md
│   └── NF-001/                  # NetSupport RAT case; findings pending
│       ├── README.md
│       ├── executive-summary.md
│       ├── investigation-report.md
│       ├── timeline.md
│       ├── indicators-of-compromise.md
│       ├── evidence/
│       │   ├── README.md
│       │   └── 2026-11-10-traffic-analysis-exercise.pcap.zip
│       ├── playbooks/
│       │   └── README.md
│       ├── analysis/
│       │   ├── wireshark.md
│       │   ├── zeek.md
│       │   ├── suricata.md
│       │   ├── tcpdump.md
│       │   └── networkminer.md
│       └── screenshots/
│           └── README.md
├── tools/
│   ├── README.md
│   ├── wireshark.md
│   ├── zeek.md
│   ├── suricata.md
│   ├── tcpdump.md
│   └── networkminer.md
├── templates/
│   ├── investigation-template.md
│   ├── executive-summary-template.md
│   ├── timeline-template.md
│   ├── ioc-template.md
│   └── evidence-log-template.md
└── docs/
    ├── glossary.md
    ├── network-protocols.md
    └── references.md
```

Additional investigation IDs are assigned sequentially (NF-002, NF-003, ...) and are
never reused.

## Documentation standards

Every investigation distinguishes, explicitly:

- **Observed facts** — directly present in the artifact, with a reference to it.
- **Evidence-supported conclusions** — inferred from observations, with the inference
  stated.
- **Analytical interpretations** — meaning assigned to the data, with reasoning.
- **Hypotheses requiring further validation** — not yet supported, labeled as such.
- **Unknowns** — information unavailable or out of scope.

Prohibited in documentation: invented packet contents, addresses, domains, timestamps,
malware families, attack techniques, or indicators. If a value is not in the evidence,
it is not written as if it were. Where a field is not yet known, the document says
"Not recorded" rather than leaving an ambiguous blank.

Timestamps are UTC and ISO 8601 (`YYYY-MM-DDTHH:MM:SSZ`) unless a source explicitly
uses another zone, which is then stated.

## Evidence handling

Original artifacts are never modified or overwritten. Hashes are recorded at intake
and again after analysis. Sensitive material stays out of the public repository by
default; publication requires sanitization and explicit authorization.

Full detail: [`methodology/evidence-handling.md`](methodology/evidence-handling.md).

## Contributing

Contributions are welcome in the form of corrections, additional analysis notes, and
improved templates. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) first.

Before opening a pull request, check:

- No fabricated findings or evidence.
- No secrets, credentials, or personal data.
- Relative links resolve and the investigation index is current.
- A commit message in the form `docs(NF-00X): <summary>`.

## License

Documentation in this repository is released under the
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
License (CC-BY-4.0) — see [`LICENSE`](LICENSE).

Attribution: "Eclipse-Sec Network Forensics," CC-BY-4.0. You may share and adapt the
material with attribution and a link to the license; no endorsement is implied. The
license covers this repository's documentation; it does not extend to third-party
material or external tool documentation that is only linked.

The repository currently contains documentation only. If source code is added later, it
will be licensed separately and stated here.

## Disclaimer

This repository contains documentation and methodology. It does not constitute legal
advice, a certified forensic opinion, or a guarantee of any particular outcome.
Investigations depend on the completeness and integrity of the artifacts available.
Absence of evidence in a capture is not evidence of absence of activity.
