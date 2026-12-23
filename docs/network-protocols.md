# Network protocols

Reference for reading network evidence. Ports and behaviors are conventional defaults;
they are not proof of a service or intent. Always corroborate with the actual record.

## Layer view

| Layer | Examples | What it can show | What it often hides |
|---|---|---|---|
| Application | DNS, HTTP, TLS, SSH | Names, requests, handshake metadata, sometimes content | Payloads of encrypted protocols |
| Transport | TCP, UDP, QUIC | Ports, flags, sequencing, reliability cues | Application semantics |
| Network | IPv4, IPv6 | Addresses, TTL, fragmentation, transport protocol | Intrastructure policy; NAT effects |
| Link | Ethernet, Wi-Fi | MAC addresses, frame types, local topology | Anything beyond the segment; MACs can be spoofed/randomized |

## Common protocols

- **TCP** — connection-oriented. Three-way handshake (SYN, SYN-ACK, ACK), sequence/ack
  numbers, flags (FIN, RST, PSH, URG), windows, retransmissions. Useful for
  connection establishment, teardown, and reliability behavior. A connection is not
  proof of what was said or intended.
- **UDP** — connectionless. No handshake; ports and payloads are the main signals.
  Common for DNS, DHCP, NTP, and QUIC. Absence of retries/ack does not imply failure.
- **QUIC** — transport over UDP, with TLS 1.3 integrated; used by HTTP/3. Metadata
  visibility is reduced compared with TCP/TLS in some respects.
- **DNS** — resolution queries/responses. Record types: A/AAAA (addresses), CNAME
  (alias), MX (mail), NS (name servers), TXT (text). Look at question/answer
  consistency, volume, timing, and unusual names — but interpret with legitimate
  explanations (CDN, dynamic DNS, mail, telemetry).
- **HTTP** — request/response. Methods, status codes, headers, bodies. HTTP/1.1 is
  text-oriented; HTTP/2 is binary-framed; HTTP/3 runs over QUIC. User-Agent and headers
  are client-controlled and can be spoofed.
- **TLS** — encryption handshake and records. Visible elements can include
  ClientHello/SNI (unless encrypted with ECH), certificate information (depending on
  version/configuration), and negotiated parameters. Record contents are opaque without
  keys. A certificate is not a statement of trustworthiness by itself.
- **DHCP** — address assignment and options, often with host identifiers. Can help
  associate a client with an address over a short window; leases change.
- **ARP** — local resolution of addresses to link-layer addresses. Unauthenticated;
  anomalies can indicate spoofing, but also misconfiguration.
- **ICMP** — control and error messaging. Echo request/reply is common; payload
  tunneling is possible but not typical. Error messages can reveal path/behavior.
- **SSH** — encrypted remote session. Handshake and metadata may be visible; content
  is encrypted. Bastion/proxy patterns can obscure endpoints.
- **SMB** — file sharing and related services (commonly TCP/445; legacy NetBIOS
  names/ports). File access and transfers can be legitimate administrative activity.

## Practical cautions

- **Ports are conventions.** A service can run on a nonstandard port; a nonstandard
  port is not automatically malicious.
- **NAT/proxies/balancers** change apparent addresses and ports; the observed endpoint
  may not be the real origin/destination.
- **Encryption** hides content; metadata (addresses, ports, timing, sizes, SNI where
  visible) remains. Metadata analysis has limits and can be misleading in isolation.
- **Capture point matters.** A sensor on one segment will not see all traffic;
  routed/bridged/tunneled traffic may be invisible or only partially visible.
- **Timestamps** depend on the capture clock and log source; note timezone and any
  known drift before ordering events.
- **Name resolution** is not identity. DNS answers can be shared, cached, or
  deliberately misleading; do not equate a hostname with an actor.
