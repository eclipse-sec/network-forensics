# Case playbooks — NF-001 (NetSupport RAT)

Assignment and consolidation materials for the NetSupport RAT PCAP exercise. These
are work instructions, not findings. They contain no indicators, no packet data, and
no conclusions.

| Document | Owner / role | Scope |
|---|---|---|
| `Group_NetSupport_RAT_Correlation_and_Defence_Playbook.pdf` | Group — Jamal, Daniel, Selim, Shadowciper | Consolidate four workstreams into one assessment, then turn results into detection and defence controls |
| `Shadowciper_NetSupport_RAT_Mini_Playbook.pdf` | Shadowciper — Analyst | Independent validation and QA of the five answers |
| `Daniel_NetSupport_RAT_Mini_Playbook.pdf` | Daniel — Researcher | Endpoint attribution: MAC, hostname, account |
| `Jamal_NetSupport_RAT_Mini_Playbook.pdf` | Jamal — Researcher | Traffic discovery and candidate timeline |
| `Selim_NetSupport_RAT_Mini_Playbook.pdf` | Selim — Analyst | Validate the RAT hypothesis against Suricata alerts; draft detection logic and false-positive tests |

All five are marked "Controlled training material • PCAP case: NetSupport RAT".

## Hashes

| File | SHA-256 |
|---|---|
| `Group_NetSupport_RAT_Correlation_and_Defence_Playbook.pdf` | `79120e48d5c47464c41a8f359c39d450cdd02865450b023196cfc71ad63e0630` |
| `Shadowciper_NetSupport_RAT_Mini_Playbook.pdf` | `4e31809695424f55b8e2e069a9ae3efed0eabd974bf4dcbda40e3ec8eef4f93f` |
| `Daniel_NetSupport_RAT_Mini_Playbook.pdf` | `75c293d3ab51d2f007a94bb532fb2a2b9c13b9d644f83904711dde48df9c6f96` |
| `Jamal_NetSupport_RAT_Mini_Playbook.pdf` | `866d310e407cab35467201486a6c0eebf23a16039fae33ae4ef70b076db1a2b5` |
| `Selim_NetSupport_RAT_Mini_Playbook.pdf` | `59a896febf845dddb55e4a4003bcda7ebef5162dfcc9ba7feabd4b5c04f6e2ba` |

## Notes

- The group playbook lists four owners (Jamal, Daniel, Selim, Shadowciper), and all
  four individual workstream documents are present.
- These documents describe method. They do not assert that the supplied capture
  contains NetSupport traffic — that is a finding to be demonstrated from the PCAP.
- The evidence archive is encrypted. The password is intentionally not stored in this
  repository or in any document here.
