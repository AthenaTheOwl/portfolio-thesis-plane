---
repo_slug: brief-calibration
iso_week: 2026-W51
total: 4
verdict: RETIRE
forced_verdict: FREEZE
---

# brief-calibration — 2026-W51

**Thesis.** Predictions made in a weekly brief are unfalsifiable by default. Forcing an explicit, horizon-tagged predictions.yaml block and Brier-scoring it is what turns adjectives into a track record.

**Weekly allocation.** `FREEZE` · 4/20. Score band: `RETIRE`.
See the [portfolio ranking](_rollup.md) for the two attention slots and three retirement candidates.

## Factor sub-scores

| Factor | Score |
|---|---|
| model-release-impact | 0 |
| oss-competition | 0 |
| paper-drift | 1 |
| recent-run-evidence | 3 |
| decision-freshness | 0 |

## Evidence trail

### model-release-impact
- No scored model release in the reviewed sources for this thesis.

### oss-competition
- No scored competing open-source release in the reviewed sources for this thesis.

### paper-drift
- The pilot reports a wide uncertainty interval on a small experiment. It illustrates uncertainty and supplies no resolved forecast for Brier scoring. [METR, November 30](https://metr.org/notes/2026-11-30-measuring-ai-uplift-on-a-fixed-research-task/)

### recent-run-evidence
- [2026-12-08 · Show which published Field Briefs contain a resolvable probabilistic forecast](https://github.com/AthenaTheOwl/brief-calibration/commit/14c859f8a588f3e4d4c9709e66a859c1b6c2b9e4)
- [2026-12-08 · Include the calibration demo and support the installed quickstart](https://github.com/AthenaTheOwl/brief-calibration/commit/30df00ccc5eb983f4cfd634b4de92cc6193c8e07)

### decision-freshness
- The last addition to the public DEC series landed 2026-06-21, 180 days before the Friday cutoff. [decisions/DEC-CAL-001-rubric-v0.md](https://github.com/AthenaTheOwl/brief-calibration/blob/6c118425df97c1fb939cf23922912908adc60afc/decisions/DEC-CAL-001-rubric-v0.md)
