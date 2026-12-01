# Robust Multi-Asset Portfolio Optimization for Turkish Investors

How should a Turkish investor split their savings between Turkish stocks, gold, silver, US dollars, euros and TL deposits? This project builds optimization models in Python and Gurobi to answer that question. Each model is then tested on data it has not seen.

> **Status:** Stage 1 of 4 is complete. Stages 2–4 are in progress (see [Roadmap](#roadmap)).

---

## Why this project?

Turkey is a hard place to invest. Inflation is high, the lira loses value quickly and the stock market swings sharply. A return that looks strong in TL can be close to zero in USD terms. For example, from 2015 to 2026 **BIST 100 returned about 24% a year in TL but about −4% a year in USD**.

This project looks for portfolios that hold up in both TL and USD terms.

## Data

- **25 assets, daily, January 2015 to November 2026**, from Yahoo Finance (`yfinance`):
  - **20 large BIST stocks:** banks, holdings, autos, energy, defence, retail, telecom and others
  - **Gold and silver**, converted to TL
  - **USD/TRY and EUR/TRY**
  - **BIST 100** (XU100), used only as a benchmark
- Prices are adjusted for dividends and splits.

## Methods (Stage 1)

| Step | What it does |
|---|---|
| Risk profile | Annualised return in TL and USD, volatility, maximum drawdown and correlation matrix |
| Mean–variance optimisation | Markowitz quadratic program solved with **Gurobi**: minimise portfolio variance subject to a target return, fully invested, no short selling |
| Efficient frontier | The best achievable return at each risk level |
| Weight cap | No single asset above 20%, plus a sensitivity analysis over caps of 10%, 20%, 30%, 50% and uncapped |
| Max-Sharpe portfolio | Best return per unit of risk relative to a TL deposit rate. Solved as a convex QP with the Charnes–Cooper transformation |
| Out-of-sample backtest | Portfolios built on 2015–2021 data only, then held from January 2022 to November 2026 and compared with BIST 100, an equal-weight (1/N) portfolio and a TL deposit |

## Key findings

**1. In USD terms most Turkish stocks did not create value.**
- 13 of the 20 stocks returned zero or less in USD.
- All of the banks were negative.
- Gold returned about 10% a year in USD and had almost no correlation with stocks, which made it the strongest diversifier.

**2. Weight caps cost almost nothing at low and medium risk.**
- Caps between 20% and 50% leave the frontier almost unchanged up to medium risk. They only remove the "put everything in one stock" end of the curve.
- A 10% cap is too tight: it raises the minimum achievable risk from 14.8% to about 17.4%.

**3. A mix of deposits and the max-Sharpe portfolio beats the minimum-risk portfolio for cautious investors.**
- 50% in deposits and 50% in the max-Sharpe portfolio: about 9.5% risk.
- The minimum-risk portfolio: 14.8% risk.
- Both have roughly the same expected return.

**4. Out-of-sample test, January 2022 to November 2026 (portfolios fixed on 1 January 2022 and held):**

| Strategy | Annual return (TL) | Annual return (USD) | Volatility | Max drawdown | 100k TL → | Sharpe* |
|---|---|---|---|---|---|---|
| Minimum-risk portfolio | 51.8% | 15.6% | 22.2% | −20.9% | 774,503 TL | 0.46 |
| Max-Sharpe portfolio | 49.0% | 13.5% | 23.5% | −24.3% | 706,687 TL | 0.31 |
| Equal weight (1/N) | 55.7% | 18.6% | 28.8% | −22.0% | 876,603 TL | 0.49 |
| BIST 100 | 42.5% | 8.5% | 29.1% | −29.6% | 568,068 TL | 0.03 |
| TL deposit (actual rates, TCMB) | 41.6% | 7.9% | 1.7% | 0.0% | 551,848 TL | — |

\*Sharpe = (annual return − TL deposit return) / volatility, over the test period.

The TL deposit uses actual Central Bank of Turkey data: the monthly average rate on TL deposits with up to 3 months' maturity (EVDS series `TP.TRY.MT02`). It averaged about 14% a year in 2015–2021 and about 42% in 2022–2026.

- **All three diversified strategies beat BIST 100 and TL deposits, in both TL and USD terms.** The minimum-risk portfolio earned about 9 percentage points more per year than BIST 100, with lower volatility and a shallower drawdown.
- **BIST 100 barely beat a bank deposit.** It returned 42.5% a year against 41.6% for deposits, but with 29% volatility and a 30% drawdown. Its Sharpe ratio was close to zero.
- **The simple equal-weight portfolio did as well as the optimised ones**, and slightly better on a risk-adjusted basis. This matches a well-known result (DeMiguel, Garlappi & Uppal, 2009): past average returns are poor estimates of future returns.
- The max-Sharpe portfolio relies most on those return estimates, and it did worst of the three optimised strategies. The minimum-risk portfolio uses only the covariance matrix, which is more stable over time, and it held up better.
- This result motivates Stages 2–3, which focus on robust estimation.

## Limitations

- **Only one train/test split.** A rolling (walk-forward) backtest is planned for Stage 3.
- **Survivorship bias.** The stocks are large companies that still exist today.
- **The max-Sharpe frontier analysis still uses a constant deposit rate of 22%.** The backtest uses actual TCMB rates, and the frontier will be updated in Stage 2.
- **No transaction costs or taxes**, including the withholding tax on deposit interest.
- **Past performance does not guarantee future results.** This is an educational project, not investment advice.

## Roadmap

- [x] **Stage 1, core model:** Markowitz, efficient frontier, weight caps, max-Sharpe and out-of-sample backtest
- [ ] **Stage 2, full investment universe:** all BIST stocks, TEFAS mutual funds, ETFs, bonds and TL deposits. Robust inputs (Ledoit–Wolf shrinkage) and cardinality-constrained MIQP (at most K assets, minimum position size, asset-class limits)
- [ ] **Stage 3, risk and testing:** CVaR minimisation (Rockafellar–Uryasev LP), monthly walk-forward backtest, transaction costs and crisis-period analysis. Goal: beat equal-weight on a risk-adjusted basis
- [ ] **Stage 4, interactive app (Streamlit):** conservative, balanced or aggressive profiles; a "minimum return / maximum loss" input; TL, USD and real (inflation-adjusted) views; and a choice of weight cap, shown together with its outcomes

## Repository

| File | Contents |
|---|---|
| `01_veri_cekme.ipynb` | All of Stage 1. It starts with a first 7-asset analysis (data, growth chart, risk table, correlation, first Markowitz model), then moves to the 25-asset universe (efficient frontier, weight caps, max-Sharpe and backtest) |
| `02_tcmb_verisi.ipynb` | Central Bank of Turkey (EVDS) data: TL deposit rates and CPI, with yearly averages |
| `data/` | Saved TCMB data (monthly deposit rates and CPI) |
| `requirements.txt` | Python packages |

Notebook comments are in Turkish.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook
```

Gurobi requires a licence. Free academic licences are available at gurobi.com.

TCMB data needs a free EVDS API key. Register at evds3.tcmb.gov.tr and set it as an environment variable named `EVDS_API_KEY`. Never write the key into a notebook.

## Author

**Eylül Vurucu**, Industrial Engineering, Bilkent University
