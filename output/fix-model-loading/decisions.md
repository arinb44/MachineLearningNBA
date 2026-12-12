# Decisions: fix-model-loading

| Date | Decision | User's answer |
|---|---|---|
| 2026-12-11 | Goal | The live app works again |
| 2026-12-11 | Priority: smallest change (pin old versions) or lasting fix (retrain) | Lasting fix; retraining OK |
| 2026-12-11 | Off limits | Tip Off design in `app/`; data files in `data/` |
| 2026-12-11 | `data/output/feature_importance.csv`, which retraining rewrites | Let it update |
| 2026-12-11 | Where to commit | New branch from `main`, merged by PR |
| 2026-12-11 | programAgent.md | Approved as drafted |
| 2026-12-11 | Plan | Approved, including network access for `git fetch` and `pip install` |
| 2026-12-11 | README results table | No change needed: the retrained model reproduces 67.5% / 11.91 MAE exactly |
| 2026-12-11 | README Python note | 3.12+ (scikit-learn 1.10.0's minimum), correcting the plan's 3.10+ |
| 2026-12-11 | GitHub repository | arinb44/MachineLearningNBA (origin) |
| 2026-12-11 | Commit (code, model, README, docs) | Approved |
| 2026-12-11 | Push to origin/fix/model-loading; open PR into main | Approved; PR #2 opened |
| 2026-12-11 | Turn on Auto-fix for PR #2 | Requested; blocked by the app's auto-mode check, so it stayed off |
| 2026-12-11 | Merge PR #2 | Merged by the user (1cddcb6) |
| 2026-12-11 | Commit the final docs | Requested by the user; committed on `fix/model-loading` |
