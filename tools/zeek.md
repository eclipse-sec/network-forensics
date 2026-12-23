# Zeek

Framework for generating structured network telemetry (connections, DNS, HTTP, TLS,
files, and more) from traffic or live sensors.

## Typical use

1. Confirm log hashes and check for gaps or partial files.
2. Establish the time range and record counts per log.
3. Query connection/protocol logs for the question; record the query and results.
4. Compare against a stated baseline before calling anything unusual.
5. Correlate interesting connections with packet-level or alert evidence.

## Version and settings to record

- Zeek version.
- Logging scripts/options if customized; log paths and fields used.
- Sensor/capture point and time basis.

## Limitations

- Zeek sees what the sensor sees; placement and sampling determine coverage.
- Encrypted traffic limits protocol/content visibility depending on logging.
- Log rows are observations, not intent or proof of compromise.
- Baselines may be absent; without one, describe rather than characterize as anomalous.

## In this repository

No captured results are stored here. Use
[`../investigations/NF-001/analysis/zeek.md`](../investigations/NF-001/analysis/zeek.md)
as the per-investigation note format (currently marked not performed).
