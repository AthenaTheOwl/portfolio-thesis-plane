# Friday, December 25 · attention review

Modelswap Replay keeps the first slot at 12/20 and Eval Forge the second at 11/20. Trace-to-Eval Harness follows at 10/20. All three sit in the FREEZE band before the required weekly allocation. Modelswap lost a point because its last decision is now 66 days old. The bottom three are unchanged.

For Modelswap, write the effort level into every saved run. Claude Sonnet 5.6 starts at medium effort where Sonnet 5.5 started at high, so a replay that leaves effort unset tests two changes together. That is a proposed test. [Sonnet 5.6 migration guide](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide)

## What was observed

The cutoff was December 25 at 21:52 UTC. The registry was matched to GitHub's public, nonarchived repositories, and 18 default-branch revisions were verified there. Commits from November 26 through the cutoff were read for run evidence. Six registered projects shipped a change with a runnable or readable artifact on December 25, and Athena Site's portfolio audit ran on December 21. Each of the seven earned current-week run evidence. The December 22 punctuation edits count as documentation only. Three of the December 25 changes follow the Field Brief's own release, so they show upkeep more than new direction. [Trace packet](https://github.com/AthenaTheOwl/trace-to-eval-harness/commit/c8d7ba8e04d9d31926e3d3974ed37fa6cfae9d7f) · [Claude 5.6 map](https://github.com/AthenaTheOwl/release-pillar-mapper/commit/3a50b7b3cc37a6e7206ecacdf680c7cd0a5c3069) · [Site audit](https://github.com/AthenaTheOwl/athena-site/commit/5a3dfc7)

Model-release impact uses the rubric's 30-day lookback from the December 21 ISO-week Monday. Google's November 18 Neon release has left that window. The December 21 release of Claude Opus 5.6 and Sonnet 5.6 takes its place on the same four projects with the same points. Open-source competition is unchanged: every comparator scored in W51 is still inside 30 days, and none of the framework releases in the [December 25 Field Brief](https://github.com/AthenaTheOwl/ai-field-brief/tree/beeb5906be9d1f99047636088b434f89932b7e49/briefs/2026-W52) was scored as a new one. [Release notes](https://platform.claude.com/docs/en/release-notes/overview)

## What was not rescored

Paper scores are carried from W51 while that factor is under review. One of them has outlived its evidence: Dream Replay CLI's 3 rests on a November 19 paper that is now 36 days old. Scored at zero, that project would fall from 6 to 3 and keep its FREEZE allocation.

Three papers from the December 25 issue bear on registered projects and carry no points yet.

| Paper | Where it could count |
|---|---|
| [DiffScope](https://arxiv.org/abs/2612.39844): ten coding-agent harnesses tested with the model held fixed | Modelswap Replay, Trace-to-Eval Harness |
| [Supervision once approval is automated](https://arxiv.org/abs/2612.36092): what people type when they refuse an agent's action | Review Queue |
| [Audit Starvation](https://arxiv.org/abs/2612.41276): which violation types a limited audit budget misses | Review Queue, Eval Forge |

Decision age comes from the last default-branch commit adding a DEC Markdown file under `decisions/`. Two registered projects, HBM Supply Tracker and Interconnect Queue Risk, still have no public repository, so their activity and decision age are unknown. A third project receives RETIRE because the allocation requires three slots. Inspect the recorded evidence before changing any project's status. [All 20 assignments](../reports/2026-W52/_rollup.md)
