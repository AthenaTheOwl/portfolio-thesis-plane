---
repo_slug: supplier-risk-rag-agent
iso_week: 2026-W51
total: 6
verdict: RETIRE
forced_verdict: FREEZE
---

# supplier-risk-rag-agent — 2026-W51

**Thesis.** A RAG agent over supplier-risk filings is only worth trusting if every answer points at a verbatim retrieved span; citation faithfulness checked after generation, not asserted, is what makes the refusal behavior credible.

**Weekly allocation.** `FREEZE` · 6/20. Score band: `RETIRE`.
See the [portfolio ranking](_rollup.md) for the two attention slots and three retirement candidates.

## Factor sub-scores

| Factor | Score |
|---|---|
| model-release-impact | 0 |
| oss-competition | 0 |
| paper-drift | 0 |
| recent-run-evidence | 4 |
| decision-freshness | 2 |

## Evidence trail

### model-release-impact
- No scored model release in the reviewed sources for this thesis.

### oss-competition
- No scored competing open-source release in the reviewed sources for this thesis.

### paper-drift
- No scored research result in the reviewed sources for this thesis.

### recent-run-evidence
- [2026-12-16 · ops: scheduled replay of run-643dff8f3b9c](https://github.com/AthenaTheOwl/supplier-risk-rag-agent/commit/a02de216547329c58e99d6c850b73e2a59704523)
- [2026-12-08 · Answer the NVIDIA concentration question with the dated 10-Q citation](https://github.com/AthenaTheOwl/supplier-risk-rag-agent/commit/f45d10fdec407da9846b51bd4d59d25d1bb5547c)

### decision-freshness
- The last addition to the public DEC series landed 2026-10-20, 59 days before the Friday cutoff. [decisions/DEC-CIT-005-amendment-fenced-json-and-cli-dotenv.md](https://github.com/AthenaTheOwl/supplier-risk-rag-agent/blob/0d085639e8817efc69449a0bee549ce2af6ba80a/decisions/DEC-CIT-005-amendment-fenced-json-and-cli-dotenv.md)
