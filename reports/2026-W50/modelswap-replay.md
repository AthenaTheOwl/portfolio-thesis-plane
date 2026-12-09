---
repo_slug: modelswap-replay
iso_week: 2026-W50
total: 12
verdict: FREEZE
forced_verdict: ATTEND
---

# modelswap-replay — 2026-W50

**Thesis.** Swapping the model behind a router should require replaying recorded production requests against the candidate and writing a dated revert rule before the swap goes live, not after someone notices it's worse.

**Weekly allocation.** `ATTEND` · 12/20. Score band: `FREEZE`.
See the [portfolio ranking](_rollup.md) for the two attention slots and three retirement candidates.

## Factor sub-scores

| Factor | Score |
|---|---|
| model-release-impact | 3 |
| oss-competition | 2 |
| paper-drift | 3 |
| recent-run-evidence | 2 |
| decision-freshness | 2 |

## Evidence trail

### model-release-impact
- Neon gives a router another model whose thinking levels trade intelligence against token spend. Price the same recorded requests before changing the route. [Google, November 18](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)

### oss-competition
- Strands exposes relative budgets for a candidate run. Scope overlaps the comparison step; the saved swap and revert decision remains separate. [Strands CLI 0.6.1, November 30](https://github.com/strands-agents/harness-sdk/releases/tag/harness-cli/v0.6.1)

### paper-drift
- For a fixed model the harness has little effect on success rate and a much larger effect on cost; only 2 of 42 same-model comparisons show a detectable gap. Hold harness and resource budget fixed before attributing a win to a model swap. [HarnessTax, December 3](https://arxiv.org/abs/2612.05657)

### recent-run-evidence
- [2026-12-08 · Count distinct requests and expose paid candidates against a free baseline](https://github.com/AthenaTheOwl/modelswap-replay/commit/bd9a5e6e8dd7eaf1f0041032e3ac8b0eca2261b9)

### decision-freshness
- Latest addition to the public DEC series landed 2026-10-20, 49 days before review. [decisions/DEC-MSR-001-minimum-sample-guard.md](https://github.com/AthenaTheOwl/modelswap-replay/blob/1b9f9e9d08d698964fad4d0597db086e43947bde/decisions/DEC-MSR-001-minimum-sample-guard.md)
