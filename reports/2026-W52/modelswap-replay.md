---
repo_slug: modelswap-replay
iso_week: 2026-W52
total: 12
verdict: FREEZE
forced_verdict: ATTEND
---

# modelswap-replay — 2026-W52

**Thesis.** Swapping the model behind a router should require replaying recorded production requests against the candidate and writing a dated revert rule before the swap goes live, not after someone notices it's worse.

**Weekly allocation.** `ATTEND` · 12/20. Score band: `FREEZE`.
See the [portfolio ranking](_rollup.md) for the two attention slots and three retirement candidates.

## Factor sub-scores

| Factor | Score |
|---|---|
| model-release-impact | 3 |
| oss-competition | 2 |
| paper-drift | 3 |
| recent-run-evidence | 3 |
| decision-freshness | 1 |

## Evidence trail

### model-release-impact
- Sonnet 5.6 runs at medium effort by default where Sonnet 5.5 ran at high. A swap that leaves effort unset changes two things at once, so record the level with each replay. [Sonnet 5.6 migration guide](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide)

### oss-competition
- Strands exposes relative budgets for a candidate run. Scope overlaps the comparison step; the saved swap and revert decision remains separate. [Strands CLI 0.6.1, November 30](https://github.com/strands-agents/harness-sdk/releases/tag/harness-cli/v0.6.1)
- Microsoft can meter a comparison loop by tokens, estimated cost and time. Cost is checked between outer passes and child spend needs explicit accounting. It overlaps budget measurement. [Agent Framework Python 1.29.0, December 18](https://github.com/microsoft/agent-framework/releases/tag/python-1.29.0) [Implementation and scope](https://github.com/microsoft/agent-framework/pull/10823)

### paper-drift
- Score carried from W51 pending review. The hand-designed Sonnet 5 team on BrowseComp-Plus scores 77.3; its starting single agent scores 69.3 and the tuned single agent scores 79.0. Preserve both controls when a model swap also changes delegation. [Luyten et al., December 17, Tables 2–4](https://arxiv.org/html/2612.28759v1#S3.T2)

### recent-run-evidence
- [2026-12-20 · Switch the single-agent comparison without changing the team](https://github.com/AthenaTheOwl/modelswap-replay/commit/51704a18d67731d6ebf65f0c75f5d43a168ef7ce)
- [2026-12-08 · Show how evidence for a harness swap changes with the equivalence margin](https://github.com/AthenaTheOwl/modelswap-replay/commit/4e6306de03bce036140e1618d005c53326ced58e)

### decision-freshness
- The last addition to the public DEC series landed 2026-10-20, 66 days before the December 25 cutoff. [decisions/DEC-MSR-001-minimum-sample-guard.md](https://github.com/AthenaTheOwl/modelswap-replay/blob/1b9f9e9d08d698964fad4d0597db086e43947bde/decisions/DEC-MSR-001-minimum-sample-guard.md)
