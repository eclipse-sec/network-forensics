# Zeek analysis — NF-001

> **Not performed.** No Zeek logs or capture were supplied for this example folder.

## Status

Not performed — no input artifact.

## What a real note records

- **Input:** log files (e.g. `conn.log`, `dns.log`, `http.log`, `ssl.log`, `files.log`),
  their SHA-256 hashes, and the capture time range.
- **Tool:** Zeek version and the scripts/options used, if customized.
- **Queries:** exact commands or filters (e.g. `cat conn.log | zcutter -c ...`, or the
  equivalent analysis used), plus what they exclude.
- **Observations:** numbered, with connection ID, timestamp (UTC), host/port, protocol,
  and the metric (duration, bytes, state, etc.).
- **Correlation:** which observations connect to packet-level or alert evidence.

## Working method

1. Confirm log hashes and check for gaps or partial files.
2. Establish the time range and record counts per log.
3. Query connection and protocol logs for the question at hand; record the query and
   result counts.
4. Look for rare or baseline-deviating pairs only with a stated baseline; otherwise
   label as descriptive.
5. Cross-reference interesting connections to packet-level evidence where available.
6. Note that Zeek sees what the sensor sees; sensor placement limits coverage.

## If this file is used later

Replace this notice with the input details, tool version, exact queries, and numbered
observations. Do not convert a log row into an intent statement without support.
