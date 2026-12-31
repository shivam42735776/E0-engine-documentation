# E0 Price Engine — Risk & Execution Engineering (V1.1)

This document details the operational safeguards, expiry-aware contract selection, capital sizing rules, spot-to-option risk translation, order lifecycle controls, and real-time telemetry mechanisms implemented in **E0 Price Engine (V1.1)**.

---

## 1. Pre-Session & Process-Level Safeguards

Before `Brain.py` evaluates any market data or signals, `Main.py` enforces three startup safety invariants:

1. **Single-Instance OS Process Lock (`pid.py`):** Acquires a Process ID lock file at launch so an accidental second terminal or scheduled task cannot spawn a duplicate instance during live market hours and fire duplicate orders.
2. **Broker Boundary Isolation (`Dhan_Authentication.py` / `FYERS_Authentication.py`):** Authenticates market-data and execution sessions independently; analytical modules do not import or access `Dhan_API.py`.
3. **Startup Position Reconciliation (`Position_Manager.py`):** Queries open positions via `Dhan_API.py` and active market references via `FYERS_Live_Data.py` on startup to verify clean account state before enabling automated trade execution.

---

## 2. Order Execution & Supervision Workflow

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart TD
    S1["1. Pre-Trade Confirmation Gate<br/>Entry_Validation.py<br/>Verifies active 4-phase setup & regime validity"]
    S2["2. Expiry-Aware Contract Selection<br/>Option_Contract.py · pandas_market_calendars<br/>Selects NIFTY CE/PE expiry & strike based on trading days left"]
    S3["3. Sizing & Delta-Scaled Bracket Math<br/>Execution.py · FYERS_Live_Data.py · Helper_Functions.py<br/>25% Capital Cap · Live Delta SL/TP · 0.05 Tick Rounding"]
    S4["4. Atomic Broker Dispatch<br/>Dhan_API.py<br/>Dhan Super Order tagged with sequential E0-XXXX ID"]
    S5["5. Active Supervision & Fill Guards<br/>Trade_Manager.py · Websocket_P_L.py<br/>Partial-Fill Protection · Live MTM P&L · MFE/MAE Tracking"]
    S6["6. Audit & Compliance Persistence<br/>Storing_Trade_Into_CSV.py · Logger.py<br/>Structured CSV Trade Ledger & Timestamped Event Logs"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6
```

---

## 3. Expiry-Aware Contract & Strike Selection (`Option_Contract.py`)

Because intraday option buyers face accelerating **Theta** decay and sharp **Gamma** swings as weekly expiry approaches, `Option_Contract.py` uses **`pandas_market_calendars`** (NSE trading calendar) to compute exact remaining trading days to expiry—accurately accounting for weekends and exchange holidays—and adjusts both contract expiry and strike moneyness dynamically:

| Trading Days to Current Expiry | Selected Expiry Series | Strike Selection Rule | Risk-Management Rationale |
| :--- | :--- | :--- | :--- |
| **`> 2` Trading Days** | **Current Weekly Expiry** | **50-pt ATM** | Balanced Delta sensitivity and liquidity with manageable intraday Theta decay. |
| **`2` Trading Days** | **Current Weekly Expiry** | **100-pt ITM** | Shifts deeper In-The-Money to increase intrinsic value and cushion accelerating extrinsic time decay. |
| **`0` or `1` Trading Day** *(Expiry Day / T-1)* | **Next Weekly Expiry** | **50-pt ATM** | Rolls forward to the next weekly series to avoid expiry-day Theta collapse and extreme Gamma convexity spikes. |

---

## 4. Capital Sizing & Spot-to-Option Risk Translation

Because E0's analytical invalidation levels are defined on the **NIFTY 50 underlying index** while execution occurs in **NIFTY index options**, `Execution.py` translates spot risk into option premium brackets dynamically at the moment of entry:

### A. Position Sizing (`25%` Allocation Cap)
* Available trading capital is queried via `Dhan_API.py` prior to order construction.
* Capital committed to any single trade is strictly capped at **25% of available capital**, converted into whole NSE NIFTY option lots (`floor(allocated_capital / (option_ltp * lot_size))`). If available capital cannot fund at least one lot within the 25% ceiling, the trade is skipped.

### B. Delta-Scaled Stop-Loss & Take-Profit
* **Underlying Spot Reference:** Each trade targets a **`0.15%` spot Stop-Loss** against a **`0.37%` spot Take-Profit** (an underlying structural reward-to-risk ratio of roughly **`2.47 : 1`**).
* **Live Option Translation:** `FYERS_Live_Data.py` supplies the selected contract's real-time option Delta ($\Delta$) and Last Traded Price ($P_0$). First-order option premium offsets are computed from spot price $S_0$ as:

$$\Delta P_{\text{SL}} = |\Delta| \times (0.0015 \times S_0), \qquad \Delta P_{\text{TP}} = |\Delta| \times (0.0037 \times S_0)$$

* **NSE `₹0.05` Tick-Size Compliance:** Every computed entry limit, stop-loss trigger, and take-profit level is rounded to NSE's mandatory **`0.05` tick grid** via `Helper_Functions.py` before transmission, avoiding exchange tick-size order rejections.

---

## 5. Order Lifecycle Controls & Failure Guards

* **Dhan Super Orders:** Live entries are routed as **Dhan Super Orders**, binding the entry leg, protective Stop-Loss, and Take-Profit target into a single broker-managed bracket order structure.
* **Deterministic Correlation IDs (`E0-XXXX`):** Every order dispatched by `Execution.py` is assigned a sequential tag (`E0-0001`, `E0-0002`, ...) to maintain a one-to-one mapping between internal state transitions and broker order-book responses.
* **Partial-Fill Protection (`Trade_Manager.py`):** While an order is active, `Trade_Manager.py` monitors filled versus pending quantities through `Dhan_API.py`, guarding against duplicate entry triggers or mismatched protective exit quantities during partial fills.
* **Intraday Flat Enforcement:** E0 operates strictly as an intraday engine—open positions are closed prior to the NSE market close cutoff so no overnight gap or overnight Theta exposure is carried across sessions.

---

## 6. Real-Time Telemetry & Audit Logging

* **Live MTM & MFE/MAE Tracking (`Websocket_P_L.py`):** Subscribes to live option ticks to track real-time mark-to-market P&L alongside intratrade **Maximum Favorable Excursion (`Max_LTP`)** and **Maximum Adverse Excursion (`Min_LTP`)**.
* **Structured CSV Persistence (`Storing_Trade_Into_CSV.py`):** Appends completed trade records—correlation ID, contract symbol, direction, timestamps, entry/exit LTP, Delta-derived SL/TP levels, realized P&L, and `Max_LTP`/`Min_LTP`—to a structured CSV ledger for post-trade diagnostics.
* **Runtime Event Auditing (`Logger.py`):** Captures timestamped state changes, API responses, validation rejections, and exception traces across the entire session.

---

## 7. Cross-Environment Risk Parity & V1.1 Scope Notes

| Risk Control | `Prod/` (Live Execution) | `Testing/` (Live Paper Trading) | `Backtest/` (Pure-Numba Simulator) |
| :--- | :--- | :--- | :--- |
| **Order Mechanism** | Dhan Super Orders (`E0-XXXX`) | Simulated fills on live FYERS `litemode` ticks | Deterministic bar-by-bar simulation |
| **Contract & Expiry Rule** | Trading-day rollover (`<=1d` next ATM, `2d` curr 100-ITM, `>2d` curr ATM) | Live contract tracking on FYERS feed | Spot-equivalent structural simulation |
| **Capital Sizing** | `25%` capital allocation cap | Virtual capital allocation sizing | Standardized unit/capital sizing |
| **SL / TP Rule** | Live Delta-scaled `0.15%` SL / `0.37%` TP spot moves | Fixed default `20`-pt SL / `50`-pt TP | `0.15%` SL / `0.37%` TP spot thresholds |
| **Option P&L Model** | Actual broker execution fills (`0.05` tick grid) | Live option LTP ticks | Fixed `0.6` Delta spot-to-option translation |
| **Pre-Trade Risk Gates** | Full live structural & regime filters + null-quote safety guards | Identical live structural & regime filters + null-quote guards | **100% parity (V1.1):** Identical live structural & regime gates |
| **Intrabar / Bias Guard** | Partial-fill guards & case-insensitive `pid.py` lock | Real-time feed latency & excursion logging | Point-in-time slicing, no retroactive fills, session-artifact filtering & **SL-before-Target** rule |

### V1.1 Risk & Parity Refinements
Core execution, contract rollover, and position-sizing rules remain unchanged from V1.0. V1.1 aligns the backtesting harness 1:1 with live structural risk gates, eliminates pre-confirmation fills and non-regular exchange session artifacts, skips execution on abnormal/special sessions while preserving historical candle continuity, and hardens live option quote/Delta reads against null feed responses.

### V1.1 Greeks & Friction Scope (Targeted in Future Releases)
* **First-Order Greeks Bracket Approximation:** While E0 V1.1 structurally mitigates expiry-day Theta decay and Gamma spikes via trading-day expiry rollovers and ITM strike shifts (`Option_Contract.py`), the intraday bracket calculation scales spot thresholds linearly by $\Delta$ and does not yet adjust dynamically for **Gamma** convexity or sudden **Vega** (IV crush/expansion) shifts.
* **Friction & Slippage Modeling:** V1.1 historical simulations evaluate structural edge using conservative SL-before-Target execution without explicit bid-ask spread, intraday Theta decay, or statutory cost schedules (STT, exchange transaction charges, GST)—scheduled for the next execution-realism milestone.


---

[← Back to Module Pipeline & Dependency Map](PIPELINE_STATE_MACHINE.md) · [Next: Backtest & Validation Report →](BACKTEST_REPORT.md)
