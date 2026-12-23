# NetworkMiner

Passive extraction tool for hosts, sessions, files, and artifacts from captures and
other sources.

## Typical use

1. Hash the source; work on a copy.
2. Run extraction with recorded settings (file types, hosts, ports, time range).
3. Record host/session counts and the queries used.
4. For extracted files, record metadata and hashes where possible; treat content as
   sensitive.
5. Compare extracted hosts/files with flow and packet evidence; note agreements and
   gaps.

## Version and settings to record

- NetworkMiner version.
- Extraction settings and source types (live/capture/other).
- Time range and interfaces used.

## Limitations

- Extraction depends on file framing and protocol support; incomplete or misparsed
  results are possible.
- Extracted files may be partial, renamed, or otherwise not representative.
- Extraction is not a complete inventory of everything on the network.
- Extracted credentials or personal data must not be published; document handling only.

## In this repository

No captured results are stored here. Use
[`../investigations/NF-001/analysis/networkminer.md`](../investigations/NF-001/analysis/networkminer.md)
as the per-investigation note format (currently marked not performed).
