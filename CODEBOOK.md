# Data and methods codebook

## Input datasets

Every file below is in `data/` and has 86 monthly rows dated February 2019 through March 2026. The historical CSV exports are attributed to [Investing.com](https://www.investing.com/) in the supplied project README.

| File | Series | Role |
| --- | --- | --- |
| `BRTI Historical Data.csv` | Bharti Airtel (BHARTIARTL) | Telecom stock |
| `EICH Historical Data.csv` | Eicher Motors (EICHERMOT) | Automobile stock |
| `HDBK Historical Data.csv` | HDFC Bank (HDFCBANK) | Banking stock |
| `HLL Historical Data.csv` | Hindustan Unilever (HINDUNILVR) | Consumer staples stock |
| `LART Historical Data.csv` | Larsen & Toubro (LT) | Engineering and infrastructure stock |
| `RELI Historical Data.csv` | Reliance Industries (RELIANCE) | Energy and conglomerate stock |
| `SUN Historical Data.csv` | Sun Pharmaceutical Industries (SUNPHARMA) | Pharmaceuticals stock |
| `TISC Historical Data.csv` | Tata Steel (TATASTEEL) | Metals stock |
| `TITN Historical Data.csv` | Titan Company (TITAN) | Consumer discretionary stock |
| `Nifty 50 Historical Data.csv` | Nifty 50 index | Supplementary market benchmark in notebook 6 |

| Raw field | Meaning and format |
| --- | --- |
| `Date` | Monthly observation label, written as `DD-MM-YYYY` with day 01. |
| `Price` | Reported period price in INR for equities and index points for Nifty 50. Commas denote thousands. |
| `Open`, `High`, `Low` | Reported opening, high, and low levels in the same units as `Price`. |
| `Vol.` | Provider-reported volume as text, potentially abbreviated with K, M, or B. |
| `Change %` | Provider-reported percentage change as text. The project recomputes returns from `Price`. |

Notebook 0 uses `Date` and `Price`, parses stock dates day-first, merges on date, sorts ascending, forward-fills up to two consecutive missing values, and drops rows that still have a missing price. The supplied equity panel contains 86 dates. A one-month difference yields 85 returns. Notebook 6 parses Nifty dates using pandas defaults. In the archived run they become January days within each year, so the seven matched January dates from 2020 through 2026 pair equity observations with incorrectly ordered benchmark observations. The raw Nifty file contains the full 86 rows.

## Analysis files

Unless a field explicitly uses percentage points, returns, weights, drawdowns and volatility are stored as fractions (0.10 means 10%). A derived `Date` is an ISO date in ascending order. An unnamed first column in a matrix or stock statistics file contains the row ticker.

| File in `analysis/` | Row and field definitions |
| --- | --- |
| `india_equity_prices.csv` | One month per row. `Date` and one INR price column per ticker. |
| `india_equity_returns.csv` | One month per row. Each ticker value is the simple return, current price divided by previous price minus one. |
| `india_equity_log_returns.csv` | One month per row. Each ticker value is the natural logarithm of the current-to-previous price ratio. |
| `india_covariance_matrix.csv` | Stock-by-stock sample covariance of monthly simple returns in squared fractional-return units. Diagonal entries are variances. The corresponding PNG displays values multiplied by 100. |
| `india_correlation_matrix.csv` | Stock-by-stock Pearson correlation of monthly simple returns, dimensionless on [−1, 1]. |
| `asset_summary_statistics.csv` | One stock per row. `Mean_Monthly` and `Std_Monthly` are the sample mean and standard deviation. `Mean_Annual`, `Std_Annual`, and `Sharpe_Annual` use the annualization below. `Skewness` and `Kurtosis` are pandas sample skewness and excess kurtosis. `Min_Monthly` and `Max_Monthly` are observed extremes. |
| `portfolio_weights.csv` | One `Asset` per row. `Equal_Weight`, `MaxSharpe_Weight`, and `MinVar_Weight` hold the three strategy weights as fractions. |
| `portfolio_construction_percent.csv` | The weight table expressed in percentage points, rounded to two decimals. Columns are `Asset`, `Equal Weight (%)`, `Max Sharpe (%)`, and `Min Variance (%)`. |
| `portfolio_summary.csv` | One `Portfolio` per row. `Monthly_Return`, `Monthly_Vol` and `Monthly_Sharpe` are its estimated monthly mean return, volatility and Sharpe. `Annual_Return`, `Annual_Vol` and `Annual_Sharpe` are their annualized versions. |
| `portfolio_simulations.csv` | One random long-only weight draw per row (20,000 rows). `Return`, `Volatility`, and `Sharpe` are monthly metrics. `Annual_Return`, `Annual_Vol`, and `Annual_Sharpe` are annualized. |
| `efficient_frontier.csv` | One successful optimization per target return. `Return` is the monthly target, `Volatility` the minimum monthly volatility at that target, and `Sharpe` the resulting monthly ratio. The target grid includes the lower branch of the minimum-volatility curve. |
| `portfolio_metrics.csv` | One `Portfolio` per row, using 85 equity returns. Includes return and volatility fields as above, `Sharpe_Monthly`, `Sharpe_Annual`, `Sortino_Monthly`, `Max_Drawdown`, `Calmar`, `Beta_Proxy`, `Jensen_Alpha_Mo`, and `Treynor_Monthly`. The benchmark for the last three is the equal-weight portfolio of the same nine stocks. |
| `risk_adjusted_metrics.csv` | One `Portfolio` per row, calculated on the seven exact date matches described above. Same metric names as the full-sample file, with `Beta_Nifty` in place of `Beta_Proxy`. `Nifty_Monthly_Ret` and `Nifty_Annual_Ret` are the benchmark return mean and its annualization. |

## Calculation conventions

- Portfolio monthly return is the weighted sum of stock returns. Variance is the quadratic form of the weights and the covariance matrix. Maximum Sharpe maximizes monthly excess return per unit of volatility, and Minimum Variance minimizes variance. Both use SLSQP with nonnegative weights summing to one.
- Annualized mean return is `(1 + monthly mean)^12 − 1`. Annualized volatility and annualized Sharpe multiply the monthly values by `sqrt(12)`. Monthly Sharpe subtracts the assumed monthly risk-free rate `0.065 / 12` before dividing by standard deviation.
- Monthly Sortino divides mean excess return by the root mean square of the negative excess-return observations. Maximum drawdown is the most negative fall from a running peak of compounded monthly wealth. Calmar divides annualized mean return by the magnitude of maximum drawdown.
- Beta is sample covariance with the benchmark divided by the benchmark sample variance. Monthly Jensen alpha is the portfolio mean minus the CAPM-implied monthly return. Monthly Treynor divides monthly mean excess return by beta. Sharpe, Sortino, Calmar, and beta are dimensionless.
