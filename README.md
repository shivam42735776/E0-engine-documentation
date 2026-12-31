# E0 Price Engine — Version 1.1

**E0 Price Engine (E0)** is a deterministic, multi-timeframe intraday algorithmic trading system for **NIFTY 50 index options**, engineered in Python across **27 modular production `.py` files**, supported by dedicated live paper-trading (`Testing/`) and pure-Numba historical simulation (`Backtest/`) environments.

Built on a philosophy of **selective participation rather than continuous market activity**, E0 evaluates market behaviour across `1D`, `15m`, and `5m` timeframes and stays flat on trending or unstructured sessions until all predefined structural, geometric, and risk conditions are confirmed.

> **Repository Scope:** This is the public technical documentation repository for **E0**. Proprietary Python source code and private strategy parameters are maintained in a separate private repository.

---

## Documentation Index

| Document | Contents |
| :--- | :--- |
| **[System Architecture](docs/ARCHITECTURE.md)** | 6-layer breakdown of all 27 production modules, V1.1 refinements, dependencies, and data flow |
| **[4-Phase State Machine](docs/PIPELINE_STATE_MACHINE.md)** | Chronological multi-timeframe pipeline (`1D` / `15m` / `5m`) and live-to-backtest parity |
| **[Risk & Execution Engineering](docs/RISK_AND_EXECUTION.md)** | Dual-API routing, `pid.py` safety lock, Delta-scaled SL/TP, and order lifecycle controls |
| **[Backtest & Validation Report](docs/BACKTEST_REPORT.md)** | 3-year (`2024–2026`) **V1.0 vs. V1.1** audit comparison, equity curves, cost sensitivity, and full trade ledgers |

---

## 1. Design Philosophy & Strategy Scope (V1.1)

E0 does not attempt to forecast session direction or trade every price swing. It treats intraday price action as a sequence of verifiable structural states and acts only on confirmation.

* **Strategy ("Impulse Fade"):** A defensive intraday mean-reversion model targeting overextended directional moves in NIFTY 50—buying **Call Options (CE)** on confirmed bullish reversals (`Direction = 1`) and **Put Options (PE)** on confirmed bearish reversals (`Direction = -1`).
* **Regime Protection:** On strong, one-sided trending sessions where higher-timeframe zone integrity or anchor geometry breaks down, the state machine invalidates candidate setups and remains inactive.
* **Strict Intelligence-to-Execution Separation:** Analytical intelligence (structure, zones, anchor progression, trendline geometry) is fully decoupled from broker authentication, option selection, sizing, and order management.
* **V1.0 $\rightarrow$ V1.1 Evolution:** Version 1.0 established the core 27-file rule-based baseline. **Version 1.1** preserves that exact module architecture while hardening candle reference calculations, exchange session hygiene, point-in-time historical isolation, and 100% live-to-backtest risk-gate parity.

---

## 2. System Architecture

E0 separates real-time market data acquisition from broker execution and shares the same deterministic core across production, live paper trading, and historical simulation.

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart TD
    subgraph L1["1. Core Runtime & Market Data"]
        direction TB
        I1["Orchestration & Safety<br/>Main · pid · Logger · Helper_Functions"]
        I2["FYERS API (Data & Greeks)<br/>FYERS_Authentication · FYERS_Live_Data · Websocket"]
    end

    subgraph L2["2. Intelligence Layer — 4-Phase Deterministic State Machine"]
        direction LR
        P0["Pre-Phase: Macro & Setup (1D & 15m)<br/>Brain · Market_Structure · Market_Analysis<br/>Find_Pivots · Zones · Market_Validation<br/>Setup_Manager · Setup_Finder"]
        P1["Phase 1: Reversal (15m)<br/>Chronological Reversal Scan<br/>& Midpoint Rejection"]
        P23["Phases 2 & 3 (5m + 15m)<br/>Entry_Finder · Find_Anchor<br/>3-Candle Rule & 15m Lockstep"]
        P4["Phase 4: Breakout (5m)<br/>Trendline · Entry_Validation<br/>Exact y = mx + c Geometry"]
        P0 --> P1 --> P23 --> P4
    end

    subgraph L3["3. Execution, Telemetry & Environment Parity"]
        direction TB
        E1["Prod/ (Live Execution)<br/>Option_Contract · Execution · Trade_Manager<br/>Dhan Super Orders · E0-XXXX · Delta SL/TP"]
        E2["Testing/ (Live Paper Trading)<br/>FYERS litemode WebSocket · Websocket_P_L<br/>Virtual Sizing · 20/50 Pt SL/TP · MFE/MAE"]
        E3["Backtest/ (Pure-Numba Simulator · V1.1)<br/>Point-in-Time Isolation · Live Risk Parity<br/>SL-Before-TP · 0.6 Delta Option P&L Model"]
    end

    subgraph L4["4. Broker Execution Adapter & Audit Persistence"]
        direction TB
        B1["Dhan Broker Layer (Prod/ Only)<br/>Dhan_Authentication · Dhan_API · Position_Manager"]
        B2["Audit & Trade Persistence<br/>Storing_Trade_Into_CSV · Session Logs · Equity Ledger"]
    end

    L1 -- "Live Ticks, Greeks & OHLC" --> L2
    L2 -- "Validated Breakout Signals" --> L3
    L3 -- "Orders & Trade Telemetry" --> L4
