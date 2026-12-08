---
repo_slug: supplier-risk-rag-agent
iso_week: 2026-W50
total: 5
verdict: RETIRE
forced_verdict: FREEZE
---

# supplier-risk-rag-agent — 2026-W50

**Thesis.** A RAG agent over supplier-risk filings is only worth trusting if every answer points at a verbatim retrieved span; citation faithfulness checked after generation, not asserted, is what makes the refusal behavior credible.

**Weekly allocation.** `FREEZE` · 5/20. Score band: `RETIRE`.
See the [portfolio ranking](_rollup.md) for the two attention slots and three retirement candidates.

## Factor sub-scores

| Factor | Score |
|---|---|
| model-release-impact | 0 |
| oss-competition | 0 |
| paper-drift | 0 |
| recent-run-evidence | 3 |
| decision-freshness | 2 |

## Evidence trail

### model-release-impact
- No scored model release in the reviewed sources for this thesis.

### oss-competition
- No scored competing open-source release in the reviewed sources for this thesis.

### paper-drift
- No scored research result in the reviewed sources for this thesis.

### recent-run-evidence
- [2026-12-02 · ops: scheduled replay of run-643dff8f3b9c](https://github.com/AthenaTheOwl/supplier-risk-rag-agent/commit/ba313cea3893d2f7ce75364c45bf97afc38577e9) [2026-11-15 · ops: scheduled replay of run-643dff8f3b9c](https://github.com/AthenaTheOwl/supplier-risk-rag-agent/commit/78c82a4482cd0dda07aa8993cfc0e19c0ed602b0)

### decision-freshness
- Latest addition to the public DEC series landed 2026-10-20, 49 days before review. [decisions/DEC-CIT-005-amendment-fenced-json-and-cli-dotenv.md](https://github.com/AthenaTheOwl/supplier-risk-rag-agent/blob/0d085639e8817efc69449a0bee549ce2af6ba80a/decisions/DEC-CIT-005-amendment-fenced-json-and-cli-dotenv.md)
