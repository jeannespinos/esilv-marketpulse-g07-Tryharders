# TD10, TD11, TD12 - Jeanne Espinos

Team Tryharders (G07) - GitHub: jeannespinos

I did not write a separate report file during these labs.
My work for TD10 to TD12 is in the Git history and in the Pull Requests listed below.

## TD10 - Bloomberg provider

What I did (branch `feature/bloomberg-provider`, PR #19, merged):

- Created `src/providers/bloomberg_provider.py` in APPROVED_SAMPLE mode
  (data from `data/sample/bloomberg_reference_sample.json`, no live Bloomberg access).
- Mapping: AAPL -> AAPL US Equity, SP500 -> SPX Index.
  The tickers stay AAPL and SP500 in the rest of the app.
- Functions: `load_sample()`, `find_series()`, `normalize_series()`, `fetch_bloomberg_prices()`,
  and `fetch_raw_bloomberg_history()` as an empty LIVE boundary (NotImplementedError).
- In `src/main.py`: created `build_market_snapshot()`, and `main()` only displays the snapshot.
  `main.py` stays import-safe with `if __name__ == "__main__":`.
- `analytics.py` was not changed: `align_series()`, period return, base 100 and relative
  performance are reused.

How I checked it:

- My normalized rows are equal to `bloomberg_reference_expected.json`: `42 42` and `True`.
- `python src/main.py` shows `Provider : Bloomberg stage` and `Access mode : APPROVED_SAMPLE`,
  21 observations, +6.48% / +2.15% / +4.33 percentage points.
- Importing `main` and calling `build_market_snapshot()` prints only the values, not the terminal output.

Live Bloomberg connectivity is not demonstrated.

## TD11 - Dash dashboard

The dashboard (`src/dashboard.py`) was written by a teammate (mlemiere).
It uses my `build_market_snapshot()` from TD10, so it does not call the providers and does not
recalculate the returns.

My part:

- I installed the dependencies (`dash`, `plotly`) and ran `python src/dashboard.py`.
- I reviewed it against the TD11 checklist and found one problem: the dashboard showed
  "Bloomberg stage" but not the access mode APPROVED_SAMPLE. I fixed it in TD12 (see below).

## TD12 - Integration and release

What I did:

- Fix (branch `feature/final-integration`, PR #26, merged): `snapshot["provider"]` is now
  `"Bloomberg stage - APPROVED_SAMPLE"`, as required by the snapshot contract.
  The terminal and the dashboard both show the access mode honestly.
- Merge conflict: my README and the README from PR #23 (Maelys) were in conflict.
  I kept her README with `git checkout --theirs README.md` and kept my fix in `main.py`.
- Reproducibility test: `git clone` in a new folder `marketpulse-repro`, then an empty
  virtual environment (`python -m venv .venv`), `pip install -r requirements.txt`,
  `python src/main.py` and `python src/dashboard.py`. Everything works.
  (PowerShell blocked `Activate.ps1`, so I used `.venv\Scripts\python.exe` directly.)
- Checkpoint C evidence: `evidence/checkpoint-c/jeannespinos/` (README + 3 screenshots).

## What I learned

- A provider translates its own identifiers and fields into canonical rows;
  after that, the same analytics work for CSV, Yahoo and Bloomberg.
- One shared snapshot avoids having two different results in the terminal and the dashboard.
- How to solve a merge conflict and how to test that another person can run the project.
