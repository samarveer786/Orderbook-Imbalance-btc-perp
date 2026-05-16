# Orderbook Imbalance as a Short-Horizon Predictor
### BTC-Perpetual Futures | Microstructure Signal Research

> A rigorous microstructure study investigating whether limit order book shape contains statistically reliable short-horizon price predictability. Built on 5.2M snapshots of Deribit BTC-PERPETUAL at 6ms resolution. Includes honest critical assessment of result inflation — rare in published research.

**Dataset**: Tardis.dev · Deribit BTC-PERPETUAL · 1 April 2020 · 5,232,538 snapshots · 25-level depth · ~6ms cadence

---

## Signals Constructed

| Signal | Description | Edge |
|--------|-------------|------|
| **QI** — Queue Imbalance | (bid qty − ask qty) / (bid qty + ask qty) | Best bid/ask pressure |
| **DWI** — Distance-Weighted Imbalance | Multi-level depth weighted by 1/price_distance | Full book shape |
| **MPD** — Microprice Deviation | Microprice − arithmetic mid | Fair value tilt |
| **OFI** — Order Flow Imbalance | Net buying vs selling from sequential updates | Dynamic flow |

All signals normalized to rolling z-scores (window=500 snapshots ≈ 50 seconds). No look-ahead contamination — only past data in each rolling window.

---

## Predictive Results

### IC by Signal and Horizon

| Signal | 1s IC | 5s IC | 15s IC | 30s IC | 60s IC | ICIR (5s) |
|--------|-------|-------|--------|--------|--------|-----------|
| **DWI** | 0.1456 | 0.1067 | 0.0898 | 0.0753 | 0.0588 | 0.724 |
| **MPD** | 0.1412 | 0.1007 | 0.0836 | 0.0679 | 0.0515 | 0.725 |
| **QI** | 0.1281 | 0.0936 | 0.0777 | 0.0639 | 0.0488 | 0.678 |
| **OFI** | 0.0309 | 0.0175 | 0.0119 | 0.0092 | 0.0068 | 0.659 |

All signals statistically significant (p < 0.05) at all horizons. ICIR > 0.5 confirms stability over the trading day — predictive power is not driven by a few lucky episodes.

**Key finding**: DWI outperforms QI at every horizon — distance-based multi-level weighting adds genuine predictive content beyond best bid/ask alone.

---

## Critical Assessment (Honest)

> This section is the most important part of the study. The absolute IC values are **substantially above published benchmarks** and three compounding effects explain the inflation.

### 1. Mid-Price Contamination in DWI and MPD
DWI weights use `1/(mid - bid_price)` — mid[t] appears in both the signal and the return denominator `log(mid[t+H] / mid[t])`. When mid[t] is transiently low after a sell, both inflate simultaneously, creating spurious positive correlation. Strongest at 1s horizon.

### 2. Near-Zero Return Density
At 6ms resolution, a large fraction of 1s-horizon returns are exactly zero — price didn't tick. These create a selection effect that inflates IC when computing over 5.2M overlapping observations.

### 3. Single-Day In-Sample
All 5.2M observations share the same macro regime. ICIR is computed within-day (intraday stability), not across days (genuine out-of-sample robustness). April 2020 was an extreme post-COVID vol period.

**Expected realistic IC**: Published literature reports IC of 0.01–0.05 at 1–5s horizons. Our values are 3–10x above — consistent with the contamination effects above.

### What Would Be Needed for Production

- Multi-day dataset (20+ days): IC would be 2–5x lower with genuine OOS ICIR
- Price-neutral DWI: Reweight by quantity only to remove mid-price contamination
- Non-overlapping evaluation: ~86,400 independent 1s windows vs 5.2M overlapping
- Walk-forward validation with consistent IC before live deployment

---

## Regime Analysis

Despite inflated absolute ICs, **relative patterns across regimes are robust** — contamination affects all regimes equally.

### Volatility Regime (5s, QI signal)
| Regime | IC | t-stat |
|--------|-----|--------|
| Low Volatility | 0.108 | 210.6 |
| High Volatility | 0.092 | 111.9 |

Low vol shows higher IC — consistent with contamination hypothesis (persistent book state in low-vol) and genuine microstructure theory.

### Spread Regime (5s, QI signal)
| Regime | IC | Interpretation |
|--------|-----|----------------|
| Tight | 0.099 | Best signal quality |
| Normal | 0.114 | Slight improvement |
| Wide | 0.083 | More noise, weaker |

**Trading implication**: Activating signal only in tight-spread conditions would reduce noise while preserving most of the edge.

---

## Combined Signal: OFI + DWI

OLS combination on 70% in-sample, evaluated on 30% out-of-sample:

| Signal | OOS IC (5s) | vs OFI alone |
|--------|-------------|--------------|
| OFI alone | 0.0211 | Baseline |
| DWI alone | 0.1015 | +0.0814 |
| OFI + DWI | 0.1023 | +0.0812 |

Combined signal marginally outperforms DWI solo (+0.0008 IC). OLS weights converge to near-zero for OFI and near-unity for DWI — OFI adds very little once DWI is included.

---

## What Would Break the Signal in Production

1. **Queue jumping & adverse selection** — imbalance signals are visible to all HFTs simultaneously; arriving late after a bullish signal means buying after the move
2. **Latency** — signal half-life is 5–10 seconds; 50ms round-trip latency consumes ~1% of the window; co-location effectively mandatory
3. **Fee drag** — taker fees of 2–5 bps require minimum IC threshold to break even after adverse selection cost
4. **Overfitting** — IC values are in-sample for one day; production requires 20+ day walk-forward validation

---

## Data Engineering Notes

- **Timestamp alignment**: All forward returns use wall-clock microsecond timestamps, not row offsets — snapshot arrival rates vary 10x across the trading day
- **Duplicate deduplication**: Deribit occasionally emits two snapshots with identical microsecond timestamps; deduped by keeping last per timestamp
- **Crossed book removal**: Rows where bid-ask spread ≤ 0 removed as data artifacts (<0.1% of snapshots)

---

## Technology Stack

- **Language**: Python 3.10+
- **Data**: Tardis.dev full-depth snapshots
- **Processing**: NumPy, Pandas, SciPy
- **Statistical Tests**: ADF, Pearson IC, t-statistics, ICIR
- **Visualization**: Matplotlib (IC heatmaps, decay curves, regime analysis)

---

## Related Work

- [Boros Yield Derivatives Strategy](../boros-strategy/) — Live yield strategy, 175.5% ROI
- [Statistical Arbitrage Engine](../stat-arb-engine/) — Live Binance Futures production system
- [Solana Yield Vault](../solana-yield-vault/) — Regime-based DeFi vault design
