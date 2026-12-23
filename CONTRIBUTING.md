# Contributing

Thanks for helping improve the repository. The standards below are not optional
formatting preferences: they exist so a third analyst can reproduce an investigation
and so no unverified claim becomes a record.

## Before you start

1. Read [`methodology/reporting-standards.md`](methodology/reporting-standards.md).
2. Read [`methodology/investigation-workflow.md`](methodology/investigation-workflow.md).
3. Copy the matching template from [`templates/`](templates/) rather than editing an
   existing investigation from scratch.
4. Use the next unassigned investigation ID. Never reuse or renumber one.

## What can be contributed

- Corrections to existing documentation with the reason and the source for the
  correction.
- New investigation write-ups based on artifacts the contributor actually holds.
- Improved analysis notes, tool configurations, or detection logic.
- Template and methodology improvements.

## What is not accepted

- Fabricated packet contents, addresses, domains, timestamps, malware families,
  techniques, or indicators of compromise.
- Raw PCAP files, credentials, private keys, or personal/org-confidential data.
- Claims presented as findings without an artifact reference.
- Changes to completed investigations that erase or alter prior records. Corrections
  should be additive and explained.

## Documentation rules

- Label claims as **observed fact**, **evidence-supported conclusion**,
  **interpretation**, **hypothesis**, or **unknown**.
- Every significant finding traces to an artifact, a log line, or a named analysis
  step.
- Use UTC, ISO 8601 timestamps (`YYYY-MM-DDTHH:MM:SSZ`), and say when a source uses
  another zone.
- Record tool and version for every analysis step.
- Document limitations and what the data cannot answer.
- Mark any analysis with fewer than 100 observations as "too few to trust" in the
  context where the sample size is relevant.
- Count and disclose every variant tested. If a result is reported after trying many
  variants, the multiple-testing adjustment must be stated.

## Secrets and sensitive data

Do not commit:

- PCAP/capture files by default (see `.gitignore`).
- Credentials, API keys, tokens, private keys, or session data.
- Personal data or confidential organizational traffic.

If an artifact must be shared, sanitize it first, record what was redacted and why,
and get explicit authorization before publication. Never paste a secret into an issue,
a commit message, or a commit body to "fix" a file.

## Commit style

Use a descriptive message:

```text
docs(NF-002): add completed investigation findings
docs(methodology): clarify evidence hashing steps
```

Reference the investigation ID where one applies. Do not use destructive operations
(`push --force`, history rewrites) without explicit approval.

## Pull request checklist

- [ ] No fabricated findings or evidence.
- [ ] No secrets, credentials, or personal data.
- [ ] Findings are labeled by epistemic status.
- [ ] Tool versions recorded.
- [ ] Limitations stated.
- [ ] Relative links resolve; index updated if an investigation was added.
- [ ] `.gitignore` respected (no raw captures committed).
- [ ] Commit message follows the convention above.

## Review

Maintainers review for accuracy and reproducibility, not for tone. A correction with a
source is welcome; a claim without one is not, regardless of how plausible it sounds.
