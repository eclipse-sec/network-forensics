# Network analysis methodology

This document explains how the team moves from network artifacts to findings. It
describes the views available and how observations are recorded, not any particular
investigation.

## Views of the data

| View | Typical sources | What it answers well | What it does not |
|---|---|---|---|
| Packet-level | Wireshark, tcpdump | Protocol behavior, flags, payloads, timing | Volume at scale; needs filtering |
| Flow/connection | Zeek conn, http, dns, ssl | Session patterns, volume, duration, rare pairs | Payload detail unless logged |
| Signature | Suricata alerts | Candidate matches against rules | False positives; not proof of success |
| Extraction | NetworkMiner | Hosts, files, credentials/artifacts present | Context; extraction may miss or misparse |

No single view is authoritative. Findings are strongest when independent views agree
or when disagreement is explained.

## Observation record

For each observation, capture:

- **Statement** — what was seen, in one sentence.
- **Source** — artifact, file/log, and identifier (frame number, connection ID, log
  line, alert signature).
- **Time** — UTC, ISO 8601, with the source's time basis noted if different.
- **Tool/version** — the analysis tool and version.
- **Confidence basis** — direct observation, inference, or unresolved.

Observations are numbered (O-01, O-02, ...) and referenced by findings.

## Analytical practices

- **Filter deliberately.** Record the filter or query used. A filter that excludes
  traffic can hide the answer; note exclusions.
- **Check the baseline.** Compare against expected behavior for the host/network when
  a baseline exists. Without one, say so; do not call traffic anomalous without a
  reference.
- **Distinguish volume from behavior.** High bytes may be backup or update traffic.
  Protocol and endpoint context matter.
- **Follow the endpoint, not just the flow.** Resolve names only with documented
  method and note cache/TTL/ambiguity. IP alone is not identity.
- **Treat alerts as leads.** Record the rule, signature, and false-positive
  considerations. Correlate with other evidence before concluding.
- **Validate independently.** Where possible, confirm a packet-level claim with a
  second tool or a direct record (e.g. tcpdump capture or log line).
- **Avoid timestamp confusion.** Note capture clock, event time, and any timezone;
  NTP drift or capture gaps can reorder events.
- **State sample size.** With fewer than 100 observations in a category, label the
  result "too few to trust" and do not generalize.
- **Disclose variants.** If multiple thresholds, filters, or interpretations were
  tested, count them and apply a multiple-testing adjustment before reporting a
  standout result.

## Correlation

For each finding, record:

- Which sources support it.
- Which sources contradict it, and the resolution or open question.
- What remains unverified.

A finding with one source is a lead. A finding with independent corroboration is a
conclusion. A conclusion should say what would change it.

## Reporting the limits

Every analysis section states:

- What the data covers (time, hosts, capture point).
- What it does not cover.
- Known gaps, drops, or incomplete logs.
- Assumptions made.

If the evidence cannot support a conclusion, the correct output is "not supported by
available data," not a plausible alternative.
