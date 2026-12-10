# MarketPulse - Team Tryharders (G07)

MarketPulse is our team project for the ESILV A4 module **Python, Git, Linux**.

It compares one financial instrument with its benchmark over the same period,
and shows the result in the terminal and in a Dash dashboard.

## What it does

| Item | Value |
|---|---|
| Instrument | AAPL - Apple Inc. |
| Benchmark | SP500 - S&P 500 |
| Lookback | 1 month |
| Interval | Daily |
| Provider used | Bloomberg stage - APPROVED_SAMPLE |

Calculated results:

- period return of the instrument and of the benchmark
- relative performance (instrument minus benchmark, in percentage points)
- base-100 series for both

## Provider and access mode

The final run uses **Bloomberg stage - APPROVED_SAMPLE**.

- Data comes from `data/sample/bloomberg_reference_sample.json`.
- This is an instructor-approved sample file, not a live Bloomberg connection.
- **Live Bloomberg connectivity is not demonstrated.**

The project also contains a Yahoo Finance provider (`src/providers/yahoo_provider.py`, TD08).

## Installation

Requirements: Python 3 and Git.

```bash
git clone https://github.com/jeannespinos/esilv-marketpulse-g07-Tryharders.git
cd esilv-marketpulse-g07-Tryharders
python -m pip install -r requirements.txt
```

## Run

Always run the commands from the root of the repository.

Terminal:

```bash
python src/main.py
```

Dashboard:

```bash
python src/dashboard.py
```

Then open http://127.0.0.1:8050/ in a browser. Press Ctrl+C to stop it.

## Project structure

```text
src/
├── main.py              # build_market_snapshot() + terminal output
├── analytics.py         # alignment, period return, base 100, relative performance
├── dashboard.py         # Dash presentation only
└── providers/
    ├── yahoo_provider.py
    └── bloomberg_provider.py
data/sample/             # local and approved sample data
docs/                    # Bloomberg field mapping (TD09)
```

## Environment constraints

- Run from the repository root, otherwise the data files are not found.
- Internet is needed to install the dependencies.
- No Bloomberg terminal or credential is needed (APPROVED_SAMPLE mode).
- No secret or password is stored in this repository.

## Evidence

- Checkpoints: `evidence/`
- Lab reports of each team member: `RenduTP/`

## Team

See `TEAM.md`.