# Tools

Notes on the tools the team uses for network forensic analysis. These are method
documents, not investigation results. Tool versions and configurations matter for
reproducibility, so record them in every investigation.

## Index

| Tool | Role | Document |
|---|---|---|
| Wireshark | Packet-level inspection, protocol dissection, stream analysis | [`wireshark.md`](wireshark.md) |
| Zeek | Connection, DNS, HTTP, TLS, and file metadata logs | [`zeek.md`](zeek.md) |
| Suricata | Signature-based intrusion detection and alerting | [`suricata.md`](suricata.md) |
| tcpdump | Command-line packet capture and independent validation | [`tcpdump.md`](tcpdump.md) |
| NetworkMiner | Host, file, and artifact extraction from captures | [`networkminer.md`](networkminer.md) |

## General rules

- Record the tool name, version, and relevant options/settings in the investigation.
- Use read-only operations on originals; work on copies.
- Treat tool output as one view. Correlate with at least one other view where the
  finding matters.
- Note what the tool cannot see (encrypted payloads without keys, sensor placement,
  capture gaps, extraction limits).
- Do not paste raw capture contents or sensitive extracted data into public notes.
- If a tool's output is ambiguous, state that rather than choosing the most dramatic
  reading.

## Choosing a tool for a question

- Need protocol behavior or exact packet content? Packet-level tool.
- Need session patterns, volume, or high-level logs at scale? Flow/protocol log tool.
- Need candidate matches quickly? IDS/IPS alerts, then verify.
- Need files or hosts extracted? Extraction tool, with awareness of framing limits.

The right combination depends on the objective and the available artifacts. A single
tool is a starting point, not a conclusion.
