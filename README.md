# CME futures intraday backtests: pre-registered, all killed

This repository holds three Google Colab notebooks:
- one pulls CME 1-minute futures data from Databento;
- two test pre-registered intraday strategies on a zero-lookahead Python backtester.

Every strategy failed its fixed kill rules, and no prop-firm evaluation was bought.

I pre-registered 15 strategies (17 logged trials) on CME futures and gold and killed all 15 on rules fixed in advance, with no capital at risk. This repository holds the CME part: 9 strategies and 11 trials, in Notebooks 2 and 3. The other 6 trials were gold CFD setups tested in TradingView. Their results are listed below, but their code is not included.

| | |
|---|---|
| Logged trials | 17 of a 20-trial budget, across 15 strategies |
| Passes | 0 (all 15 killed) |
| Holdout | Opened once, for H2 only: net −0.03R (Sharpe −0.79, p = 0.68) |
| Spent on prop-firm evaluations | $0 |

## Trial count

| Source | Strategies | Trials | Where |
|---|---|---|---|
| Gold CFD setups A–F (OANDA:XAUUSD, TradingView Deep Backtesting) | 6 | 6 | Not in this repository |
| Notebook 2: S1, S4, S5 | 3 | 5 (S1 and S4 each tested two exit times) | `02_phase1_backtester_S1_S4_S5.ipynb` |
| Notebook 3: S3 (four legs: MES, ZN, MCL, M6E), H2, H3 | 6 | 6 | `03_batch2_backtester.ipynb` |
| **Total** | **15** | **17** | |

Notebooks 2 and 3 together hold 9 strategies and 11 trials: S1, S4, S5, the four S3 legs, H2 and H3. The last 3 trials of the budget stay locked until an idea has a forced counterparty, evidence after 2021 and an expected move of 3× its cost.

## Results

All 15 were killed. No CME strategy earned more than +0.01R a trade before costs; the only gross edges, in two gold systems held overnight, died on costs and swaps.

| Strategy (market, trials) | Before costs | Cost per trade | Net: Design / Validation |
|---|---|---|---|
| Gold A–C, M15 (XAUUSD CFD, 3) | +0.042 / −0.052 / −0.005R | Not modelled | A: negative after costs; B, C: no edge |
| Gold D–F, 4H and daily (XAUUSD CFD, 3) | +0.171 / +0.135 / +0.035R | Not modelled | D, E: failed after costs and swaps; F: no edge |
| S1 / S4 opening-range breakouts (MES / MCL, 2 trials each) | −0.10 / −0.01R | 0.20 / 0.11R | S1: −0.30 / −0.09R; S4: −0.12 / −0.16R |
| S5 month-end FX fix flow (M6E, 1; 58 trades) | −0.21R | 0.15R | −0.37R / failed |
| S3 last-30-min momentum (MES / ZN / MCL / M6E, 4) | +0.01 / −0.02 / +0.01 / −0.29R | 0.27 / 0.46 / 0.11 / 0.41R | Design: −0.27 / −0.48 / −0.10 / −0.70R |
| H2 morning band-break fade, 0DTE test (MES, 1) | −0.02R | 0.04R | −0.06 / −0.06R; holdout −0.03R |
| H3 stress-day momentum (MES, 1; under 200 trades) | −0.07R | 0.04R | −0.11 / −0.01R |

R is the risk per trade: $300, or $120 per S3 leg.

Gold ran in TradingView Deep Backtesting (OANDA:XAUUSD, Bar Magnifier on), before costs and swaps:

| Setup | Trades |
|---|---|
| A NY trend pullback | 863 |
| B prior-day failure | 170 |
| C overnight breakout | 244 |
| D Donchian breakout | 556 |
| E trend pullback | 437 |
| F NR7 breakout | 322 |

D's profit rested on a few outliers and paid ~6.7% a year in swaps.

## Key findings

1. **Cost in R is set by stop width in ticks:** cost_R ≈ round-trip cost in ticks ÷ stop in ticks. At about 3.5 ticks a round trip, 10–14-micro positions burned 0.11–0.20R; staying under 0.05R needs stops of about 70 ticks.
2. **Daily 0DTE options left no trace in the morning fade:** H2 moved from −0.022R before costs pre-0DTE (2010–2021) to −0.012R in the 0DTE era; its holdout netted −0.03R (Sharpe −0.79, p = 0.68).

## Protocol

Fixed gates, with no rule changed after results were seen. Notebooks 2 and 3 apply these gates in code.

1. **Pre-register:** rules are hashed (SHA-256); any change counts as a new trial.
2. **Design (Jun 2010 – Dec 2018):** 200+ trades, net ≥ +0.05R, permutation p ≤ 0.05.
3. **Validation (2019–2021):** net ≥ half the Design mean.
4. **Prop-firm Monte Carlo (Tradeify 50K):** 30%+ pass chance, positive 12-month net.
5. **Holdout (Sep 2022 – Nov 2026), opened once:** net above 0R, daily Sharpe ≥ 0.5.

## Research engine

