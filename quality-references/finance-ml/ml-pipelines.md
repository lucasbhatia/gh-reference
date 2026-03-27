# ML Pipelines & Model Training

> Reference this file when building: ML training pipelines, model benchmarking, experiment management, feature engineering, sklearn-compatible libraries.

---

## Top Pick: Start Here

**[microsoft/qlib](https://github.com/microsoft/qlib)** (39.4k stars) — The most comprehensive open-source quant ML platform. End-to-end from data to execution.

For sklearn-compatible API design: **[skfolio/skfolio](https://github.com/skfolio/skfolio)** (1.9k stars)

---

## Repos

### [microsoft/qlib](https://github.com/microsoft/qlib)
**Stars**: ~39,400 | **Stack**: Python, PyTorch, LightGBM, scikit-learn, NumPy, Pandas

**Go to these files:**
- `examples/benchmarks/` — YAML configs for LightGBM, XGBoost, Linear, Transformer, GNN all benchmarked on same data
- `qlib/data/` — Point-in-Time database preventing look-ahead bias
- `qlib/contrib/data/handler.py` — Alpha factor expression engine
- `qlib/` root — Modular architecture where each component works standalone

**What to replicate:**
- **Config-driven experiments** — YAML config defines data, model, strategy. Change one line to swap models.
- **Rolling walk-forward training** — never train on future data, retrain periodically
- **Modular pipeline** — data, model, strategy, executor each independent and swappable
- **Model zoo** — same interface for LightGBM, XGBoost, Linear, Transformer, GNN
- **Reproducible benchmarks** — all models evaluated on identical data splits

**Inline pattern — Config-driven experiment:**
```yaml
# examples/benchmarks/LightGBM/workflow_config_lightgbm_Alpha158.yaml
# Change model section to swap between LightGBM, XGBoost, etc.
qlib_init:
  provider_uri: ~/.qlib/qlib_data/cn_data
  region: cn

market: &market csi300
benchmark: &benchmark SH000300

data_handler_config: &data_handler_config
  start_time: 2008-01-01
  end_time: 2020-08-01
  fit_start_time: 2008-01-01
  fit_end_time: 2014-12-31
  instruments: *market
  infer_processors:
    - class: RobustZScoreNorm
    - class: Fillna

task:
  model:
    class: LGBModel  # swap to XGBModel, LinearModel, etc.
    kwargs:
      loss: mse
      num_leaves: 128
  dataset:
    class: DatasetH
    kwargs:
      handler:
        class: Alpha158
        kwargs: *data_handler_config
      segments:
        train: [2008-01-01, 2014-12-31]
        valid: [2015-01-01, 2016-12-31]
        test: [2017-01-01, 2020-08-01]
```

**Inline pattern — Walk-forward training:**
```python
# Never do random train/test split on time-series
# Always use rolling windows:

from qlib.workflow import R

# Walk-forward: train on 3 years, predict next quarter, roll forward
segments = []
for year in range(2015, 2024):
    segments.append({
        "train": (f"{year-3}-01-01", f"{year-1}-12-31"),
        "valid": (f"{year}-01-01", f"{year}-03-31"),
        "test":  (f"{year}-04-01", f"{year}-06-30"),
    })

# Or use skfolio's WalkForward:
from skfolio.model_selection import WalkForward
cv = WalkForward(train_size=252*3, test_size=63)  # 3yr train, 3mo test
```

---

### [skfolio/skfolio](https://github.com/skfolio/skfolio) *(Hidden Gem)*
**Stars**: ~1,900 | **Stack**: Python, scikit-learn, CVXPY, Plotly, NumPy, Pandas

**Go to these files:**
- `src/skfolio/optimization/` — All optimizers implement sklearn `BaseEstimator` + `TransformerMixin`
- `src/skfolio/model_selection/` — `WalkForwardCV`, `CombinatorialPurgedCV` (time-series safe)
- `src/skfolio/moments/` — Covariance estimation (Ledoit-Wolf, Gerber, denoising)
- `src/skfolio/prior/` — Black-Litterman, Factor Models, Entropy Pooling
- `src/skfolio/distribution/` — Copula-based distribution modeling
- `tests/` — 100% coverage, edge cases for financial optimization

**What to replicate:**
- **sklearn API for everything** — `fit()`, `predict()`, `GridSearchCV`, `Pipeline` work on portfolios
- **Time-series cross-validation** — `WalkForwardCV` and `CombinatorialPurgedCV` prevent data leakage
- **Composable estimation** — priors, moments, optimization as pluggable pipeline steps
- **Robust covariance** — shrinkage estimators for ill-conditioned financial covariance matrices

**Inline pattern — sklearn-compatible interface:**
```python
from sklearn.base import BaseEstimator, TransformerMixin
import numpy as np

class MeanVarianceOptimizer(BaseEstimator):
    """Follows sklearn API — works with GridSearchCV, Pipeline, etc."""

    def __init__(self, risk_aversion: float = 1.0):
        self.risk_aversion = risk_aversion

    def fit(self, X: np.ndarray, y=None):
        """X is returns matrix (n_observations, n_assets)"""
        self.mean_ = X.mean(axis=0)
        self.cov_ = np.cov(X.T)
        # Solve optimization
        inv_cov = np.linalg.inv(self.cov_)
        self.weights_ = inv_cov @ self.mean_ / self.risk_aversion
        self.weights_ /= self.weights_.sum()  # normalize
        return self

    def predict(self, X: np.ndarray):
        """Return portfolio returns"""
        return X @ self.weights_

# Use with sklearn tools:
from sklearn.model_selection import cross_val_score
from skfolio.model_selection import WalkForward

cv = WalkForward(train_size=252, test_size=63)
scores = cross_val_score(MeanVarianceOptimizer(), returns, cv=cv)
```

**Inline pattern — Preventing time-series data leakage:**
```python
# WRONG — random split leaks future data into training:
from sklearn.model_selection import train_test_split
X_train, X_test = train_test_split(X, test_size=0.2)  # DO NOT DO THIS

# RIGHT — walk-forward respects time ordering:
from skfolio.model_selection import WalkForward
cv = WalkForward(train_size=252, test_size=63)  # 1yr train, 3mo test

# RIGHT — combinatorial purged prevents data contamination:
from skfolio.model_selection import CombinatorialPurgedCV
cv = CombinatorialPurgedCV(n_folds=10, n_test_folds=2, purge_threshold=5)
```

---

## Quick Pattern: ML Experiment Structure

```
ml-project/
  configs/
    lightgbm.yaml
    xgboost.yaml
    ensemble.yaml
  data/
    raw/
    processed/
    features/
  models/
    base.py          # BaseModel with fit/predict interface
    lightgbm.py
    xgboost.py
    ensemble.py
  evaluation/
    metrics.py        # Sharpe, drawdown, returns
    backtest.py       # Walk-forward backtesting
    visualization.py  # Plotly charts
  notebooks/
    01_exploration.ipynb
    02_feature_engineering.ipynb
    03_model_comparison.ipynb
  run_experiment.py   # Load config → train → evaluate → visualize
```
