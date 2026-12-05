# Portfolio Optimization and Risk-Adjusted Performance in the Indian Equity Market

CISC7204 Data Visualization · Class M · Team 04 · Final project archive

How did long-only mean–variance optimization compare with equal weighting for a fixed universe of nine Indian equities? The project compares Equal Weight, Maximum Sharpe, and Minimum Variance on 85 monthly stock returns from March 2019 through March 2026. Weights are estimated and evaluated on the same sample.

## What is included

| Location | Contents |
| --- | --- |
| [data/](data/) | All 10 historical CSVs supplied with the project, one for each of the nine stocks and one for the Nifty 50. Each file contains 86 monthly price observations from February 2019 through March 2026. |
| [notebooks/](notebooks/) | Eight notebooks covering data preparation, portfolio construction, simulation, evaluation, visualization, and benchmark comparison. The [visualization notebook](notebooks/5_viz.ipynb) explains all 13 figures in Markdown using the assignment’s Alberto Cairo criteria. |
| [analysis/](analysis/) | 13 generated CSVs, including returns, optimization results, and performance tables. |
| [charts/](charts/) | 13 PNGs from the completed handoff run. |
| [CODEBOOK.md](CODEBOOK.md) | Input inventory, raw and derived field definitions, units, and benchmark notes. |
| [utils.py](utils.py) and [requirements.txt](requirements.txt) | Original shared Python functions and the reproducible environment specification. |

The original README credits an earlier PGDM finance project and identifies the upstream [portfolio-data-analysis repository](https://github.com/aam-007/portfolio-data-analysis) and [Investing.com](https://www.investing.com/) historical exports. The team handoff supplies the executable notebooks and result snapshot used here. Figures and numerical findings below refer to that snapshot.

## Install and test-run

Extract the archive. Open a terminal in the folder containing this README. Use Python 3.10 and create a virtual environment.

```text
python -m venv .venv
```

Activate it in PowerShell with `.\.venv\Scripts\Activate.ps1`, or in a macOS/Linux shell with `source .venv/bin/activate`. Then install the packages and launch JupyterLab from the project root.

```text
python -m pip install -r requirements.txt
python -m jupyterlab
```

In JupyterLab, open each notebook directly from the `notebooks/` directory. Use the virtual environment’s Python 3 kernel. Run all cells in each notebook before moving on to the next. The kernel working directory for each notebook should be `notebooks/` because the existing code uses paths such as `../data` and `../analysis`.

| Order | Notebook | Expected output |
| --- | --- | --- |
| 0 | `0_data_aggregator.ipynb` | 86 months × 9 stocks in `india_equity_prices.csv` |
| 1 | `1_returns_generator.ipynb` | 85 monthly returns, log returns, covariance, correlation, and stock statistics |
| 2 | `2_portfolio_construction.ipynb` | Three long-only weight vectors and their risk–return summary |
| 3 | `3_efficient_frontier.ipynb` | 20,000 simulated portfolios and the minimum-volatility curve |
| 4 | `4_performance_metrics.ipynb` | Full-sample metrics for all three portfolios |
| 5 | `5_viz.ipynb` | 13 figures in `charts/` and Markdown interpretation |
| 6 | `6_risk_adjusted_metrics.ipynb` | Nifty 50 benchmark diagnostic |
| 7 | `7_portfolio_weights.ipynb` | Percentage allocations and the final export of the allocation chart |

The run writes over the supplied CSV and PNG outputs. Use a second extracted copy to keep the supplied snapshot for comparison. The notebook code was test-run sequentially in IPython with Python 3.10.21 and the pinned analysis packages. It regenerated all 13 charts and reproduced the 13 supplied analysis tables within numerical tolerance. A useful completion check is an 86 × 9 price matrix, an 85 × 9 return matrix, 20,000 simulation rows, three portfolio rows, and 13 PNGs.

## Results at a glance

| Portfolio | Annualized mean return | Annualized volatility | Annualized Sharpe | Maximum drawdown |
| --- | ---: | ---: | ---: | ---: |
| Equal Weight | 21.81% | 16.88% | 0.793 | −23.66% |
| Maximum Sharpe | 30.60% | 17.93% | 1.143 | −17.39% |
| Minimum Variance | 15.85% | 13.90% | 0.597 | −15.32% |

The [Sharpe comparison](charts/sharpe_comparison.png) shows that Maximum Sharpe led on risk-adjusted return. The [allocation chart](charts/portfolio_weights.png) shows that it placed 55.97% in Bharti Airtel (BRTI). Minimum Variance had the lowest volatility and shallowest observed drawdown, along with the lowest annualized mean return. The [cumulative-return chart](charts/portfolio_cumulative_returns.png) shows the historical paths.

The code assumes long-only weights summing to one and a 6.5% annual risk-free rate. Annualized mean return compounds the average monthly return and is distinct from realized compound annual growth. The fixed portfolio weights were fitted and evaluated in sample. Transaction costs, taxes, and trading frictions are omitted. Notebook 6 uses default parsing for the day-first Nifty dates, which interprets month numbers as days in the supplied run. Its seven shared dates yield a benchmark diagnostic with misaligned return periods. The full-sample comparison uses notebook 4 and an equal-weight proxy for its market-relative statistics.
