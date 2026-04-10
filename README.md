# Statistical Arbitrage / Mean Reversion — NSE India

A fully systematic pairs trading strategy built on Indian equity markets (NSE), with strict train/test separation, zero lookahead bias, and realistic transaction cost modeling.

---

## Results

| Metric | In-Sample (Train) | Out-of-Sample (Test) |
|---|---|---|
| Total Return | +32.69% | +16.16% |
| Annualised Return | +6.92% | +8.52% |
| Annualised Vol | 2.88% | 2.81% |
| Sharpe Ratio | 2.40 | **3.03** |
| Max Drawdown | -1.78% | -1.52% |

- **Train period:** January 2019 – March 2023
- **Test period:** March 2023 – January 2025
- **Universe:** ~60 NSE large-cap stocks across Banking, IT, Energy, Consumer, and Auto sectors

---

## Strategy Overview

### 1. Pair Selection (Train Data Only)
Pairs are selected entirely on in-sample data to prevent selection bias leaking into the test period. Four filters are applied in sequence:

- Pearson correlation ≥ 0.70
- Engle-Granger cointegration p-value < 0.05
- Ornstein-Uhlenbeck half-life between 3 and 20 days
- ADF test p-value < 0.05

13 pairs passed all filters, including classic cointegrated pairs such as INFY–TCS, HCLTECH–TCS, and LTIM–TCS.

### 2. Hedge Ratio — Kalman Filter (Lookahead-Free)
A time-varying hedge ratio is estimated using a Kalman filter with a strict train/test split:
- **Train phase:** Kalman is fit only on training data
- **Test phase:** Online forward propagation from the final train state, one step at a time — no future prices ever enter the estimate

### 3. Regime Filter — India VIX
Positions are forced flat on any day where India VIX exceeds 25. This prevents the strategy from trading during high-volatility dislocations where mean reversion assumptions break down.

### 4. Signal Generation
A rolling z-score (60-day lookback) is computed on the spread:
- **Entry:** |z| > 2.0
- **Exit:** z crosses back through 0 (full mean reversion)
- **Stop-loss:** |z| > 4.0

### 5. Return Calculation
Spread returns are computed directly as `spread.diff()` where `spread = p1 - hedge * p2`. Strategy returns apply a one-bar lag on positions (`pos.shift(1)`) to ensure no same-bar execution.

### 6. Position Sizing — Volatility Scaling
Each pair targets 10% annualised volatility using a 30-day rolling volatility estimate, scaled and clipped to the range [0.2×, 3.0×].

### 7. Transaction Costs
A cost of 0.15% per side is applied on every position change, covering STT, brokerage, and impact costs on NSE.

### 8. Portfolio Construction — Risk Parity
Pair returns are combined using inverse-volatility weighting (risk parity), rebalanced daily using a 30-day rolling volatility estimate with a one-day lag to prevent lookahead.

---

## Project Structure

```
stat_arb_india_v4.ipynb   # Main notebook — full pipeline end to end
README.md                 # This file
```

---

## Dependencies

```
yfinance
numpy
pandas
statsmodels
pykalman
scikit-learn
matplotlib
```

Install with:
```bash
pip install yfinance numpy pandas statsmodels pykalman scikit-learn matplotlib
```

---

## Key Design Decisions

**Why Kalman instead of OLS hedge?**
OLS hedge ratios are static. The relationship between two stocks drifts over time (e.g. INFY vs TCS as their revenue mix evolves). A Kalman filter adapts online while remaining strictly causal.

**Why exit at z=0 instead of a fixed target?**
Exiting at full mean reversion maximises profit per trade and minimises turnover, which is important given NSE transaction costs.

**Why risk parity instead of equal weight?**
Some pairs have significantly higher spread volatility than others. Equal weighting would let the noisiest pairs dominate. Risk parity equalises each pair's contribution to portfolio vol.

---

## Limitations & Future Work

- Cointegration relationships can break down structurally (e.g. HDFC–HDFCBANK post-merger)
- Strategy is long/short the spread — requires ability to short NSE stocks (F&O or SLB)
- No execution model beyond flat per-trade cost; market impact not modelled
- Potential extensions: sector-neutral constraints, higher frequency data, reinforcement learning for dynamic entry/exit thresholds
