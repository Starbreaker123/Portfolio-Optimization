# Portfolio Optimization: Equal Weight vs. Rolling Minimum Variance

I built this project to understand how portfolio optimization works and test whether using recent historical returns to choose an investment mix could reduce its future volatility.

I compare two strategies using the same four ETFs: a monthly rebalanced equal-weight portfolio and a rolling, long-only global minimum-variance (GMV) portfolio. Both accounts start with $100 and run over the same 2020–2025 test period.

The GMV strategy had approximately **37.46% lower annualized volatility**, but it also generated lower returns and experienced a slightly larger maximum drawdown.

## Research question

> Can an allocation chosen using the previous 252 trading days of returns produce lower volatility in the following period than monthly equal weighting?

My hypothesis was that the rolling GMV portfolio would have lower volatility than the equal-weight portfolio. I measure volatility using the sample standard deviation of daily portfolio returns and report the annualized figure as:

$$
\sigma_{\text{annualized}} = \sigma_{\text{daily}}\sqrt{252}.
$$

## Data

I use daily adjusted closing prices for four ETFs:

| ETF | Exposure |
|---|---|
| VTI | U.S. stocks |
| VXUS | International stocks |
| IEF | U.S. Treasury bonds |
| GLD | Gold |

The saved dataset contains **3,290 price observations per fund**, from December 3, 2012 through December 31, 2025. Prices were downloaded from Yahoo Finance using `yfinance` with `auto_adjust=True`.

I convert adjusted prices into daily returns using `prices.pct_change()`. For example, an increase from $100 to $102 becomes a return of `0.02`, or 2%. Adjusted-price returns approximate total returns with reinvestment, so dividends are not added separately.

Although the stored dataset starts in 2012, each GMV decision uses only the most recent **252 earlier daily returns**. The 2020–2025 backtest contains **1,507 measured portfolio returns**.

## Method

### Equal-weight baseline

At each monthly rebalance, I reset the portfolio to 25% in each fund. Between rebalances, the holdings remain invested, and their weights drift as the funds change in value.

### Rolling minimum-variance portfolio

At each monthly decision, I estimate a covariance matrix from the previous 252 daily returns. This captures both the individual funds' fluctuations and how they move together.

I then use CVXPY to solve:

$$
\begin{aligned}
\underset{w}{\text{minimize}} \quad & w^\top\Sigma w \\
\text{subject to} \quad & w_i \geq 0, \\
& \sum_{i=1}^{4} w_i = 1.
\end{aligned}
$$

Here, $w$ contains the portfolio weights and $\Sigma$ is the estimated covariance matrix. The constraints require nonnegative allocations that invest the full account without borrowing. The objective minimizes estimated variance; it does not include a return target.

### Backtest timing

Both accounts begin at the January 2, 2020 close, with their first measured return on January 3. The initial GMV allocation uses 252 returns from January 2 through December 31, 2019.

For subsequent months, I rebalance at the first available trading close:

1. Apply that day's returns to the existing holdings.
2. Calculate the target allocation using only returns dated before the trading date.
3. Rebalance at the close and deduct trading fees if enabled.
4. Apply the new holdings to returns starting the next trading day.

This timing keeps future returns out of the allocation decision. The output records each estimation window's dates so the timing can be checked.

## Results

The following results use the included price snapshot and zero trading fees, from January 2, 2020 through December 31, 2025.

| Metric | Equal weight | Rolling GMV |
|---|---:|---:|
| Annualized volatility | 11.39% | 7.12% |
| Total return | 83.34% | 13.50% |
| Compound annual growth rate (CAGR) | 10.64% | 2.13% |
| Maximum drawdown | -20.44% | -21.51% |
| Ending value of $100 | $183.34 | $113.50 |

![Portfolio growth, drawdowns, and monthly GMV target allocations](historical_outputs/comparison.png)

The results support my volatility hypothesis for this sample. However, the lower volatility came with substantially lower growth and did not produce a smaller maximum drawdown. A portfolio can experience small daily fluctuations while declining gradually over a long period.

