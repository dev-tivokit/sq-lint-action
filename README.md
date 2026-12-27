# Security Questionnaire Answer Lint — GitHub Action

Fail the pull request when a vendor security questionnaire answer is a stub, a vague marketing claim, or has no evidence artifact attached.

This action wraps [`sq-lint`](https://github.com/dev-tivokit/sq-lint): a zero-dependency Node 20+ CLI that reads your answer library (`answers.csv` with `question,answer` columns, or a JSON array) and exits non-zero when any error-level rule fires. There is nothing to install, and nothing floats: the action downloads `sq-lint` at a pinned commit (default `9d447310e46c6f548b7c48e074a9a41b21ae788a`), with the GitHub contents API as a fallback.

## Usage

```yaml
name: lint-answers

on:
  pull_request:
    paths:
      - "answers.csv"

jobs:
  sq-lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dev-tivokit/sq-lint-action@v1
        with:
          path: answers.csv
          min-words: "18"
```

Pin to a commit SHA if your policy requires it. The action uses `node` from the runner image (Node 20 is preinstalled on `ubuntu-latest`).

### Inputs

| Input | Default | What it does |
|---|---|---|
| `path` | `answers.csv` | Answers file: CSV with `question,answer` columns (optional `id`), or JSON `[{ "id", "question", "answer" }]` |
| `min-words` | `18` | Answers shorter than this are reported as `R001 TOO_SHORT` |
| `warn-only` | `false` | Report findings, print the summary, but always exit 0 |
| `sq-lint-ref` | `9d44731…` | Commit SHA of `dev-tivokit/sq-lint` to download and run |

### Outputs

| Output | Meaning |
|---|---|
| `errors` | Count of error-level findings |
| `warnings` | Count of warning-level findings |

The full per-row report is printed to the job log and a one-line summary is written to `$GITHUB_STEP_SUMMARY`.

## What it catches

Error-level (fails the job):

| Rule | Name | Trigger |
|---|---|---|
| R001 | TOO_SHORT | Answer is a stub under `min-words` |
| R002 | VAGUE_CLAIM | "industry standard", "best practices", "robust security", "bank-level security"… |
| R003 | NO_EVIDENCE | No artifact a reviewer could attach (export, policy section, screenshot, log, report, ticket…) |
| R004 | BOOLEAN_ONLY | "Yes" with no mechanism, scope, or evidence |

Warning-level (printed, does not fail):

| Rule | Name | Trigger |
|---|---|---|
| R005 | NA_UNJUSTIFIED | N/A with no reason or owner |
| R006 | ABSOLUTE_CLAIM | "never", "always", "100%", "zero risk" |
| R007 | CERT_CLAIM_NO_DATE | SOC 2 / ISO 27001 / HIPAA / PCI / GDPR with no date or audit window |
| R008 | ENCRYPTION_UNSPECIFIED | Mentions encryption without cipher, layer, or key custodian |
| R009 | GAP_UNDATED | "not yet" / "planned" with no owner or date |
| R010 | DUPLICATE_ANSWER | Identical answers across different questions |
| R011 | NO_NUMBER | Long answer with no frequency, retention, or recovery figure |

## Example: what a real run looks like

The public reference library [`security-questionnaire-answers`](https://github.com/dev-tivokit/security-questionnaire-answers) (37 answers: 25 SIG Lite-style + 12 SOC 2-mapped) lints with:

```
sq-lint: 37 answers, 0 error(s), 19 warning(s).
```

The 19 warnings are deliberately left visible: they mark the rows where a real company still has to insert its own cadence, cipher, or date. A green error count means the answer structure is reviewable; the warnings are your TODO list.

## Why a linter for questionnaire answers

A security reviewer rejects on the same handful of signals every time: reassurance instead of a mechanism, a certification claim with no report date, a "Yes" with nothing attached. Those signals are regex-detectable, so they can run in CI before the buyer ever sees the questionnaire. Catch them in a PR, not in a follow-up email three days before the deal closes.

## Related

- [`sq-lint`](https://github.com/dev-tivokit/sq-lint) — the CLI this action wraps
- [`sq-match`](https://github.com/dev-tivokit/sq-match) — map an incoming questionnaire to your answer library
- [`security-questionnaire-answers`](https://github.com/dev-tivokit/security-questionnaire-answers) — 37 free answers, 0 errors
- [`vendor-security-audit`](https://github.com/dev-tivokit/vendor-security-audit) — audit a vendor's public security page in 60 seconds

## TivoKit resources

- 80-answer library mapped to SIG Lite, CAIQ v4, SOC 2, and ISO 27001:2022, $9 one-time with a 14-day refund: https://www.tivokit.com/packs/vendor-security-answer-library
- Questionnaire responder tool (10 free answers per day, no signup): https://www.tivokit.com/tools/security-questionnaire-responder
- Free 45-question template with sample answers: https://www.tivokit.com/sites/security-questionnaire-template
- How to answer a vendor security questionnaire, step by step: https://www.tivokit.com/guides/how-to-answer-a-vendor-security-questionnaire

## License

MIT. `sq-lint.mjs` is downloaded at run time from `dev-tivokit/sq-lint` (MIT) at the pinned commit. See `LICENSE`.
