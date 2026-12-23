# Wireshark

Graphical packet analyzer. Useful for protocol behavior, stream reconstruction, and
targeted inspection of specific conversations.

## Typical use

1. Confirm the capture hash; open a copy.
2. Check protocol hierarchy and statistics for the real time range and packet count.
3. Apply a display filter for the question; record the expression and result count.
4. Follow relevant streams; note that TLS payloads are opaque without keys.
5. Export or reference exact packets for claims in the report.

## Version and settings to record

- Wireshark version and build.
- Relevant preferences/codecs if customized (e.g. decryption keys, assembly rules).
- Display filters and export filters used.

## Limitations

- Display filters exclude packets; excluded traffic can hide the answer.
- TLS/QUIC content is not visible without keys or other decryption material.
- Reassembly and malformed packets can produce misleading views; check the expert
  information and packet completeness.
- Large captures are slow; scope the analysis rather than assuming completeness.

## In this repository

No captured results are stored here. Use
[`../investigations/NF-001/analysis/wireshark.md`](../investigations/NF-001/analysis/wireshark.md)
as the per-investigation note format (currently marked not performed).
