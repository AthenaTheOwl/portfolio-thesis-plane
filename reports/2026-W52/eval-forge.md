---
repo_slug: eval-forge
iso_week: 2026-W52
total: 11
verdict: FREEZE
forced_verdict: ATTEND
---

# eval-forge — 2026-W52

**Thesis.** Retrieval and agent quality regressions should block the PR that caused them, not surface a week later on a dashboard nobody reopens. Five typed checks with one threshold each, one exit code.

**Weekly allocation.** `ATTEND` · 11/20. Score band: `FREEZE`.
See the [portfolio ranking](_rollup.md) for the two attention slots and three retirement candidates.

## Factor sub-scores

| Factor | Score |
|---|---|
| model-release-impact | 2 |
| oss-competition | 2 |
| paper-drift | 3 |
| recent-run-evidence | 3 |
| decision-freshness | 1 |

## Evidence trail

### model-release-impact
- Two new API models offer candidates for the regression suite. A vendor announcement cannot supply the baseline for these cases. [Claude Platform release notes, December 21](https://platform.claude.com/docs/en/release-notes/overview)

### oss-competition
- Strands can budget a candidate relative to a control. Its evaluation harness overlaps baseline scoring while the five PR gates have a different scope. [Strands CLI 0.6.1, November 30](https://github.com/strands-agents/harness-sdk/releases/tag/harness-cli/v0.6.1)

### paper-drift
- Score carried from W51 pending review. The top single-item accuracy and the top pair-exact score belong to different judges in C-Bench. A paired acceptance case can require both state-dependent verdicts to be correct. [Zhu et al., December 16, Tables 5 and 7](https://arxiv.org/html/2612.25888v1#S2.T5)

### recent-run-evidence
- [2026-12-20 · Require both sides of a changed refund decision to pass](https://github.com/AthenaTheOwl/eval-forge/commit/eaa48c317318190abfed4e41aaff809d13512285)
- [2026-12-08 · Gate five published Field Brief source-reference lists](https://github.com/AthenaTheOwl/eval-forge/commit/e37b2aaa441448a43d7035018ca00ffbb91552ea)

### decision-freshness
- The last addition to the public DEC series landed 2026-10-19, 67 days before the December 25 cutoff. [decisions/DEC-EF-004-baseline-coverage.md](https://github.com/AthenaTheOwl/eval-forge/blob/8b72ca545271dff60ad797d5f2b81b28fb424872/decisions/DEC-EF-004-baseline-coverage.md)
