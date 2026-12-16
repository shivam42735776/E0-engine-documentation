# E0 Price Engine — Version 1.0

**E0 Price Engine (E0)** is a deterministic, multi-timeframe intraday algorithmic trading system for **NIFTY 50 index options**, engineered in Python (`~8,970` lines of production code across 27 modular `.py` files, supported by dedicated live paper-trading and pure-Numba backtesting environments).

Built on a philosophy of **selective participation rather than continuous market activity**, E0 evaluates market behaviour across `1D`, `15m`, and `5m` timeframes and stays flat on trending or unstructured sessions until all predefined structural, geometric, and risk conditions are confirmed.

> **Repository Scope:** This is the public technical documentation repository for **E0**. Proprietary Python source code and private strategy parameters are maintained in a separate private repository.

---

## Documentation Index

| Document | Contents |
| :--- | :--- |
| **[System Architecture](docs/ARCHITECTURE.md)** | 6-layer breakdown of all 27 production modules, dependencies, and data flow |
| **[4-Phase State Machine](docs/PIPELINE_STATE_MACHINE.md)** | Chronological multi-timeframe pipeline (`1D` / `15m` / `5m`) and live-to-backtest parity |
| **[Risk & Execution Engineering](docs/RISK_AND_EXECUTION.md)** | Dual-API routing, `pid.py` safety lock, Delta-scaled SL/TP, and order lifecycle controls |
| **[Backtest & Validation Report](docs/BACKTEST_REPORT.md)** | Simulation methodology, bias controls, equity curve, performance metrics, and trade ledger |
---

## 1. Design Philosophy & Strategy Scope (V1.0)

E0 does not attempt to forecast session direction or trade every price swing. It treats intraday price action as a sequence of verifiable structural states and acts only on confirmation.

* **Strategy ("Impulse Fade"):** A defensive intraday mean-reversion model targeting overextended directional moves in NIFTY 50—buying **Call Options (CE)** on confirmed bullish reversals (`Direction = 1`) and **Put Options (PE)** on confirmed bearish reversals (`Direction = -1`).
* **Regime Protection:** On strong, one-sided trending sessions where higher-timeframe zone integrity or anchor geometry breaks down, the state machine invalidates candidate setups and remains inactive.
* **Strict Intelligence-to-Execution Separation:** Analytical intelligence (structure, zones, anchor progression, trendline geometry) is fully decoupled from broker authentication, option selection, sizing, and order management.
* **V1.0 Scope Boundary:** Version 1.0 intentionally isolates the core rule-based reversal engine as a clean, testable baseline. Broader discretionary market-reading components—including wick rejection profiles, previous-day market psychology, global sentiment filters, and multi-layer macro confirmation—are excluded from V1.0 and planned for V2.0.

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
        E3["Backtest/ (Pure-Numba Simulator)<br/>Strict Pre-Start_Date Init · SL-Before-TP<br/>0.6 Delta Option P&L Model"]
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
| **Market Data** | FYERS live WebSocket (`FyersDataSocket`) + Option Greeks/Delta | FYERS live WebSocket (`litemode`) | Historical `1D`, `15m`, `5m` OHLC arrays |
| **Execution Engine** | Dhan API **Super Orders** | Simulated fills on live option LTP | Pure-Numba (`@njit`) chronological simulator |
| **Order Tracking** | Sequential `E0-XXXX` correlation IDs | Structured session & tick logs | Trade-by-trade equity & drawdown ledger |
| **Position Sizing** | 25% capital allocation cap per trade | Virtual capital allocation sizing | Standardized contract/capital sizing |
| **SL / TP Logic** | Delta-scaled option equivalents of `0.15%` SL / `0.37%` TP spot moves | Fixed default `20`-pt SL / `50`-pt TP | Conservative intrabar **SL-before-Target** rule |
| **P&L & Telemetry** | Live fills, `0.05` tick rounding, partial-fill guards | Live intratrade MFE/MAE (`Max_LTP`, `Min_LTP`) | Fixed `0.6` delta spot-to-option P&L model |
| **Bias / Safety Controls** | `pid.py` instance lock, fund/position checks, partial-fill guards | Live latency & tick-feed stress observation | Strict `< Start_Date` initialization (zero look-ahead) |

---

## 4. Key Engineering & Risk Controls

* **JIT-Compiled Path-Dependent Scanning:** Because dynamic anchor updates, 3-candle spacing rules, and lockstep `15m`-at-`5m` zone checks are strictly sequential, core state scanners are compiled with **Numba (`@njit`)** over NumPy arrays for near-C execution speed with deterministic bar-by-bar parity.
* **Zero Look-Ahead Simulation:** `Backtest/` initializes daily macro structure strictly prior to `< Start_Date`, validates `15m` zones strictly on closed bars, and resolves dual-touch historical candles conservatively using an **SL-before-Target** rule.
* **Spot-to-Option Risk Translation:** In `Prod/`, underlying NIFTY spot thresholds (`0.15%` SL / `0.37%` TP) are dynamically translated into option premium brackets using live FYERS option Delta, then snapped to NSE's mandatory `0.05` tick size.
* **Operational & Execution Safeguards:** Process-level locking (`pid.py`) prevents duplicate live instances; sequential `E0-XXXX` correlation IDs support deterministic broker reconciliation; a 25% allocation cap and partial-fill guards constrain live capital exposure.

---

## 5. Backtest & Validation Summary

> *Metrics below reflect the V1.0 pure-Numba simulation under strict zero-look-ahead (`< Start_Date`), conservative SL-before-Target intrabar resolution, and `0.6` delta option modeling.*

| Metric | Value |
| :--- | :--- |
| **Instrument / Timeframes** | NIFTY 50 Index Options (`1D` / `15m` / `5m`) |
| **Test Period** | `2024-01-01 to 2026-10-26` |
| **Total Trades** | `29` |
| **Win Rate** | `48.28% (14 Wins / 15 Losses)` |
| **Profit Factor** | `2.33 (+660.22 gross pts / -283.38 gross pts)` |
| **Net Cumulative P&L** | `+376.84 Option Pts (+₹24,494.60 per 1 lot of 65)` |
| **Max Drawdown** | `-111.09 Option Pts (-₹7,220.85 per 1 lot)` |
| **Average R:R (Realized)** | `2.50 : 1 (+47.16 avg win vs. -18.89 avg loss)` |

*Full methodology, equity curve, drawdown breakdown, and Dhan transaction-cost sensitivity are documented in [docs/BACKTEST_REPORT.md](docs/BACKTEST_REPORT.md).*
---

## 6. Technology Stack

| Technology | Role in E0 V1.0 |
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

**Current Status:** **V1.0 Implemented — Active Forward Validation & V2.0 Research**

The V1.0 production engine, live WebSocket paper-trading harness, and pure-Numba backtesting engine are complete and undergoing systematic forward-test validation and telemetry analysis.

**Planned for V2.0:**
* Integration of deferred market-behaviour layers (wick rejection quantification, previous-session psychology, global sentiment regime filters, and multi-layer structural confirmation).
* Gamma/IV-regime adjustments alongside live Delta SL/TP scaling.
* Explicit bid-ask spread, slippage sensitivity, and statutory transaction cost modeling in `Backtest/`.
* Automated end-of-day broker-to-local reconciliation and MFE/MAE diagnostic reporting.

---

## 8. Disclaimer

E0 is an independent personal research and software engineering project focused on financial-market analysis and systematic trading architecture. It is not an investment advisory service, does not provide financial recommendations, and makes no guarantee of trading performance or profitability.
