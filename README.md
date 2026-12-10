# Portfolio optimization: your first complete experiment

Start with **Portfolio_Optimization_Walkthrough.ipynb**. It explains the experiment
in order and contains the full code, so it works without importing the Python file.

## Run it in Google Colab

1. Open https://colab.research.google.com/ and choose **File → Upload notebook**.
2. Upload `Portfolio_Optimization_Walkthrough.ipynb`.
3. Optional: upload the included `etf_prices.csv` using Colab's Files panel. This
   reproduces the exact saved input. Without it, the notebook downloads prices.
4. Choose **Runtime → Run all**. Read the explanation above each code section.
5. Start with the first allocation table, then the final comparison and plots.

For an internet-free practice run, set `USE_DEMO = True` in the notebook. This
uses clearly labeled invented prices. Never report those as historical ETF results.

## Run the Python script locally

Requires Python 3.10 or later. Open a terminal in this extracted folder:

```bash
python -m pip install -r requirements.txt
python portfolio_optimization.py --csv etf_prices.csv
```

The saved CSV is already adjusted for splits and dividends. To download a fresh
copy instead, run `python portfolio_optimization.py`. To practice without a
download, run `python portfolio_optimization.py --demo`.

To include an illustrative fee of five basis points per dollar bought or sold:

```bash
python portfolio_optimization.py --csv etf_prices.csv --cost-bps 5 --output outputs_5bps
```

Five basis points is 0.05%: trading $10 incurs a $0.005 fee. Selling one fund and
buying another charges both legs. This is a sensitivity assumption, not a quoted
brokerage fee. Both strategies exclude the initial purchase and final liquidation
fees, and both use the same subsequent fee rule.

Run the offline correctness checks with:

```bash
python -m unittest -v test_portfolio_optimization.py
```

## What are we testing?

Your hypothesis is that a portfolio chosen using the recent past can fluctuate
less in the following period than a portfolio reset to 25% in each of VTI, VXUS,
IEF, and GLD. We measure these fluctuations with the standard deviation of daily
returns. The computer is choosing four percentages, called **weights**.

For example, `[0.20, 0.10, 0.65, 0.05]` would mean investing $20, $10, $65,
and $5 from a $100 account. These numbers are illustrative, not calculated results.

The equal-weight strategy sets all four weights to 0.25 at each monthly
rebalance. GMV chooses weights that minimize the portfolio's estimated variance
using the previous 252 daily returns. This is an optimization problem: there is
no neural network or prediction of tomorrow's price.

## Why do we need returns instead of prices?

If a fund rises from $100 to $102, its return is `102 / 100 - 1 = 0.02`, or 2%.
If another fund rises from $200 to $204, it also earns 2%. Returns make funds
comparable even when their share prices differ. `prices.pct_change()` performs
this calculation down each column. A return of 0.02 is 2%, not 0.02%.

Adjusted closes incorporate splits and distributions; their percentage changes
approximate total returns with reinvestment. Do not add dividends again.

## Why a covariance matrix?

Looking only at each fund's volatility misses how they move together. Imagine
two invented funds: on one day A gains 2% and B loses 2%; on another day A loses
2% and B gains 2%. A portfolio initially split equally has offsetting movements
on each individual day when evaluated at those equal weights. The idea is that
combining investments can reduce fluctuations when their movements differ.

Our 4 × 4 covariance matrix summarizes this information. Its diagonal entries
are the individual funds' variances. Its other entries describe whether pairs
tend to move together or in opposite directions. Correlation is a standardized
version of covariance; their numerical values are different.

For two assets, portfolio variance is:

`wA² × variance(A) + wB² × variance(B) + 2 × wA × wB × covariance(A, B)`.

For four assets, the compact form is `w.T @ covariance @ w`. A useful equivalent
interpretation is the sample variance of `window @ w`: hypothetical daily
portfolio returns at fixed weights in that historical estimation window.

CVXPY finds weights minimizing that quantity, subject to two rules:

- Every weight is at least zero: no short positions.
- The weights add up to one: invest the full account without borrowing.

Minimizing variance also minimizes its square root, standard deviation.

## Exact timing: how we avoid using future information

The account starts at the first available January 2020 closing price. With this
dataset, that is January 2. It starts at $100, and its first measured return is
January 3. This matches the timing in your baseline screenshot.

For the first GMV allocation, we estimate covariance using 252 returns from
January 2 through December 31, 2019. We trade at the January 2, 2020 close and
the new holdings earn subsequent returns.

For every later month, we rebalance at its first available trading close:

1. The old holdings experience that day's price movement.
2. Compute the new target using only returns dated before that trading date.
3. Rebalance at the close, deducting fees if enabled.
4. The new holdings earn the next trading day's return.

The one-day separation between the last observation used for estimation and
the execution close is intentional. The code records every estimation window's
start and end dates so you can inspect this rule.