The GMV portfolio also allocated heavily to IEF: its average monthly target weight was approximately **78.86%**. This is an average of target weights, rather than a time-weighted exposure measure. An IEF-only benchmark would help assess how much of the volatility reduction came from the large bond allocation.

The result was not uniform across years. GMV was slightly more volatile in 2023, even though it had lower volatility over the full test period. The year-by-year comparison is available in `historical_outputs/annual_comparison.csv`.

## Run the project

### Python script

Use Python 3.10 or later. From the repository's root directory:

```bash
python -m pip install -r requirements.txt
python portfolio_optimization.py --csv etf_prices.csv
```

Use the included CSV to reproduce the saved experiment. To download prices again:

```bash
python portfolio_optimization.py
```

Fresh downloads can differ slightly if the provider revises historical prices. The script saves comparison tables, monthly weights, daily account values, a figure, and run metadata. The default output directory is `outputs/`.

### Google Colab

1. Open [Google Colab](https://colab.research.google.com/) and upload `Portfolio_Optimization_Walkthrough.ipynb`.
2. Upload `etf_prices.csv` through the Files panel to use the saved dataset. Without it, the notebook downloads prices.
3. Select **Runtime → Run all**.

The notebook is self-contained and includes explanations of the calculations and backtest. It does not require importing the Python script.

### Simulated-data demo

To try the workflow without downloading market data:

```bash
python portfolio_optimization.py --demo
```

In the notebook, set `USE_DEMO = True`. This mode uses invented prices and labels its outputs as simulated data. It is separate from the historical results reported above.

### Trading-cost sensitivity

I also included an optional fee assumption of five basis points, or 0.05%, per dollar bought or sold:

```bash
python portfolio_optimization.py --csv etf_prices.csv --cost-bps 5 --output outputs_5bps
```

Both purchases and sales incur this illustrative fee, and costs are paid from the portfolio. Initial purchase and final liquidation fees are excluded for both strategies. The optimizer's objective remains minimum variance; it does not include a trading-cost penalty.

## Validation

Run the offline checks with:

```bash
python -m unittest -v test_portfolio_optimization.py
```

The tests cover a known analytical minimum-variance solution, valid portfolio weights, the use of earlier observations, monthly weight drift, portfolio compounding, transaction-cost accounting, and invalid inputs. They also check that changing current or future prices cannot affect an allocation chosen using earlier returns.

## Repository contents

| File or directory | Purpose |
|---|---|
| `Portfolio_Optimization_Walkthrough.ipynb` | Self-contained notebook with explanations, executable code, and saved outputs |
| `portfolio_optimization.py` | Data loading, optimization, backtesting, reporting, and command-line interface |
| `test_portfolio_optimization.py` | Offline correctness checks |
| `requirements.txt` | Python dependencies |
| `etf_prices.csv` | Adjusted-price snapshot used for the historical results |
| `historical_outputs/` | Saved results, allocations, estimation windows, covariance matrix, figure, and run metadata |

## Limitations and next steps

This experiment uses four selected ETFs and one historical test period. The results are descriptive; I have not performed a formal statistical significance test or established that the strategy will perform similarly in a new period.

The simulation assumes fractional holdings and reinvestment represented by adjusted prices. The main results exclude trading fees, taxes, and separate execution slippage. The optional fee run provides one cost sensitivity check.

My next steps are to add an IEF-only benchmark, examine sensitivity to the estimation-window length, and evaluate the strategy on a separate period without choosing settings based on that period's results.

## References

- [Portfolio variance and long-only constraints — CVX Short Course](https://www.cvxgrp.org/cvx_short_course/docs/applications/notebooks/portfolio_optimization.html)
- [Quadratic programs — CVXPY](https://www.cvxpy.org/examples/basic/quadratic_program.html)
- [Download parameters — yfinance](https://ranaroussi.github.io/yfinance/reference/api/yfinance.download.html)
- [Price adjustments — yfinance](https://ranaroussi.github.io/yfinance/advanced/price_adjustment.html)
