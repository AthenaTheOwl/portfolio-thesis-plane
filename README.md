# portfolio-thesis-plane

Modelswap Replay and Trace-to-Eval Harness share the W50 lead at 12/20. Compare the same recorded tasks under a fixed resource budget and runner configuration before attributing a difference to a new model. The [December 8 review](docs/2026-W50-evidence.md) records the cutoff, source coverage and two registry entries with unknown activity.

## What it does

Attention drifts to whatever is loudest that week, and the repos you have quietly stopped believing in keep getting a pass because nobody writes the verdict down. This is a weekly cadence tool that writes the verdict down. Once per ISO week it scores every repo in the portfolio and emits one Markdown card per repo plus a top-of-week roll-up that names the top-two ATTEND repos and the bottom-three RETIRE candidates.

The thesis-alive score is not a model's mood. It is a five-factor checklist, 0 to 20, computed against typed signals: recent model releases that strengthen or invalidate the bet, competing open-source repos that closed the gap, new papers that confirm or undercut the approach, run-evidence in the target repo, and decision-log freshness. The card forces one of ATTEND, FREEZE, or RETIRE. There is no "needs more thought" box to hide in. That is the whole point.

## Try it

```bash
python -m portfolio_thesis_plane show
python -m portfolio_thesis_plane show --week 2026-W26
```

The first command opens the latest scorecard. The second reproduces the June ranking, when Dream Replay CLI and Eval Forge led at 8/20. The [W50 roll-up](reports/2026-W50/_rollup.md) lists all 20 December decisions. Two slots always receive ATTEND and three receive RETIRE. See the evidence card before acting on a bottom-three slot.

## Live demo

A Streamlit page (`streamlit_app.py`) renders the same scorecard interactively: the ranked table with per-factor sub-scores, a verdict filter, and the forced-ATTEND headline. It reads the committed registry and latest signals directly — no network, no secrets.

Run it locally:

```
python -m uv run --with streamlit streamlit run streamlit_app.py
# or: pip install -r requirements.txt && streamlit run streamlit_app.py
```

Deploy on Streamlit Community Cloud -> New app -> repo
`AthenaTheOwl/portfolio-thesis-plane`, branch `main`, main file
`streamlit_app.py`.

<!-- live url: (add after first Streamlit Community Cloud deploy) -->

## How it connects

The two December picks cover different steps. [Modelswap Replay](https://github.com/AthenaTheOwl/modelswap-replay) compares candidate models on the same requests. [Trace-to-Eval Harness](https://github.com/AthenaTheOwl/trace-to-eval-harness) turns a failing run into a case the next revision can replay.

## How to run

```
# ranked, readable scorecard from the latest committed week (no args)
python -m portfolio_thesis_plane show

# regenerate the cards + roll-up for a week
python -m portfolio_thesis_plane generate --week 2026-W50

# one repo's score as JSON
python -m portfolio_thesis_plane score --repo modelswap-replay --week 2026-W50

# validate the committed registry, rubric, and schemas
python -m portfolio_thesis_plane validate
```

## Layout

```
portfolio_thesis_plane/   loader, scorer, renderer, report, cli
registry/repos.yaml       the twenty repos and their thesis statements
rubric/thesis-alive.yaml  the five-factor scoring rubric
signals/2026-W50.yaml     typed inputs: model releases, OSS competitors, paper drops
reports/2026-W50/         the week's cards + _rollup.md
schemas/  specs/  decisions/  docs/  tests/
```

## Method update

[October method update: A forced attention ranking still needs a coverage label](docs/attention-under-missing-evidence.md).

## License

MIT. See [LICENSE](LICENSE).
