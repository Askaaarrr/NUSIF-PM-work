# NUSIF portfolio management notebooks

Notebooks I built for the Nazarbayev University Student Investment Fund (NUSIF), first as Portfolio Manager and
now as President, to size positions, measure risk and check the portfolio against mean-variance theory.

| Notebook | What it does |
|---|---|
| `portfolio_analytics_v2.ipynb` | Full toolkit for a list of holdings: returns, shrinkage covariance, Euler risk contributions, weight optimization, efficient frontier and CML, historical and parametric VaR / CVaR, Fama-French 3-factor regression, Black-Scholes pricing. Opens in Colab. |
| `nusif_positions_kkt.ipynb` | Applies the Lagrange / KKT results to the fund's live long-only positions: Euler decomposition of current risk, long-only frontier, GMV and max-Sharpe portfolios, and the KKT multipliers that show what each constraint costs. |
| `portfolio_lagrange_kkt.ipynb` | Teaching notebook that follows Elton, Gruber, Brown and Goetzmann: two-asset curves, GMV with one constraint, the frontier with two, the tangency portfolio, no-short-sale QP with Kuhn-Tucker conditions and Lintner's short-sale definition. Illustrative inputs. |
| `portfolio_lagrange_kkt_jpm_cma.ipynb` | Same notebook run on forward-looking inputs from J.P. Morgan's 2026 Long-Term Capital Market Assumptions instead of illustrative numbers. |

## Run

```
pip install numpy pandas scipy matplotlib yfinance statsmodels pandas-datareader
jupyter notebook
```

Prices come from Yahoo Finance and factors from the Ken French Data Library at run time.

Related: [pairs-trading-ou](https://github.com/Askaaarrr/pairs-trading-ou) (cointegration and OU pairs trading),
[Scripts-for-NUSIF](https://github.com/Askaaarrr/Scripts-for-NUSIF) (command-line versions of these tools).
