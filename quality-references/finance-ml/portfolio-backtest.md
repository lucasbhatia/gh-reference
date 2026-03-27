# Portfolio Optimization & Backtesting

> Reference this file when building: backtesting engines, portfolio optimizers, strategy evaluation, parameter sweeps, performance analytics.

---

## Top Pick: Start Here

**[polakowo/vectorbt](https://github.com/polakowo/vectorbt)** (7k stars) — Vectorized backtesting that's 100-1000x faster than event-driven. Best for parameter sweeps.

**[skfolio/skfolio](https://github.com/skfolio/skfolio)** (1.9k stars) — Portfolio optimization with sklearn API. Best for portfolio construction.

---

## Repos

### [polakowo/vectorbt](https://github.com/polakowo/vectorbt)
**Stars**: ~7,000 | **Stack**: Python, NumPy, Numba, Pandas, Plotly

**What to replicate:**
- **Vectorized computation** — array ops instead of bar-by-bar loops. NumPy + Numba JIT = orders of magnitude faster
- **Lego-brick modules** — data, indicators, signals, portfolio each independent and composable
- **Plotly dashboards** — drawdown analysis, trade markers, parameter heatmaps, equity curves in Jupyter
- **Parameter space exploration** — run thousands of strategy variants in one call, visualize as heatmaps
- **Numba-accelerated indicators** — `@njit` decorators for near-C speed in Python

**Inline pattern — Vectorized backtesting:**
```python
import numpy as np
import pandas as pd
from numba import njit

@njit
def vectorized_ma_crossover(close: np.ndarray, fast: int, slow: int) -> np.ndarray:
    """Vectorized moving average crossover — runs at C speed via Numba."""
    n = len(close)
    signals = np.zeros(n)

    fast_ma = np.empty(n)
    slow_ma = np.empty(n)

    # Compute moving averages
    for i in range(n):
        if i >= fast - 1:
            fast_ma[i] = close[i-fast+1:i+1].mean()
        if i >= slow - 1:
            slow_ma[i] = close[i-slow+1:i+1].mean()

    # Generate signals
    for i in range(slow, n):
        if fast_ma[i] > slow_ma[i] and fast_ma[i-1] <= slow_ma[i-1]:
            signals[i] = 1   # buy
        elif fast_ma[i] < slow_ma[i] and fast_ma[i-1] >= slow_ma[i-1]:
            signals[i] = -1  # sell

    return signals


def parameter_sweep(close: pd.Series, fast_range: range, slow_range: range):
    """Sweep all parameter combinations, return Sharpe ratio heatmap."""
    results = np.empty((len(fast_range), len(slow_range)))

    for i, fast in enumerate(fast_range):
        for j, slow in enumerate(slow_range):
            if fast >= slow:
                results[i, j] = np.nan
                continue
            signals = vectorized_ma_crossover(close.values, fast, slow)
            returns = close.pct_change().values * np.sign(signals)
            sharpe = returns.mean() / returns.std() * np.sqrt(252)
            results[i, j] = sharpe

    return pd.DataFrame(results, index=list(fast_range), columns=list(slow_range))
```

**Inline pattern — Plotly heatmap for parameter sweep:**
```python
import plotly.express as px

def plot_parameter_heatmap(results_df: pd.DataFrame, title: str = "Sharpe Ratio Heatmap"):
    fig = px.imshow(
        results_df,
        labels=dict(x="Slow MA Period", y="Fast MA Period", color="Sharpe Ratio"),
        title=title,
        color_continuous_scale="RdYlGn",
        aspect="auto",
    )
    fig.update_layout(
        template="plotly_dark",  # matches dark mode UIs
        font=dict(size=12),
        margin=dict(l=60, r=20, t=60, b=60),
    )
    return fig
```

---

### [skfolio/skfolio](https://github.com/skfolio/skfolio) *(Hidden Gem)*
**Stars**: ~1,900 | **Stack**: Python, scikit-learn, CVXPY, Plotly

**Go to these files:**
- `src/skfolio/optimization/` — Mean-Variance, HRP, Risk Parity, CVaR optimizers
- `src/skfolio/model_selection/` — WalkForwardCV, CombinatorialPurgedCV
- `src/skfolio/moments/` — Covariance estimators
- `src/skfolio/prior/` — Black-Litterman, Factor Models

**What to replicate:**
- All optimizers use sklearn `fit()`/`predict()` — works with `Pipeline`, `GridSearchCV`
- Walk-forward cross-validation that prevents look-ahead bias
- Hierarchical Risk Parity for robust portfolio construction
- Composable pipeline: prior estimation → moment estimation → optimization

**Inline pattern — Portfolio optimization pipeline:**
```python
from skfolio import Pipeline
from skfolio.optimization import MeanRisk, HierarchicalRiskParity
from skfolio.moments import LedoitWolf
from skfolio.prior import EmpiricalPrior
from skfolio.model_selection import WalkForward
from sklearn.model_selection import cross_val_score

# Simple mean-variance with robust covariance
model = MeanRisk(
    prior_estimator=EmpiricalPrior(
        covariance_estimator=LedoitWolf()  # shrinkage for stability
    ),
    risk_measure="CVaR",  # Conditional Value at Risk
    objective_function="ratio",  # maximize return/risk
)

# Walk-forward validation
cv = WalkForward(train_size=252*2, test_size=63)  # 2yr train, 3mo test
scores = cross_val_score(model, returns, cv=cv, scoring="sharpe_ratio")

# Or use HRP (no covariance inversion needed — more stable):
hrp = HierarchicalRiskParity()
hrp.fit(returns)
print(hrp.weights_)
```

---

### [je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading)
**Stars**: ~9,500 | **Stack**: Python, Jupyter, Matplotlib, Pandas

**Go to these files:**
- Individual strategy notebooks — each is self-contained with data, signals, backtest, visualization
- Research projects — "Oil Money", "Smart Farmers", "Wisdom of Crowds"

**What to replicate:**
- **Self-contained notebooks** — `main()` function pattern, directly integrable
- **Publication-ready charts** — position overlays, indicator plots, sensitivity heatmaps, P&L curves
- **Progressive complexity** — MACD → pair trading → Monte Carlo → graph-theory optimization
- **Mathematical documentation** — each strategy has README with formulas and references

**Inline pattern — Backtest visualization:**
```python
import matplotlib.pyplot as plt
import matplotlib.dates as mdates

def plot_strategy_results(dates, prices, signals, equity):
    fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(14, 8), gridspec_kw={"height_ratios": [2, 1]})

    # Price + signals
    ax1.plot(dates, prices, color="#6366f1", linewidth=1.2, label="Price")
    buy_mask = signals == 1
    sell_mask = signals == -1
    ax1.scatter(dates[buy_mask], prices[buy_mask], marker="^", color="#22c55e", s=80, zorder=5, label="Buy")
    ax1.scatter(dates[sell_mask], prices[sell_mask], marker="v", color="#ef4444", s=80, zorder=5, label="Sell")
    ax1.set_ylabel("Price")
    ax1.legend(loc="upper left")
    ax1.grid(True, alpha=0.3)

    # Equity curve
    ax2.fill_between(dates, equity, alpha=0.3, color="#6366f1")
    ax2.plot(dates, equity, color="#6366f1", linewidth=1.2)
    ax2.set_ylabel("Portfolio Value")
    ax2.grid(True, alpha=0.3)

    ax1.xaxis.set_major_formatter(mdates.DateFormatter("%Y-%m"))
    plt.tight_layout()
    return fig
```
