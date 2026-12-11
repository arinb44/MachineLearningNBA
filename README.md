# NBA Game Predictor

[![Live demo](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://machinelearningnba-p3cxa6nsk6hgcuclcwssdx.streamlit.app)
[![CI](https://github.com/arinb44/MachineLearningNBA/actions/workflows/ci.yml/badge.svg)](https://github.com/arinb44/MachineLearningNBA/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Machine learning system for predicting NBA game outcomes (winner, margin, and calibrated win probability) from game results.

**[Try the live demo](https://machinelearningnba-p3cxa6nsk6hgcuclcwssdx.streamlit.app)** — pick any two teams and see the prediction, then explore team and player charts.

## How the model works

- **Point-in-time features** ([scripts/features.py](scripts/features.py)): every game's features are computed only from games played *before* it — season-to-date margin, last-10 form, home/road splits, rest days, back-to-backs. No information from the future leaks into training.
- **Walk-forward validation**: the model is always trained on the past and tested on the future (`TimeSeriesSplit`), never on a random split.
- **Calibrated probabilities**: win probability comes from a logistic calibrator fit on held-out predictions, not a hand-tuned formula. A reported 60% should win about 60% of the time — `track_accuracy.py`'s accuracy-by-confidence report is the check.

## Results

Measured on the full 2025-26 regular season (1,225 games), scored only on games the model had never seen at training time, and compared against the naive baselines that any honest sports model has to beat:

| Metric | Model | Naive baseline |
|---|---|---|
| Winner accuracy | **67.5%** | 55.2% (always pick the home team) |
| Margin error (MAE) | **11.91 pts** | 13.40 (constant home-court edge) |

`python scripts/train_model.py` reproduces this table on every run.

## Project Structure

```
├── scripts/            All runnable scripts (run them from the repo root)
│   ├── config.py                   Season + file paths (one place to change them)
│   ├── features.py                 Shared point-in-time feature engineering
│   ├── fetch_player_stats.py       Fetch latest player stats from the NBA API
│   ├── fetch_game_results.py       Fetch latest game results
│   ├── fetch_game_logs.py          Fetch game logs / per-game std deviations
│   ├── fetch_injuries.py           Fetch current injuries from ESPN
│   ├── fetch_schedule.py           Fetch the full NBA schedule from ESPN
│   ├── fetch_rosters.py            Fetch current rosters and this season's player stats from ESPN
│   ├── player_pool.py              Build the Players page pool (current rosters, 15+ minutes)
│   ├── fetch_team_logos.py         Download all 30 team logos to static/logos/
│   ├── teams.py                    Team names, colors, and logo paths
│   ├── injury_tracker.py           Manually track injuries, adjust predictions
│   ├── adjust_team_power.py        Build injury-adjusted team power ratings
│   ├── find_consistent_players.py  Find most consistent players per stat
│   ├── train_model.py              Train the prediction model
│   ├── predict_games.py            Predict games listed in data/input/games_to_predict.txt
│   ├── track_accuracy.py           Compare predictions vs. actual results (and Vegas)
│   ├── merge_vegas_lines.py        Merge point spreads for model-vs-Vegas reports
│   ├── visualize_predictions.py    Generate accuracy graphs and dashboards
│   └── check_files.py              Debug helper: verify data files exist
├── tests/              Pytest suite for the feature engineering (run: pytest)
├── data/
│   ├── input/          Fetched stats, training data, games to predict
│   ├── output/         Predictions and model analysis outputs
│   └── tracking/       Accuracy tracking history (all-time + per-session)
├── models/             Trained model (nba_predictor.pkl)
├── docs/               Guides — see docs/README.md for an index
├── reports/            Generated graphs and betting spreadsheets
├── static/logos/       Team logos (from ESPN) used by the demo's cards and charts
├── app/                Demo pages: predictions, teams, players
├── streamlit_app.py    Interactive demo (streamlit run streamlit_app.py)
└── Dockerfile          Reproducible environment — see Quick start below
```

## Interactive demo

**Hosted version: https://machinelearningnba-p3cxa6nsk6hgcuclcwssdx.streamlit.app**

The demo has three pages:

- **Predictions**: a daily slate from the NBA schedule, one matchup card per game with the TV network, tip-off time, arena, and the model's pick. Step through game days, or pick a team to see only its upcoming games. Below that, pick any two teams for the predicted margin, calibrated win probability, a tale-of-the-tape comparison, both injury reports, and each team's form over the season.
- **Teams**: power rankings, offense vs. defense, a season race of games over .500, home vs. road margins, and a detail view for any team with its game-by-game results and top scorers.
- **Players**: everyone on a current roster who averages 15+ minutes, on their current team. Stat leaders, scoring load vs. efficiency (highlight any teams or players), and a percentile profile with the player's headshot that you can compare against another player. Until new-season games are played, stats are from last season; after that they come from ESPN live. Rosters, the schedule, and injuries refresh automatically every Monday (a GitHub Actions workflow commits the latest from ESPN); **Refresh rosters** pulls them on demand, and *New in the rotation* lists rookies and breakout players once they reach 15 minutes a game.

Team logos mark every team in the charts. To refresh the schedule, rosters, or logos from the command line:

```bash
python scripts/fetch_schedule.py
```

```bash
python scripts/fetch_rosters.py
```

```bash
python scripts/fetch_team_logos.py
```

To run it locally:

```bash
streamlit run streamlit_app.py
```

The demo calls the same prediction code path as the command-line tool, so it can never drift from the trained model.

## Quick start with Docker

No Python setup required — this trains the model and predicts the sample games in one command:

```bash
docker build -t nba-predictor . && docker run --rm nba-predictor
```

Run any individual script the same way:

```bash
docker run --rm nba-predictor python scripts/train_model.py
```

To predict your own games, mount a local copy of the input folder:

```bash
docker run --rm -v "$PWD/data:/app/data" nba-predictor python scripts/predict_games.py
```

Or serve the interactive demo at http://localhost:8501:

```bash
docker run --rm -p 8501:8501 nba-predictor streamlit run streamlit_app.py --server.address 0.0.0.0
```

## Setup (without Docker)

Needs Python 3.12 or newer.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Workflow

All scripts are run from the repository root.

All fetch scripts accept `--season` (default `2025-26`; also settable via the `NBA_SEASON` env var or `scripts/config.py`).

### 1. Update data (weekly)

```bash
python scripts/fetch_player_stats.py
python scripts/fetch_game_results.py
python scripts/fetch_injuries.py
```

### 2. Train the model

```bash
python scripts/train_model.py
```

Prints the walk-forward validation report (model vs. baseline), then saves the model to `models/nba_predictor.pkl` and feature importance to `data/output/feature_importance.csv`. Retrain whenever you fetch new results.

### 3. Predict games

Edit `data/input/games_to_predict.txt` (away team first):

```txt
DET vs CLE
PHI vs ORL
GSW vs BOS
```

```bash
python scripts/predict_games.py
```

Results land in `data/output/predictions_output.txt` and `data/output/predictions.csv`. If `fetch_injuries.py` has been run, each injured player's value (minutes × PIE, weighted by status) is subtracted from their team's predicted margin automatically.

### 4. Track accuracy & visualize

```bash
python scripts/track_accuracy.py
python scripts/visualize_predictions.py
```

Graphs are saved to `reports/`.

### 5. (Optional) Compare against Vegas

Get historical point spreads (sportsbookreviewsonline.com season workbooks, Kaggle NBA odds datasets, or the-odds-api.com), shape them into a CSV with columns `date,home_team,away_team,home_spread`, then:

```bash
python scripts/merge_vegas_lines.py path/to/odds.csv
python scripts/track_accuracy.py
```

The accuracy report will show model-vs-Vegas margin error and winner accuracy. Beating the closing line consistently is very hard — treat any "model wins" result with suspicion until it holds up over 100+ games.

## Team Abbreviations

ATL BOS BKN CHA CHI CLE DAL DEN DET GSW HOU IND LAC LAL MEM MIA MIL MIN NOP NYK OKC ORL PHI PHX POR SAC SAS TOR UTA WAS

## Understanding the numbers

- **Win probability** is calibrated against held-out games, so a stated 65% really does win about 65% of the time. For scale: a 1-point edge is ~56%, a 5-point favorite ~66%, a 10-point favorite ~76%, and only lopsided matchups (15+ points) clear 85%.
- **Predicted margin** has a typical error of ~12 points (MAE) — that's normal for NBA models; single-game variance is huge.

## Caveats

- The model accounts for rest days and back-to-backs, but not travel or same-day injury news — check injury reports before using predictions (`scripts/injury_tracker.py` can apply manual adjustments).
- Early-season predictions are skipped/noisier until each team has 5+ games.
- Don't use for playoff games (different dynamics), and treat predictions as one input among many.

More detail in [docs/](docs/README.md) — feature background, the accuracy-tracking file layout, and how to read the generated charts.
