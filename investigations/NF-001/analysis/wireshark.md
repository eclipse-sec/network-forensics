# Wireshark analysis — NF-001

> **Not performed.** No capture was supplied for this example folder, so no Wireshark
> analysis exists. This file shows what a real note contains.

## Status

Not performed — no input artifact.

## What a real note records

- **Input:** filename, SHA-256, size, and the capture point/time range.
- **Tool:** Wireshark version (and build/OS if relevant).
- **Display filter / export filter:** the exact expression, and what it excludes.
- **Views used:** packet list, follow TCP/UDP stream, flow graph, protocol hierarchy,
  expert information — as relevant.
- **Observations:** numbered (O-01, ...), each with a frame number or conversation
  identifier, timestamp (UTC), and a one-sentence statement.
- **Limits:** what the capture cannot show (e.g. TLS payload without keys, fragmented
  reassembly limits, missing packets).

## Working method

1. Confirm the file hash before opening.
2. Check protocol hierarchy and capinfos-style statistics for the real time range and
   packet count.
3. Apply narrow filters for the question at hand; record the filter and the count.
4. Follow streams only where content matters; note that TLS bodies are opaque without
   keys.
5. Export or reference exact packets for any claim that will appear in the report.
6. Record observations separately from conclusions.

## If this file is used later

Replace this notice with the input details, tool version, filters, and numbered
observations. Keep observations distinct from interpretations, and cite frames or
conversation IDs for every claim.
