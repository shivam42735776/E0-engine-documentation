# E0 Price Engine — Backtest & Validation Report (V1.0)

This report presents the historical simulation methodology, bias-prevention controls, quantitative performance metrics, and empirical trade-behavior analysis for **E0 Price Engine (V1.0)** across **NIFTY 50** index options (`2024-01-01` to `2026-10-26`).

---

## 1. Simulation Methodology & Bias Controls

All results were generated using E0's pure-Numba (`@njit`) deterministic historical simulator (`Backtest/`), sharing identical analytical logic with the production engine while enforcing five strict anti-bias controls:

1. **Zero Look-Ahead Initialization (`< Start_Date`):** Daily macro reference structures and zones are initialized strictly on historical bars prior to `2024-01-01`.
2. **Closed-Bar Multi-Timeframe Alignment:** During `5m` anchor progression and trendline scanning, higher-timeframe `15m` zone integrity is evaluated exclusively on closed `15m` bars—never peeking at unclosed intrabar highs or lows.
3. **Conservative Intrabar Execution (`SL-before-Target`):** Whenever a single historical bar spans both the `0.15%` Stop-Loss and `0.37%` Take-Profit thresholds, the simulator resolves the Stop-Loss first.
4. **Intraday Square-Off (`Exit_Index = 68`):** Any trade still open at the end of the intraday session window (`Bar 68`) is squared off at market close with zero overnight gap or Theta carry.
5. **Option P&L Translation (`0.6` Delta Proxy):** Underlying NIFTY spot points captured are translated into option premium points using a constant `0.6` Delta multiplier (`Quantity = 65` units / 1 NIFTY lot). While strictly At-The-Money options carry a theoretical Black-Scholes Delta near `0.50`, `0.6` serves as a practical effective average proxy across E0's ATM and 100-pt ITM contract tiers (`Option_Contract.py`) and favorable Gamma drift on winning moves. In `Prod/`, E0 always pulls live strike Delta directly from FYERS.

---

## 2. Headline Performance Summary (`2024-01-01` – `2026-10-26`)

