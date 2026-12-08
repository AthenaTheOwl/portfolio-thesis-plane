---
repo_slug: eval-forge
iso_week: 2026-W50
total: 11
verdict: FREEZE
forced_verdict: FREEZE
---

# eval-forge — 2026-W50

**Thesis.** Retrieval and agent quality regressions should block the PR that caused them, not surface a week later on a dashboard nobody reopens. Five typed checks with one threshold each, one exit code.

**Weekly allocation.** `FREEZE` · 11/20. Score band: `FREEZE`.
See the [portfolio ranking](_rollup.md) for the two attention slots and three retirement candidates.

## Factor sub-scores

| Factor | Score |
|---|---|
| model-release-impact | 2 |
| oss-competition | 2 |
| paper-drift | 3 |
| recent-run-evidence | 2 |
| decision-freshness | 2 |

## Evidence trail

### model-release-impact
- A new API model offers a candidate for the regression suite. A vendor index cannot supply the baseline for these cases. [Google, November 18](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)

### oss-competition
- Strands can budget a candidate relative to a control. Its evaluation harness overlaps baseline scoring while the five PR gates have a different scope. [Strands CLI 0.6.1, November 30](https://github.com/strands-agents/harness-sdk/releases/tag/harness-cli/v0.6.1)

### paper-drift
- The authors vary agent harnesses on the same tasks and measure different outcomes. Pin the runner as part of the PR baseline. [HarnessTax, December 3](https://arxiv.org/abs/2612.05657)

### recent-run-evidence
- [2026-12-08 · Ship both evaluation templates and schema with the installed CLI](https://github.com/AthenaTheOwl/eval-forge/commit/e0f7c8bcd85292aca25b92c55f7985db4c316d74)

### decision-freshness
- Latest addition to the public DEC series landed 2026-10-19, 50 days before review. [decisions/DEC-EF-004-baseline-coverage.md](https://github.com/AthenaTheOwl/eval-forge/blob/8b72ca545271dff60ad797d5f2b81b28fb424872/decisions/DEC-EF-004-baseline-coverage.md)