- **Data:** Databento 1-minute ES, NQ, CL, GC, ZN and 6E (2010–2026), plus daily VIX, SPX, SX5E and EURUSD ($123).
- **No lookahead:** gap-filled flat bars never trigger orders; a bar hitting stop and target fills the stop; limits need a 1-tick trade-through; no signal crosses a roll.
- **Costs and sizing:** $1.82 per micro round trip plus 1 tick of slippage per side (2 in a stress test); contracts = floor(risk ÷ stop in $), at most 40.
- **Checks:**
  - In the notebooks: hand-calculated toy trades, leaky-signal traps, and a corrupt-the-future trap on real data. Each runs before any real result is shown, and the notebook stops if one fails.
  - During development, outside this repository: synthetic random walks, on which the strategies net about 0R before costs.

## Notebooks

| Notebook | What it does | Writes |
|---|---|---|
| `01_databento_6_instruments_pull_and_clean.ipynb` | Pulls and cleans the Databento 1-minute data | The data folder below |
| `02_phase1_backtester_S1_S4_S5.ipynb` | Tests S1, S4 and S5 on Design and Validation; holdout locked | `results/nb02/` |
| `03_batch2_backtester.ipynb` | Tests the four S3 legs, H2 and H3; holdout gate (opened once, for H2) | `results/nb03/` |

**Data folder:** `MyDrive/Trading_2026/data/`, read by Notebooks 2 and 3:
- **1-minute bars:** `{SYM}_1m_all_hours.parquet`.
  - Notebook 2 reads ES, CL and 6E.
  - Notebook 3 reads ES, ZN, CL and 6E.
- **Daily series:** `{NAME}_daily.parquet`.
  - Notebook 2 reads SPX, SX5E and EURUSD.
  - Notebook 3 reads VIX.
- **Optional:** `fomc_dates.csv`, one ISO date per row in a column named `date`. It replaces the built-in FOMC calendar.

**Results folders:** `results/nb02/` and `results/nb03/`.
- **Both:** `prereg_params.json`, `frozen_selection.json`, `trial_log.csv`, `scorecard.csv`, `summary_design.csv`, `summary_validation.csv`, `run_summary.json` and trade-level `trades_*.csv`.
- **Notebook 3 only:** `cost_screen.csv`, `montecarlo.csv`, `holdout_log.json` and `holdout_results.csv`.
- **Shared budget:** Notebook 3 reads `results/nb02/trial_log.csv` to enforce the 20-trial budget across both notebooks.

## Reproduce in Google Colab

All three notebooks run in Google Colab, one after another. There are no scripts or command-line tools.

1. **Copy the notebooks** to your Google Drive and open each one in Colab. They read and write under `/content/drive/MyDrive/Trading_2026/`. To use another folder, change `BASE_DIR` in the first code cell of Notebooks 2 and 3, and the matching path in Notebook 1. `BASE_DIR` is not part of the hashed parameters.
2. **Add your own Databento API key.** When Notebook 1 prompts via `getpass`, paste your Databento API key and press Enter. Never hardcode a key in any cell.3. **Run Notebook 1** to build the data folder.
   - The original pull cost $123 of Databento usage, so check current pricing before you run it.
   - Market data is licensed, so none is included here. Each reader pulls their own copy into their own Drive.
4. **Run Notebook 2, then Notebook 3,** each with *Runtime → Run all*. Each one runs its toy tests and lookahead traps before loading real results.

Three rules protect the results:
- **Parameter hash.** The first run hashes every parameter into `results/nbXX/prereg_params.json`. If a parameter changes later, the notebook stops, unless you set `ACCEPT_NEW_PREREG = True`. That setting logs the change as a new trial.
- **Holdout lock.** The holdout (Sep 2022 – Nov 2026) stays out of memory until two things are true: `OPEN_HOLDOUT_FOR` names a strategy the scorecard marks eligible, and `HOLDOUT_CONFIRMATION` matches `GATE_SENTENCE` exactly. Every opening is logged to `holdout_log.json`.
- **Separate trial logs.** A fresh run writes its own trial log. The logs in `results/` are the original record.

## Repository layout

```
.
├── README.md
├── LICENSE
├── .gitignore
├── notebooks/
│   ├── 01_databento_6_instruments_pull_and_clean.ipynb
│   ├── 02_phase1_backtester_S1_S4_S5.ipynb
│   └── 03_batch2_backtester.ipynb
└── results/
    ├── nb02/
    │   ├── prereg_params.json
    │   ├── frozen_selection.json
    │   ├── trial_log.csv
    │   └── scorecard.csv
    └── nb03/
        ├── prereg_params.json
        ├── frozen_selection.json
        ├── trial_log.csv
        ├── holdout_log.json
        └── scorecard.csv
```

`.gitignore` excludes:
- market data (`.dbn`, `.dbn.zst`, `.parquet`);
- trade-level CSVs, which hold prices derived from licensed data;
- secrets;
- PDFs.

## License

MIT. See `LICENSE`. This is a research record, not investment advice.
