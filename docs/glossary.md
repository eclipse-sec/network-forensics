# Glossary

Definitions are working definitions for this repository. Contexts vary; when a term
is used in a specific investigation, the report's usage governs.

## Evidence and process

- **Acquisition** — copying an artifact in a controlled way while preserving its
  integrity.
- **Artifact** — any data retained for analysis: capture, log, export, extract.
- **Chain of custody** — documented record of an artifact's handling and transfers.
- **Derived artifact** — a new file produced by analysis (filtered capture, extract,
  report); it has its own hash and is not the original.
- **Evidence log** — record of artifacts, hashes, sources, and handling.
- **Hash (SHA-256)** — fixed-length fingerprint of a file's bytes; used to detect
  changes. Equal hashes indicate equal bytes at the time computed; they do not prove
  authenticity by themselves.
- **Integrity** — the property that data has not been altered undetected.
- **Sanitization** — removing or altering sensitive content before publication.
- **Redaction** — masking/removing specific values; must be irreversible enough for the
  threat model.

## Network and traffic

- **Capture point / sensor** — where traffic was observed; determines what can be seen.
- **Capture gap** — a period or range not captured, or incomplete data.
- **Conversation / flow** — traffic between two endpoints, often described by a
  five-tuple (source IP, source port, destination IP, destination port, protocol).
  Flows are a modeling choice; definitions vary by tool.
- **Five-tuple** — the four addresses/ports plus protocol commonly used to identify a
  flow.
- **Frame / packet** — a unit on the wire; a frame includes link-layer headers, a packet
  the network layer treats as a unit.
- **MTU / fragmentation** — maximum transmission unit and splitting of large IP packets;
  fragmentation can complicate reassembly and inspection.
- **Snapshot length** — the maximum number of bytes captured per packet; a small value
  truncates payloads.
- **Timestamp** — when a record was created. Capture time, event time, and log time can
  differ; state the basis and timezone.
- **UTC / ISO 8601** — Coordinated Universal Time and the date/time format used here:
  `YYYY-MM-DDTHH:MM:SSZ`.

## Protocols and behavior

- **Handshake (TCP)** — the sequence (typically SYN, SYN-ACK, ACK) that establishes a
  connection; its absence or incompleteness can indicate a scan, failure, or capture
  limit.
- **Flag (TCP)** — control bit such as SYN, ACK, FIN, RST, PSH, URG. Flag patterns are
  hints, not conclusions.
- **Retransmission** — resending an unacknowledged segment; can indicate loss, delay,
  or capture artifacts.
- **Port** — a transport-level identifier. A port suggests a conventional service but
  does not prove one; services can listen elsewhere.
- **DNS** — name resolution. Record types include A/AAAA (addresses), CNAME (alias),
  MX (mail), NS (name servers), TXT (arbitrary text). Query patterns can be suggestive
  but often have legitimate explanations.
- **HTTP** — application request/response protocol. Methods (GET, POST, ...), status
  codes, headers, and bodies. User-Agent and similar fields can be spoofed.
- **HTTP/2 / HTTP/3** — binary-framed HTTP; HTTP/3 runs over QUIC (UDP). Framing can
  make inspection different from HTTP/1.1.
- **TLS** — encrypted transport. Handshake messages include versions, cipher suites,
  and (often) a server name indicator (SNI); certificate details may be visible
  depending on version and configuration. Without keys, content is opaque.
- **ECH (Encrypted Client Hello)** — a mechanism to encrypt the SNI, reducing
  visibility of the target name. If present, absence of SNI is not evidence of hiding.
- **DHCP** — dynamic host configuration; can supply addresses, options, and host
  identifiers.
- **ARP** — local address resolution; lacks authentication, so spoofing is possible.
- **ICMP** — control/error messages for IP; echo request/reply are common. Tunneling is
  possible but not typical.
- **SSH / SMB** — encrypted remote shell (commonly TCP/22) and file/printer sharing
  (commonly TCP/445, with legacy NetBIOS ports). Both can be legitimate administrative
  or file-transfer traffic.

## Analysis and reporting

- **Observation** — a recorded statement about what the evidence shows, with a source.
- **Finding** — an observation or set of observations that supports a conclusion, with
  an ID and references.
- **Conclusion** — an inference drawn from findings; the reasoning should be stated.
- **Interpretation** — meaning assigned to data; alternatives should be considered.
- **Hypothesis** — an unvalidated explanation; state what would test it.
- **Unknown / data gap** — information not available; not the same as "nothing happened."
- **IOC (indicator of compromise)** — a value or artifact suggesting compromise, e.g. an
  address, domain, hash, or file. Observed vs hypothesized must be labeled.
- **TTP (tactic, technique, procedure)** — a adversary's behavior pattern; ATT&CK maps
  techniques, not a single indicator.
- **False positive** — an alert or detection that does not correspond to the real
  condition. **False negative** — a missed condition.
- **Baseline** — reference behavior for a host/network/time period. Without one,
  "anomalous" is hard to justify.
- **Sample size** — the number of observations in a category. Under 100 is labeled
  "too few to trust" in this repository and is not generalized.
- **Multiple testing** — testing many variants/thresholds raises the chance of a
  standout result by chance; disclose the count and adjust before claiming an effect.
- **Correlation** — comparing independent sources to find agreement, contradiction, or
  gaps.
