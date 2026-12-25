---
repo_slug: binding-constraint
iso_week: 2026-W52
total: 6
verdict: RETIRE
forced_verdict: FREEZE
---

# binding-constraint — 2026-W52

**Thesis.** Most weekly planning waste is downstream of one un-named binding constraint. Naming the constraint each week is cheaper than fixing the wrong thing for a quarter.

**Weekly allocation.** `FREEZE` · 6/20. Score band: `RETIRE`.
See the [portfolio ranking](_rollup.md) for the two attention slots and three retirement candidates.

## Factor sub-scores

| Factor | Score |
|---|---|
| model-release-impact | 0 |
| oss-competition | 0 |
| paper-drift | 3 |
| recent-run-evidence | 3 |
| decision-freshness | 0 |

## Evidence trail

### model-release-impact
- No scored model release in the reviewed sources for this thesis.

### oss-competition
- No scored competing open-source release in the reviewed sources for this thesis.

### paper-drift
- Score carried from W51 pending review. Under the study’s nominal 1× search budget Qwen3-235B scored 31.7 in the team against 17.5 in the base agent at $0.37 versus $0.52 per query. Other model tiers differ. Record the model and budget that bind the comparison. [Luyten et al., December 17, Tables 2–4](https://arxiv.org/html/2612.28759v1#S3.T2)

### recent-run-evidence
- [2026-12-08 · Separate Arizona fab milestones from the historical labor-risk distribution](https://github.com/AthenaTheOwl/binding-constraint/commit/24acac54f69310880aca54dea3f3d76545723121)
- [2026-12-08 · Show the nearest weight change that switches the leading constraint](https://github.com/AthenaTheOwl/binding-constraint/commit/f17fa4c89b307f42afa31fa342662014b1ed190d)

### decision-freshness
- No DEC Markdown addition was found under decisions/ through the [cutoff revision](https://github.com/AthenaTheOwl/binding-constraint/tree/8193474bdb26af60237a166bb4980066dd5072c2).