Between rebalances, holdings move with their individual funds. For instance,
$25 in a fund becomes $27.50 after a 10% gain. Its portfolio percentage can
therefore drift above 25%. Resetting weights to 25% every day would describe a
different strategy. Our code trades monthly.

The data begin in December 2012, as proposed, but each decision uses just the
latest 252 return observations. The actual price matrix is **3,290 × 4**, not
4,748 × 4: daily market data omit weekends and holidays. There are **1,507**
measured portfolio returns in this 2020–2025 backtest. A window of 252 returns
requires 253 price observations.

## Historical results from the included data

These are the executed zero-fee results, starting with $100 on January 2, 2020
and ending December 31, 2025. Annualization uses `daily_std × sqrt(252)`.

| Metric | Equal weight | Rolling GMV |
|---|---:|---:|
| Annualized volatility | 11.39% | 7.12% |
| Total return | 83.34% | 13.50% |
| Compound annual growth rate (CAGR) | 10.64% | 2.13% |
| Maximum drawdown | -20.44% | -21.51% |
| Ending value of $100 | $183.34 | $113.50 |

GMV's measured volatility is approximately **37.46% lower** relative to the
equal-weight strategy. Its first allocation is approximately 16.97% VTI,
8.86% VXUS, 74.16% IEF, and 0.00% GLD. Across monthly decisions, its average
target weight in IEF is about 78.86%; this is an average of targets, not a
time-weighted exposure measure. An optimizer focused on small fluctuations
can produce a concentrated portfolio.

The volatility result supports your hypothesis for this sample. It does not
establish statistical significance or guarantee performance in a new period.
GMV also produced much lower growth and a slightly larger maximum drawdown.

These are different measurements:

- **Volatility:** how spread out the daily gains and losses are.
- **Total return:** the overall gain from the beginning to the end.
- **CAGR:** the constant annual growth rate that would give the same ending value.
- **Maximum drawdown:** the largest percentage decline from any previous peak.

A portfolio can decline gradually for a long time, giving it relatively small
daily fluctuations and still a large drawdown. Also inspect the year-by-year
table: GMV was slightly more volatile in 2023, even though its full-period
volatility was lower.

A suitable finding to write is: "In this 2020–2025 backtest, the rolling
long-only minimum-variance strategy reduced annualized daily-return volatility
from 11.39% to 7.12%, but generated lower total return and a slightly larger
maximum drawdown than monthly equal weighting."

## What each file contains

| File | Purpose |
|---|---|
| `Portfolio_Optimization_Walkthrough.ipynb` | Self-contained lesson and executable code, with historical outputs |
| `portfolio_optimization.py` | The same reusable functions plus a terminal interface |
| `test_portfolio_optimization.py` | Offline tests of optimization, accounting, and timing |
| `etf_prices.csv` | Exact adjusted-price input used for the included historical results |
| `requirements.txt` | Dependencies for running the script |
| `historical_outputs/summary.csv` | Full-period comparison; percentages stored as decimal fractions |
| `historical_outputs/annual_comparison.csv` | Volatility and returns separately for each year |
| `historical_outputs/gmv_weights.csv` | Monthly targets and estimation-window dates |
| `historical_outputs/gmv_history.csv` | Daily values, returns, fees, and rebalancing flags |
| `historical_outputs/first_allocation.csv` | The first four optimized weights |
| `historical_outputs/first_covariance_matrix.csv` | Covariance matrix used for the first allocation |
| `historical_outputs/comparison.png` | Portfolio growth, drawdown, and target allocations |
| `historical_outputs/run_metadata.json` | Dates, assumptions, and installed dependency versions |

The tests check an independent analytic optimum, ensure today's/future price
changes cannot affect today's target, verify weights drift between monthly
trades, check compounded portfolio values and fee accounting, and reject bad
inputs. Numerical optimizer errors cause a visible failure rather than a quiet
change of strategy.

This first experiment assumes fractional holdings, adjusted-price reinvestment,
and no taxes or separate execution slippage. Five-basis-point costs are provided
as an additional sensitivity check. The main comparison keeps the original
252-day window and four-fund universe fixed.

## Primary documentation

- Portfolio variance and long-only constraints:
  https://www.cvxgrp.org/cvx_short_course/docs/applications/notebooks/portfolio_optimization.html
- CVXPY quadratic programs:
  https://www.cvxpy.org/examples/basic/quadratic_program.html
- yfinance download parameters, including exclusive end date:
  https://ranaroussi.github.io/yfinance/reference/api/yfinance.download.html
- Adjusted prices and dividends:
  https://ranaroussi.github.io/yfinance/advanced/price_adjustment.html

Fresh downloads can differ slightly if the provider revises historical data.
Use the included CSV to reproduce this exact run.
