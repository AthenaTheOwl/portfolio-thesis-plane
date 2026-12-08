---
repo_slug: binding-constraint
iso_week: 2026-W50
total: 5
verdict: RETIRE
forced_verdict: FREEZE
---

# binding-constraint — 2026-W50

**Thesis.** Most weekly planning waste is downstream of one un-named binding constraint. Naming the constraint each week is cheaper than fixing the wrong thing for a quarter.

**Weekly allocation.** `FREEZE` · 5/20. Score band: `RETIRE`.
See the [portfolio ranking](_rollup.md) for the two attention slots and three retirement candidates.

## Factor sub-scores

| Factor | Score |
|---|---|
| model-release-impact | 0 |
| oss-competition | 0 |
| paper-drift | 3 |
| recent-run-evidence | 2 |
| decision-freshness | 0 |

## Evidence trail

### model-release-impact
- No scored model release in the reviewed sources for this thesis.

### oss-competition
- No scored competing open-source release in the reviewed sources for this thesis.

### paper-drift
- The fixed-task pilot found different readings under equal developer time and equal compute spend. Ask which budget binds before choosing a winner. [METR, November 30](https://metr.org/notes/2026-11-30-measuring-ai-uplift-on-a-fixed-research-task/)

### recent-run-evidence
- [2026-12-08 · Show the nearest weight change that switches the leading constraint](https://github.com/AthenaTheOwl/binding-constraint/commit/f17fa4c89b307f42afa31fa342662014b1ed190d)

### decision-freshness
- No DEC entry found under decisions/ at the [reviewed revision](https://github.com/AthenaTheOwl/binding-constraint/tree/f17fa4c89b307f42afa31fa342662014b1ed190d).
