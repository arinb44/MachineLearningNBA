# Plan: Fix the live app's model-loading crash

## Project Title
Retrain the NBA predictor on a current scikit-learn and pin it, so the Streamlit Cloud app loads again.

## Objective
The live app crashes on every page that makes a prediction. Streamlit Cloud installs the newest scikit-learn on Python 3.14, but `models/nba_predictor.pkl` was saved by scikit-learn 1.6.1, and the newer version cannot rebuild its decision trees (`TypeError` in `Tree.__cinit__`). We will retrain the model with the current scikit-learn, pin that exact version in `requirements.txt`, and ship it through a pull request to `main`.

## Requirements
1. `models/nba_predictor.pkl` loads with no error under the scikit-learn version pinned in `requirements.txt`.
2. `requirements.txt` pins scikit-learn to the exact version the model was saved with.
3. The pinned version installs on Streamlit Cloud (Python 3.14) and in CI and Docker (Python 3.12).
4. The retrained model is trained the same way as today (same script, data, features and `random_state=42`). Its winner accuracy and MAE are reported and compared with the README table.
5. The full pytest suite passes in an environment that matches the cloud's packages, and it fails on the old model in that same environment (so the tests really catch this bug).
6. After the PR is merged, the live app's home page shows predictions with no error.

## Scope
**In scope:** `requirements.txt`, `models/nba_predictor.pkl`, `data/output/feature_importance.csv` (rewritten by training; approved), a one-line README setup note, `tests/` only if the existing tests don't catch the bug, and the docs in `output/fix-model-loading/`.

**Out of scope:** everything in `app/` (the Tip Off design and app code), other `data/` files, model changes (features, algorithm, settings), the user's existing `.venv`, and the unrelated uncommitted changes already in the working tree (2 deleted files in `output/nba-redesign/directions/`, and `.impeccable/`).

## Technical Approach
- **Why retrain instead of pinning the old version:** scikit-learn 1.6.1 has no wheels for Python 3.14, so pinning it would make the cloud install fail. A model saved by the current version and pinned to it fixes the crash and keeps the cloud and the model in step.
- **Environment:** a throwaway virtual environment with Homebrew Python 3.12, created in the session scratchpad (outside the project, so the user's `.venv` is untouched). It installs `requirements.txt` + pytest from PyPI, which gives the same latest scikit-learn the cloud gets. Python 3.12 matches CI and Docker; pickles move between Python 3.12 and 3.14 fine as long as the scikit-learn version matches.
- **Training:** `python scripts/train_model.py` from the repo root, unchanged. It reads the 2025-26 season results, prints the walk-forward metrics, and writes the model and the feature-importance CSV.
- **Pin:** `scikit-learn==<installed version>`. An exact pin, because scikit-learn's saved-model format can change between minor versions. Other packages stay unpinned (they don't affect whether the model loads).
- **Branch:** `fix/model-loading`, created from the latest `origin/main` (which already contains the Tip Off design and the newest data refreshes). The unrelated working-tree changes carry over to it, but they are never staged.
- **Rejected alternative:** training the model when the app starts, instead of committing a pickle. It can never go out of step, but it slows every cold start and needs changes in `app/common.py`, which is out of scope.

## Files Affected
| File | Change | Reason |
|---|---|---|
| `requirements.txt` | Modify | Pin `scikit-learn==<version>` |
| `models/nba_predictor.pkl` | Replace | Retrained with the pinned scikit-learn |
| `data/output/feature_importance.csv` | Regenerate | Written by training (approved) |
| `README.md` | Modify (1 line) | Setup note: Python 3.12+ is required (scikit-learn 1.10.0 needs it; corrected from 3.10+ during Milestone 2) |
| `tests/test_app.py` | Modify, only if needed | Add a model-load test if the existing page test doesn't fail on the old model |
| `output/fix-model-loading/*.md` | Create | Agent, plan, progress, decisions and summary docs |

## Dependencies
No new packages. pytest is already used by CI and only goes in the throwaway environment.

## Testing Strategy
- Command: `<scratch-venv>/bin/python -m pytest` from the repo root.
- **Milestone 1:** run it against the *old* model and confirm `tests/test_app.py::test_page_runs` fails with the same `Tree.__cinit__` error (proves the test catches it). If it doesn't fail, add a small test that loads the model through `NBAPredictor.load_model()`.
- **Milestone 2:** run the full suite against the retrained model. All tests must pass.
- **On the PR:** CI (`.github/workflows/ci.yml`) installs `requirements.txt` on Python 3.12, runs pytest and builds Docker, so it checks the pin independently.

## Milestones
1. **Branch and reproduce.** `git fetch origin`; `git switch -c fix/model-loading origin/main`; create the scratch Python 3.12 venv; install the requirements; run pytest and confirm it fails the same way as the live app. *No commit (no code changes yet, unless a test has to be added).*
2. **Retrain and pin.** Run `scripts/train_model.py`; pin scikit-learn in `requirements.txt`; add the README setup note; compare the metrics with the README table; run the full suite. *Proposed commit:* "Retrain the model on scikit-learn <version> and pin it".
3. **Ship.** Ask which repository to push to, push the branch, and open a PR to `main` (each with approval). Check that CI passes on the PR.
4. **Verify live.** After you merge the PR, open the live app in the browser and confirm the home page shows predictions. Then write `summary.md`.

## Decision Points
1. **Network access (Milestone 1):** `git fetch` and `pip install` from PyPI. Asked with this plan's approval.
2. **README results table:** if the retrained model's accuracy or MAE differ from the table (67.5%, 11.91 pts), whether to update the table.
3. **Commit:** the files and message, before committing.
4. **Repository, push and PR:** which repository to push to, then approval to push and to open the PR.

## Risks & Limitations
- **Local `.venv` breaks for the new model:** it runs Python 3.9 with scikit-learn 1.6.1, which can't load the new pickle or install the new scikit-learn. You'd need to recreate it with Python 3.12 (`python3.12 -m venv .venv`). I won't touch it unless you ask.
- **Predictions may shift slightly:** same data and seed, but a different library version can produce slightly different trees.
- **Future Python upgrades on the cloud:** an exact pin can lack wheels for a newer Python. That would show up as a failed install (a clear error), not as a silent crash.
- **Redeploy:** Streamlit Cloud normally redeploys and reinstalls packages when `main` changes. If it doesn't, you'd need to reboot the app from "Manage app" (I can't do that).
- **CI on `main` is probably failing right now** for the same reason. This fix should turn it green.

## Open Questions
- None blocking. The repository to push to is asked before the first commit.

**Status:** Approved on 2026-12-11
