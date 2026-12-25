---
repo_slug: supplier-risk-rag-agent
iso_week: 2026-W52
total: 5
verdict: RETIRE
forced_verdict: FREEZE
---

# supplier-risk-rag-agent — 2026-W52

**Thesis.** A RAG agent over supplier-risk filings is only worth trusting if every answer points at a verbatim retrieved span; citation faithfulness checked after generation, not asserted, is what makes the refusal behavior credible.

**Weekly allocation.** `FREEZE` · 5/20. Score band: `RETIRE`.
See the [portfolio ranking](_rollup.md) for the two attention slots and three retirement candidates.

## Factor sub-scores

| Factor | Score |
|---|---|
| model-release-impact | 0 |
| oss-competition | 0 |
| paper-drift | 0 |
| recent-run-evidence | 4 |
| decision-freshness | 1 |

## Evidence trail

### model-release-impact
- No scored model release in the reviewed sources for this thesis.

### oss-competition
- No scored competing open-source release in the reviewed sources for this thesis.

### paper-drift
- No paper is scored for this thesis. New W52 papers are listed unscored in docs/2026-W52-evidence.md.

### recent-run-evidence
- [2026-12-25 · Ask whether any customer reached 10% of Micron's revenue (#17)](https://github.com/AthenaTheOwl/supplier-risk-rag-agent/commit/2eae49635c046e7b4c321c5d13b0c8570df7345c)
- [2026-12-20 · Compare concentration disclosures in two NVIDIA filings without an API key](https://github.com/AthenaTheOwl/supplier-risk-rag-agent/commit/d0ba6cf10bf3fe6f2e774dcf26ac35f7baf83daf)

### decision-freshness
- The last addition to the public DEC series landed 2026-10-20, 66 days before the December 25 cutoff. [decisions/DEC-CIT-005-amendment-fenced-json-and-cli-dotenv.md](https://github.com/AthenaTheOwl/supplier-risk-rag-agent/blob/0d085639e8817efc69449a0bee549ce2af6ba80a/decisions/DEC-CIT-005-amendment-fenced-json-and-cli-dotenv.md)