| Performance Metric | Value (Option Points / Unit) | Value (1 Lot · `Qty = 65`) |
| :--- | :--- | :--- |
| **Test Window** | `2024-01-01` to `2026-10-26` (~34 Months) | `2024-01-01` to `2026-10-26` |
| **Total Executed Trades** | **29 Trades** (~0.85 trades/month) | **29 Trades** |
| **Winning / Losing Trades** | **14 Wins** / **15 Losses** | **14 Wins** / **15 Losses** |
| **Win Rate** | **48.28%** | **48.28%** |
| **Net Cumulative P&L** | **+376.84 pts** | **+₹24,494.60** |
| **Gross Profit / Gross Loss** | `+660.22 pts` / `-283.38 pts` | `+₹42,914.30` / `-₹18,419.70` |
| **Profit Factor** | **2.33** | **2.33** |
| **Average Winning Trade** | **+47.16 pts** | **+₹3,065.31** |
| **Average Losing Trade** | **-18.89 pts** | **-₹1,227.98** |
| **Realized Payoff Ratio (Avg Win / Avg Loss)** | **2.50 : 1** | **2.50 : 1** |
| **Expectancy per Trade** | **+12.99 pts / trade** | **+₹844.64 / trade** |
| **Maximum Peak-to-Trough Drawdown** | **-111.09 pts** (Trade #12 to #17) | **-₹7,220.85** |
| **Recovery Factor (Net Profit / Max DD)** | **3.39x** | **3.39x** |
| **System Quality Number (SQN)** | **2.01** | **2.01** |
| **Max Consecutive Wins / Losses** | **4 Wins** / **5 Losses** | **4 Wins** / **5 Losses** |

> *Note: Headline metrics reflect gross option points and 1-lot (`65` qty) rupee equivalents prior to brokerage, STT, exchange fees, and bid-ask slippage. See Section 5 for friction-adjusted stress testing.*

---

## 3. Equity Curve & Return Attribution

![E0 Cumulative Option Points & Drawdown](../assets/equity_curve.png)

![E0 Per-Trade & Annual Performance Breakdown](../assets/performance_breakdown.png)

---

## 4. Annual & Directional Breakdown

### A. Year-by-Year Performance

| Calendar Year | Trades | Wins | Losses | Win Rate | Net P&L (Option Pts) | Net P&L (1 Lot · ₹) | Profit Factor |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **2024** | 9 | 5 | 4 | 55.56% | **+139.10 pts** | +₹9,041.50 | 2.86 |
| **2025** | 9 | 3 | 6 | 33.33% | **+29.08 pts** | +₹1,890.20 | 1.24 |
| **2026** *(through Oct 26)* | 11 | 6 | 5 | 54.55% | **+208.66 pts** | +₹13,562.90 | 3.41 |
| **Total** | **29** | **14** | **15** | **48.28%** | **+376.84 pts** | **+₹24,494.60** | **2.33** |

### B. Directional Attribution (CE vs. PE)

| Direction | Trades | Wins / Losses | Win Rate | Net P&L (Option Pts) | Profit Factor |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Bullish Reversals (`Direction = 1`, Buying CE)** | 10 | 6W / 4L | 60.00% | **+220.31 pts** | 3.66 |
| **Bearish Reversals (`Direction = -1`, Buying PE)** | 19 | 8W / 11L | 42.11% | **+156.53 pts** | 1.78 |

### C. Target Velocity Analysis: Why Short Trades Hit TP Faster

Analyzing the **10 trades that reached the full `+0.37%` spot Take-Profit** reveals a sharp structural asymmetry in execution speed between Bearish (PE) and Bullish (CE) setups:

| Full Take-Profit Hits (`+0.37%` Spot) | Count | Avg. Bars Held (`5m`) | Avg. Time to Target | Individual Bar Counts |
| :--- | :---: | :---: | :---: | :--- |
| **Bearish Reversals (`Direction = -1`, PE)** | 5 | **6.2 bars** | **~31 mins** | `[5, 6, 7, 7, 6]` |
| **Bullish Reversals (`Direction = 1`, CE)** | 5 | **22.2 bars** | **~111 mins** | `[8, 38, 13, 40, 12]` |

* **Market Microstructure Explanation:** Downside reversals occur in panic—stop-loss cascades and rapid institutional de-risking accelerate price drops, allowing every full PE winner to hit target within **25 to 35 minutes** (~**3.6x faster** than CE targets). In live options trading, faster target realization minimizes intraday **Theta** decay and frequently captures a **Vega** tailwind as Implied Volatility expands during sharp sell-offs.
* **Sample-Size Discipline ($p = 0.45$):** Although CE setups posted a higher win rate (`60.0%` vs. `42.1%`), a two-sided Fisher's exact test yields $p = 0.45$—statistically indistinguishable from random sampling variance at $N = 29$. Combined with NIFTY's long-term upward index drift, pruning PE setups based on 29 trades would constitute overfitting; both directions remain active and profitable (`1.78` and `3.66` PF).

---

## 5. Friction & Transaction Cost Sensitivity (Dhan 2026 Schedule)

Based on the prevailing NSE options statutory schedule (including `0.15%` sell-side STT effective April 2026, `0.03553%` exchange transaction charges, `18%` GST, and Dhan's flat `₹20`/order brokerage), total statutory and brokerage cost on a typical 1-lot (`65` qty) NIFTY option round trip is **`~₹74–₹81` (`1.14–1.25` option points)**, scaling down toward `0.68–0.83` pts/unit at multi-lot sizes due to flat per-order brokerage.

| Cost Scenario (Round Trip) | Per-Lot Cost (`65` Qty) | Net P&L (Option Pts) | Net P&L (`1` Lot INR) | Profit Factor | Expectancy / Trade | Max Drawdown (Pts) | Gross Profit Retained |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Gross Baseline (`0.00` pts)** | `₹0.00` | `+376.84` | `+₹24,494.60` | `2.33` | `+12.99` pts | `-111.09` | `100.0%` |
| **Statutory + Brokerage (`1.25` pts)** | `₹81.25` | `+340.59` | `+₹22,138.35` | `2.13` | `+11.74` pts | `-117.34` | `90.4%` |
| **Realistic All-In (`2.00` pts)** *(Taxes + Spread/Slippage)* | `₹130.00` | `+318.84` | `+₹20,724.60` | `2.02` | `+10.99` pts | `-121.09` | `84.6%` |
| **Adverse Slippage Stress (`3.00` pts)** | `₹195.00` | `+289.84` | `+₹18,839.60` | `1.88` | `+9.99` pts | `-126.09` | `76.9%` |
---

## 6. Complete Historical Trade Ledger (`2024-01-01` – `2026-10-26`)

| # | Date | Dir | Entry Bar | Exit Bar | Spot Entry | Spot Exit | Qty | Option P&L (Pts) | Cumulative Pts |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | `2024-01-18` | `-1` | 28 | 32 | 21,473.30 | 21,505.51 | 65 | `-19.33` | `-19.33` |
| 2 | `2024-04-15` | `-1` | 43 | 68 | 22,363.40 | 22,304.70 | 65 | `+35.22` | `+15.89` |
| 3 | `2024-04-23` | `1` | 9 | 18 | 22,404.80 | 22,371.19 | 65 | `-20.16` | `-4.27` |
| 4 | `2024-05-03` | `1` | 36 | 43 | 22,487.25 | 22,453.52 | 65 | `-20.24` | `-24.51` |
| 5 | `2024-06-14` | `-1` | 19 | 68 | 23,440.25 | 23,465.50 | 65 | `-15.15` | `-39.66` |
| 6 | `2024-07-22` | `-1` | 23 | 68 | 24,532.05 | 24,505.65 | 65 | `+15.84` | `-23.82` |
| 7 | `2024-08-12` | `1` | 12 | 20 | 24,297.75 | 24,387.65 | 65 | `+53.94` | `+30.12` |
| 8 | `2024-10-09` | `-1` | 28 | 33 | 25,202.90 | 25,109.65 | 65 | `+55.95` | `+86.07` |
| 9 | `2024-12-20` | `-1` | 35 | 41 | 23,889.10 | 23,800.71 | 65 | `+53.03` | `+139.10` |
| 10 | `2025-01-03` | `-1` | 34 | 68 | 24,096.80 | 24,032.55 | 65 | `+38.55` | `+177.65` |
| 11 | `2025-03-27` | `-1` | 25 | 68 | 23,585.25 | 23,603.10 | 65 | `-10.71` | `+166.94` |
| 12 | `2025-05-02` | `-1` | 18 | 25 | 24,486.30 | 24,395.70 | 65 | `+54.36` | `+221.30` |
| 13 | `2025-05-05` | `-1` | 13 | 16 | 24,477.05 | 24,513.77 | 65 | `-22.03` | `+199.27` |
| 14 | `2025-05-06` | `1` | 20 | 27 | 24,403.05 | 24,366.45 | 65 | `-21.96` | `+177.31` |
| 15 | `2025-08-01` | `-1` | 40 | 50 | 24,646.25 | 24,683.22 | 65 | `-22.18` | `+155.13` |
| 16 | `2025-08-21` | `-1` | 21 | 60 | 25,115.85 | 25,153.52 | 65 | `-22.60` | `+132.53` |
| 17 | `2025-10-03` | `-1` | 39 | 46 | 24,803.05 | 24,840.25 | 65 | `-22.32` | `+110.21` |
| 18 | `2025-11-20` | `1` | 14 | 52 | 26,113.75 | 26,210.37 | 65 | `+57.97` | `+168.18` |
| 19 | `2026-01-02` | `-1` | 42 | 68 | 26,289.40 | 26,294.25 | 65 | `-2.91` | `+165.27` |
| 20 | `2026-01-29` | `1` | 33 | 46 | 25,265.50 | 25,358.98 | 65 | `+56.09` | `+221.36` |
| 21 | `2026-04-23` | `-1` | 11 | 18 | 24,275.35 | 24,185.53 | 65 | `+53.89` | `+275.25` |
| 22 | `2026-04-27` | `-1` | 27 | 38 | 24,014.15 | 24,050.17 | 65 | `-21.61` | `+253.64` |
| 23 | `2026-07-01` | `-1` | 38 | 39 | 23,997.55 | 24,033.55 | 65 | `-21.60` | `+232.04` |
| 24 | `2026-08-17` | `1` | 36 | 68 | 24,285.70 | 24,338.20 | 65 | `+31.50` | `+263.54` |
| 25 | `2026-08-31` | `1` | 26 | 66 | 24,009.75 | 24,098.59 | 65 | `+53.30` | `+316.84` |
| 26 | `2026-10-07` | `1` | 10 | 22 | 22,622.80 | 22,706.50 | 65 | `+50.22` | `+367.06` |
| 27 | `2026-10-09` | `-1` | 16 | 19 | 22,473.70 | 22,507.41 | 65 | `-20.23` | `+346.83` |
| 28 | `2026-10-22` | `-1` | 29 | 35 | 22,683.15 | 22,599.22 | 65 | `+50.36` | `+397.19` |
| 29 | `2026-10-26` | `1` | 38 | 41 | 22,610.70 | 22,576.78 | 65 | `-20.35` | `+376.84` |

---

[← Back to Risk & Execution Engineering](RISK_AND_EXECUTION.md) · [Back to README →](../README.md)
