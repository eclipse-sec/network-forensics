# Suricata

Intrusion detection/prevention engine that inspects traffic and produces alerts, plus
structured logs (e.g. eve) for flows and protocol metadata.

## Typical use

1. Record the ruleset name/version/date and sensor coverage.
2. Confirm the alert/log source and time range.
3. Count alerts by signature and direction; record the query used.
4. For each alert, check whether the underlying session appears in other logs.
5. State what would confirm or refute each alert; do not treat a match as success.

## Version and settings to record

- Suricata version.
- Ruleset source, version, and any custom rules.
- Sensor/interface, capture options, and relevant decoder/performance settings.

## Limitations

- Alerts are matches against rules; false positives and rule gaps are expected.
- Alert output does not prove successful exploitation or data access.
- Encrypted traffic may be limited to metadata, depending on configuration.
- Sensor placement determines what can be seen; absence of alerts is not absence of
  activity.

## In this repository

No captured results are stored here. Use
[`../investigations/NF-001/analysis/suricata.md`](../investigations/NF-001/analysis/suricata.md)
as the per-investigation note format (currently marked not performed).
