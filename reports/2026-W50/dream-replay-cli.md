---
repo_slug: dream-replay-cli
iso_week: 2026-W50
total: 4
verdict: RETIRE
forced_verdict: FREEZE
---

# dream-replay-cli — 2026-W50

**Thesis.** An agent that learns by overwriting itself mid-flight has no audit trail and no veto. A deliberate offline replay pass that proposes changes for a human to accept is the veto most agent frameworks skip.

**Weekly allocation.** `FREEZE` · 4/20. Score band: `RETIRE`.
See the [portfolio ranking](_rollup.md) for the two attention slots and three retirement candidates.

## Factor sub-scores

| Factor | Score |
|---|---|
| model-release-impact | 0 |
| oss-competition | 0 |
| paper-drift | 3 |
| recent-run-evidence | 1 |
| decision-freshness | 0 |

## Evidence trail

### model-release-impact
- No scored model release in the reviewed sources for this thesis.

### oss-competition
- No scored competing open-source release in the reviewed sources for this thesis.

### paper-drift
- IBM’s AppWorld experiments found the value of retained memory depended on the model. Re-test a proposed memory edit with the intended model before approval. [IBM authors, November 19](https://arxiv.org/abs/2611.26361)

### recent-run-evidence
- [2026-12-08 · ci: update workflow actions for the Node 24 runner](https://github.com/AthenaTheOwl/dream-replay-cli/commit/d1216c71c2dfd2f3cdad459b128b62e3a32f16d3)

### decision-freshness
- Latest addition to the public DEC series landed 2026-06-22, 169 days before review. [decisions/DEC-001-promotion-gate-rules.md](https://github.com/AthenaTheOwl/dream-replay-cli/blob/05fe24df82c3f9e01be21f1717294013d463d723/decisions/DEC-001-promotion-gate-rules.md)
