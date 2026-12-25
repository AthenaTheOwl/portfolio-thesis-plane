---
repo_slug: dream-replay-cli
iso_week: 2026-W52
total: 6
verdict: RETIRE
forced_verdict: FREEZE
---

# dream-replay-cli — 2026-W52

**Thesis.** An agent that learns by overwriting itself mid-flight has no audit trail and no veto. A deliberate offline replay pass that proposes changes for a human to accept is the veto most agent frameworks skip.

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
- Score carried from W51 pending review. IBM’s AppWorld experiments found the value of retained memory depended on the model. Re-test a proposed memory edit with the intended model before approval. [IBM authors, November 19](https://arxiv.org/abs/2611.26361)
- The paper is dated November 19, 36 days before this cutoff and outside the 30-day window. No newer result has been scored in its place.

### recent-run-evidence
- [2026-12-20 · Ship the sample and inspect the output of a chosen replay](https://github.com/AthenaTheOwl/dream-replay-cli/commit/5444eecc4a6b1f017b47fe652bc14d526e0a1555)
- [2026-12-08 · Use actual trace timestamps for UTC weekly candidate reviews](https://github.com/AthenaTheOwl/dream-replay-cli/commit/215d65f099c5d83a486419c34414bd279fea0e2a)

### decision-freshness
- The last addition to the public DEC series landed 2026-06-22, 186 days before the December 25 cutoff. [decisions/DEC-001-promotion-gate-rules.md](https://github.com/AthenaTheOwl/dream-replay-cli/blob/05fe24df82c3f9e01be21f1717294013d463d723/decisions/DEC-001-promotion-gate-rules.md)
