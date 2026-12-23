# tcpdump

Command-line packet capture and inspection. Useful for capturing traffic and for
independent, scriptable validation of packet-level claims.

## Typical use

1. Capture on the intended interface with recorded options; note the capture command.
2. Verify the file hash; work on a copy.
3. Record the real start/end and packet count; note truncation or missing packets.
4. Read with a filter that matches the question; record the expression and exclusions.
5. Extract enough header detail to verify claims; keep sensitive payloads out of
   shared notes.

## Version and settings to record

- tcpdump version.
- Capture options (interface, snapshot length, filters, file format) and read/filter
  expressions used.

## Limitations

- Filters exclude traffic; "not seen" is not "not occurred."
- Snapshot lengths can truncate payloads; note the value.
- Capture drops or sensor gaps can produce incomplete results.
- Command-line output can be ambiguous for reassembled or fragmented flows; cross-check
  when it matters.

## In this repository

No captured results are stored here. Use
[`../investigations/NF-001/analysis/tcpdump.md`](../investigations/NF-001/analysis/tcpdump.md)
as the per-investigation note format (currently marked not performed).
