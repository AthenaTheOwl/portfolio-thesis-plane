---
repo_slug: trace-to-eval-harness
iso_week: 2026-W51
total: 9
verdict: FREEZE
forced_verdict: FREEZE
---

# trace-to-eval-harness — 2026-W51

**Thesis.** A bad-run trace is evidence with a short shelf life. Freezing it into a checked-in, deterministic eval case the moment it's found is cheaper than re-discovering the same regression later.

**Weekly allocation.** `FREEZE` · 9/20. Score band: `FREEZE`.
See the [portfolio ranking](_rollup.md) for the two attention slots and three retirement candidates.

## Factor sub-scores

| Factor | Score |
|---|---|
| model-release-impact | 1 |
| oss-competition | 1 |
| paper-drift | 3 |
| recent-run-evidence | 3 |
| decision-freshness | 1 |

## Evidence trail

### model-release-impact
- A new software-engineering model can produce fresh traces. The release supplies no failing trace for this registry. [Google, November 18](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)

### oss-competition
- The SDK ships a background-worker completion check on its own runtime. It adds an upstream test fixture for one SDK and leaves cross-runtime trace replay open. [Claude Agent SDK Python 0.2.194, December 15](https://github.com/anthropics/claude-agent-sdk-python/releases/tag/v0.2.194)

### paper-drift
- C-Bench makes the event that changes the verdict part of the test case. Keep that event and the eventual state with the saved trace. On Gemini 3.1 Pro, giving the judge the gold state raises pair exact from 18.6% to 61.2%. [Zhu et al., December 16, Tables 5 and 7](https://arxiv.org/html/2612.25888v1#S2.T5)

### recent-run-evidence
- [2026-12-09 · Keep an older revision pin valid after its file is corrected (#25)](https://github.com/AthenaTheOwl/trace-to-eval-harness/commit/b8b72a44251b6cdcfa777799e06c9547fef1d908)
- [2026-12-08 · Verify the revision behind each citation in five Field Brief evidence packets](https://github.com/AthenaTheOwl/trace-to-eval-harness/commit/6fe5ebc2bad072073ff5f763e25d031decd51a55)

### decision-freshness
- The last addition to the public DEC series landed 2026-10-12, 67 days before the Friday cutoff. [decisions/DEC-TTE-014-false-success-audit-classifies-tool-errors.md](https://github.com/AthenaTheOwl/trace-to-eval-harness/blob/3c56558f4f9660c4b198026dfdf53901ccf4e988/decisions/DEC-TTE-014-false-success-audit-classifies-tool-errors.md)