```

### Modular Breakdown (27 Production Modules)

| Architectural Layer | Modules | Core Responsibility |
| :--- | :--- | :--- |
| **Orchestration & Safety** | `Main`, `Logger`, `pid`, `Helper_Functions` | Session lifecycle control, structured runtime logging, single-instance OS process locking, and shared math/tick utilities. |
| **Auth & Market Data** | `Dhan_Authentication`, `FYERS_Authentication`, `Dhan_API`, `FYERS_Live_Data`, `Websocket` | Broker session management, real-time WebSocket tick streaming (`FyersDataSocket`), live option LTP/Greeks retrieval, and broker REST wrappers. |
| **Structure & Setup Engine** | `Brain`, `Market_Structure`, `Market_Analysis`, `Find_Pivots`, `Zones`, `Market_Validation`, `Setup_Manager`, `Setup_Finder` | Higher-timeframe (`1D`/`15m`) macro zone construction, pivot detection, session regime filtering, and impulse setup lifecycle tracking. |
| **Entry & Geometry Engine** | `Entry_Finder`, `Find_Anchor`, `Trendline`, `Entry_Validation` | Multi-timeframe (`5m` + `15m`) swing anchor progression (3-candle spacing & dynamic Anchor 1 updates), exact floating-point linear trendlines ($y = mx + c$), and pre-entry validation. |
| **Derivatives & Execution** | `Option_Contract`, `Position_Manager`, `Execution` | Startup position reconciliation, CE/PE strike/expiry selection, capital sizing, NSE `0.05` tick rounding, and Dhan Super Order dispatch. |
| **Risk, Telemetry & Audit** | `Trade_Manager`, `Websocket_P_L`, `Storing_Trade_Into_CSV` | Active trade supervision, partial-fill guards, real-time WebSocket MTM P&L and MFE/MAE telemetry, and structured CSV audit logging. |

*See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the complete module interaction guide.*

---

## 3. Three-Environment Architecture (Live-to-Backtest Parity)

Core Numba-compiled analytical kernels are shared across all three environments to eliminate logic drift between historical research, forward testing, and live execution.

| Dimension | `Prod/` (Live Execution) | `Testing/` (Live Paper Trading) | `Backtest/` (Historical Research) |
| :--- | :--- | :--- | :--- |
| **Market Data** | FYERS live WebSocket (`FyersDataSocket`) + Option Greeks/Delta | FYERS live WebSocket (`litemode`) | Historical `1D`, `15m`, `5m` OHLC arrays (isolated `V 1.0` & `V 1.1` runners) |
| **Execution Engine** | Dhan API **Super Orders** | Simulated fills on live option LTP | Pure-Numba (`@njit`) chronological simulator |
| **Order Tracking** | Sequential `E0-XXXX` correlation IDs | Structured session & tick logs | Trade-by-trade equity & drawdown ledger |
| **Position Sizing** | 25% capital allocation cap per trade | Virtual capital allocation sizing | Standardized contract/capital sizing |
| **SL / TP Logic** | Delta-scaled option equivalents of `0.15%` SL / `0.37%` TP spot moves | Fixed default `20`-pt SL / `50`-pt TP | Conservative intrabar **SL-before-Target** rule |
| **P&L & Telemetry** | Live fills, `0.05` tick rounding, partial-fill guards | Live intratrade MFE/MAE (`Max_LTP`, `Min_LTP`) | Fixed `0.6` delta spot-to-option P&L model |
| **Bias / Safety Controls** | Case-insensitive `pid.py` lock, null-quote guards, fund/position checks, partial-fill guards | Live latency, null-quote guards & tick-feed stress observation | Point-in-time historical isolation, session-artifact filtering, no retroactive fills & **100% live risk-gate parity (V1.1)** |

---

## 4. Key Engineering & Risk Controls

* **JIT-Compiled Path-Dependent Scanning:** Because dynamic anchor updates, 3-candle spacing rules, and lockstep `15m`-at-`5m` zone checks are strictly sequential, core state scanners are compiled with **Numba (`@njit`)** over NumPy arrays for near-C execution speed with deterministic bar-by-bar parity.
* **Zero-Lookahead & Live-Parity Simulation (V1.1):** `Backtest/` enforces strict point-in-time historical data slicing, filters non-regular exchange session artifacts, blocks pre-confirmation fills, runs identical live structural risk gates, and resolves dual-touch candles conservatively using an **SL-before-Target** rule.
* **Spot-to-Option Risk Translation:** In `Prod/`, underlying NIFTY spot thresholds (`0.15%` SL / `0.37%` TP) are dynamically translated into option premium brackets using live FYERS option Delta, then snapped to NSE's mandatory `0.05` tick size.
* **Operational & Execution Safeguards:** Process-level locking (`pid.py`) prevents duplicate live instances; null-quote safety guards protect live feed reads; sequential `E0-XXXX` correlation IDs support deterministic broker reconciliation; a 25% allocation cap and partial-fill guards constrain live capital exposure.

---

## 5. Backtest & Validation Summary (V1.0 vs. V1.1)

> *Metrics below compare the frozen **V1.0** prototype against the audited **V1.1** zero-lookahead parity benchmark across three full calendar years (`2024-01-01` to `2026-12-31`), using conservative SL-before-Target intrabar resolution and `0.6` delta option modeling (`1` lot = `65` qty).*

| Metric | V1.0 (Initial Baseline) | V1.1 (Zero-Lookahead Parity) | Delta (V1.1 vs. V1.0) |
| :--- | :---: | :---: | :---: |
| **Instrument / Timeframes** | NIFTY 50 (`1D` / `15m` / `5m`) | **NIFTY 50 (`1D` / `15m` / `5m`)** | Identical |
| **Test Period** | `2024-01-01` to `2026-12-31` | **`2024-01-01` to `2026-12-31`** | 36 Months |
| **Total Trades** | `32` | **`24`** | `-8` (`-25.0%`) |
| **Win Rate** | `43.75%` (`14W / 18L`) | **`54.17%` (`13W / 11L`)** | **`+10.42%`** |
| **Profit Factor** | `1.89` (`+660.22 / -349.80`) | **`2.52` (`+563.54 / -223.41`)** | **`+0.63`** (`-36.1%` gross loss) |
| **Net Cumulative P&L** | `+310.42 pts` (`+₹20,177.30`) | **`+340.13 pts` (`+₹22,108.45`)** | **`+29.71 pts`** (`+₹1,931.15`) |
| **Expectancy / Trade** | `+9.70 pts` | **`+14.17 pts`** | **`+46.1%`** |
| **Max Drawdown** | `-133.20 pts` (`-₹8,658.00`) | **`-67.42 pts` (`-₹4,382.30`)** | **`-49.4%` Shallower** |
| **Recovery Factor** | `2.33x` | **`5.04x`** | **`+2.71x`** |
| **Average R:R (Realized)** | `2.43 : 1` (`+47.16 / -19.43`) | **`2.13 : 1` (`+43.35 / -20.31`)** | Balanced risk profile |

![E0 V1.1 Cumulative Option Points & Drawdown](assets/V1.1/equity_curve.png)

*Full V1.0 vs. V1.1 audit breakdown, annual & directional attribution, Dhan transaction-cost sensitivity, V1.0 baseline charts, and complete trade ledgers are documented in [docs/BACKTEST_REPORT.md](docs/BACKTEST_REPORT.md).*

---

## 6. Technology Stack

| Technology | Role in E0 |
| :--- | :--- |
| **Python 3.15** | Core language, modular architecture, and runtime orchestration |
| **Numba (`@njit`)** | Just-in-time compilation of path-dependent analytical scanners and backtester |
| **NumPy** | Contiguous array operations and exact floating-point trendline geometry |
| **Pandas** | Multi-timeframe OHLC ingestion, alignment, and CSV trade audit persistence |
| **`pandas_market_calendars`** | NSE trading-day calendar calculation for expiry rollover and strike selection |
| **FYERS API** | Live WebSocket streaming (`FyersDataSocket`), live option LTP, and option Greeks/Delta |
| **Dhan API** | Live broker authentication, fund/position queries, and Super Order execution |
| **Git / GitHub** | Version control, environment isolation, and technical documentation |

---

## 7. Project Status & V2.0 Roadmap

**Current Status:** **V1.1 Implemented — Zero-Lookahead Parity Complete & Active Forward Validation**

The V1.1 production engine, live WebSocket paper-trading harness, and isolated pure-Numba backtesting environments (`V 1.0` & `V 1.1`) are complete, verified across three full calendar years (`2024–2026`), and undergoing ongoing forward-test telemetry validation.

**Primary V2.0 Objective — Full Setup Capture (Eliminating Missed Trades):**
* **Closing the Recall Gap:** Manual chart audits show that **V1.1 currently skips more than double the valid trades** that actually appear according to the core setup rules due to rigid structural and geometric detection edge cases. The primary goal of **V2.0** is to refine setup and entry recognition so E0 reliably detects and captures **every qualifying trade** without skipping valid opportunities—expanding sample size and capital efficiency while preserving V1.1's zero-lookahead rigor and risk discipline.

**Additional V2.0 Engineering Milestones:**
* Integration of broader market-behaviour layers (wick rejection quantification, previous-session psychology, global sentiment regime filters, and multi-layer structural confirmation).
* Gamma/IV-regime adjustments alongside live Delta SL/TP scaling.
* Explicit bid-ask spread, slippage sensitivity, and statutory transaction cost modeling inside `Backtest/`.
* Automated end-of-day broker-to-local reconciliation and MFE/MAE diagnostic reporting.

---

## 8. Disclaimer

E0 is an independent personal research and software engineering project focused on financial-market analysis and systematic trading architecture. It is not an investment advisory service, does not provide financial recommendations, and makes no guarantee of trading performance or profitability.
