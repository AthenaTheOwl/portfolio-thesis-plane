---
repo_slug: trace-to-eval-harness
iso_week: 2026-W50
total: 12
verdict: FREEZE
forced_verdict: ATTEND
---

# trace-to-eval-harness — 2026-W50

**Thesis.** A bad-run trace is evidence with a short shelf life. Freezing it into a checked-in, deterministic eval case the moment it's found is cheaper than re-discovering the same regression later.

**Weekly allocation.** `ATTEND` · 12/20. Score band: `FREEZE`.
See the [portfolio ranking](_rollup.md) for the two attention slots and three retirement candidates.

## Factor sub-scores

| Factor | Score |
|---|---|
| model-release-impact | 1 |
| oss-competition | 2 |
| paper-drift | 3 |
| recent-run-evidence | 4 |
| decision-freshness | 2 |

## Evidence trail

### model-release-impact
- A new software-engineering model can produce fresh traces. The release supplies no failing trace for this registry. [Google, November 18](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)

### oss-competition
- The ADK 2.14.0 notes add multi-run evaluation that combines pass rates across runs and record token metrics for failed calls. Its failure accounting overlaps one step between a raw trace and a checked-in case. [Google ADK 2.14.0, November 7](https://github.com/google/adk-python/releases/tag/v2.14.0)

### paper-drift
- Harness-dependent results support storing runner configuration beside a frozen replay case. The experiment did not test this converter. [HarnessTax, December 3](https://arxiv.org/abs/2612.05657)

### recent-run-evidence
- [2026-12-08 · Use a reproducible public Field Brief ledger in the bridge example](https://github.com/AthenaTheOwl/trace-to-eval-harness/commit/392260fa957a56726a39202fc891b743609d9d03) [2026-12-08 · Package validation schemas and make the installed trace quickstart runnable](https://github.com/AthenaTheOwl/trace-to-eval-harness/commit/d49ffb47c14490bea4c2f67867c22a1b1a642d98)

### decision-freshness
- Latest addition to the public DEC series landed 2026-10-12, 57 days before review. [decisions/DEC-TTE-014-false-success-audit-classifies-tool-errors.md](https://github.com/AthenaTheOwl/trace-to-eval-harness/blob/3c56558f4f9660c4b198026dfdf53901ccf4e988/decisions/DEC-TTE-014-false-success-audit-classifies-tool-errors.md)
