# tcpdump analysis — NF-001

> **Not performed.** No capture was supplied for this example folder.

## Status

Not performed — no input artifact.

## What a real note records

- **Input:** filename, SHA-256, size, capture command/options if known, interface, and
  time range.
- **Tool:** tcpdump version, and the read/filter method used (e.g. `tcpdump -r` with a
  snapshot/print filter, or an equivalent parser).
- **Filters:** exact expressions, plus what they exclude.
- **Observations:** numbered, with timestamp (UTC), source/destination, ports, flags,
  and packet length where relevant.
- **Independent check:** what this view confirms or contradicts from other tools.

## Working method

1. Hash the capture before reading it.
2. Record the capture's real start/end and packet count; note truncation or missing
   packets if reported.
3. Use read-only mode; do not modify the original.
4. Apply a filter that matches the question, record it, and note excluded traffic.
5. Extract enough detail to verify claims (headers, flags, sequence/ack where useful),
   but keep payloads out of shared notes when sensitive.
6. Distinguish "not seen" from "not captured" — a filter or sensor gap can hide traffic.

## If this file is used later

Replace this notice with the capture details, command/filter, and numbered observations.
Use this file to validate or challenge packet-level claims made elsewhere, not to
replace their source.
