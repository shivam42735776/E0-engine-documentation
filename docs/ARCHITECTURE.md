# E0 Price Engine — System Architecture

This document explains how **E0 Price Engine (V1.0)** is designed, the technology stack powering its analytical and execution layers, and how it maintains strict parity across production, paper trading, and historical backtesting.

> **Module Wiring & Dependency Maps:** To inspect every file-to-file import (`Main.py -> Brain.py`), the hierarchical mind map, and the module flowcharts across all 27 production files, open the **[Module Pipeline & Dependency Map →](PIPELINE_STATE_MACHINE.md)**.

---

## 1. Core Architectural Invariants

E0 is engineered around four structural rules that separate analytical research from live capital deployment:

1. **One-Way Dependency Flow (Zero Circular Imports):** Dependencies flow strictly downward from `Main.py` and `Brain.py` into specialized analytical engines and self-contained leaf modules. This eliminates circular import bugs and makes individual components easy to test in isolation.
2. **Strict Intelligence-to-Execution Separation:** Analytical modules (structure, pivots, zones, anchors, and trendlines) never import broker order-placement APIs. Order execution is isolated exclusively inside `Position_Manager.py`, `Execution.py`, and `Trade_Manager.py`.
3. **Dual-API Responsibility Split:** Real-time market data, option LTP, and option Greeks/Delta are streamed via **FYERS**, while live order placement, fund checks, and position management are handled via **Dhan**.
4. **Deterministic State Progression:** Every intraday setup progresses chronologically through a 4-phase multi-timeframe state machine (`1D` $\rightarrow$ `15m` $\rightarrow$ `5m` + `15m` lockstep $\rightarrow$ `5m` breakout) with zero discretionary overrides.

---

## 2. Six-Layer Functional Breakdown

### Layer 1: Core Orchestration & System Safety
* **`Main.py`** — Top-level entry point. Acquires single-instance OS lock, initializes logging, authenticates both broker APIs, reconciles existing positions, and hands session control to `Brain.py`.
* **`pid.py`** — Process ID lock guard preventing accidental duplicate launches during live market hours.
* **`Logger.py`** — Centralized structured session logging for execution auditing and incident post-mortems.
* **`Helper_Functions.py`** — Primary shared utility hub (13 dependents) supplying tick rounding, timestamp alignment, and common numerical helpers.

### Layer 2: Authentication & Market Data Infrastructure
* **`FYERS_Authentication.py`** / **`Dhan_Authentication.py`** — Isolated credential and session-token lifecycle handlers initialized at startup.
* **`FYERS_Live_Data.py`** — Central market-data adapter (6 dependents) providing historical candles, live option LTP, and option Greeks/Delta.
* **`Websocket.py`** — Real-time tick streaming client (`FyersDataSocket`) feeding `Brain`, `Setup_Manager`, and `Entry_Finder`.
* **`Dhan_API.py`** — Dedicated REST execution wrapper isolated strictly to position queries, order placement, and trade management.

### Layer 3: Market Structure & Setup Intelligence (`1D` & `15m`)
* **`Brain.py`** — Primary runtime coordinator managing state progression across analysis, setup tracking, entry scanning, execution, and active trade supervision.
* **`Market_Analysis.py`** — Orchestrates higher-timeframe context by integrating `Market_Structure.py`, `Find_Pivots.py`, and `Zones.py`.
* **`Market_Validation.py`** — Session regime gatekeeper identifying one-sided trending or unstructured conditions where E0 remains flat.
* **`Setup_Manager.py`** & **`Setup_Finder.py`** — Detect qualifying intraday impulse moves and maintain active setup states chronologically.

### Layer 4: Entry Geometry & Confirmation (`5m` + `15m` Lockstep)
* **`Entry_Finder.py`** — Executes multi-timeframe anchor progression and trendline breakout scanning on incoming data.
* **`Find_Anchor.py`** — Identifies swing anchors (`Anchor 1` and `Anchor 2`) enforcing the 3-candle spacing rule and dynamic anchor updates.
* **`Trendline.py`** — Computes exact floating-point linear trendlines ($y = mx + c$) and evaluates intermediate bar compliance.
* **`Entry_Validation.py`** — Final analytical confirmation gate shared across `Brain`, `Entry_Finder`, and `Execution` before dispatching any order.

### Layer 5: Derivatives Selection & Execution
* **`Position_Manager.py`** — Startup reconciliation layer auditing open broker positions via `Dhan_API` and `FYERS_Live_Data` before permitting new entries.
* **`Option_Contract.py`** — Resolves target NIFTY CE/PE strike prices and weekly/monthly expiry contracts based on trade direction and spot reference.
* **`Execution.py`** — Translates validated signals into sized, `0.05` tick-rounded Dhan Super Orders tagged with sequential `E0-XXXX` correlation IDs and logs fills.

### Layer 6: Active Risk, Telemetry & Audit Persistence
* **`Trade_Manager.py`** — Monitors active order states, enforces partial-fill guards, and supervises exit lifecycle via `Dhan_API`.
* **`Websocket_P_L.py`** — Real-time mark-to-market P&L and intratrade MFE/MAE (`Max_LTP` / `Min_LTP`) tracking over live WebSocket ticks.
* **`Storing_Trade_Into_CSV.py`** — Persists structured trade execution records and session audit trails to CSV storage.

---

## 3. Technology Stack & Engineering Choices

| Technology | Role in E0 V1.0 | Why It Was Chosen |
| :--- | :--- | :--- |
| **Python 3.15** | Core runtime & modular orchestration | Rapid modular development, clean broker API integration, and strong numerical ecosystem. |
| **Numba (`@njit`)** | JIT-compiled analytical scanners & backtester | Multi-timeframe anchor updates and trendline checks are strictly path-dependent; `@njit` compiles explicit chronological loops to near-C speed without sacrificing determinism. |
| **NumPy** | Contiguous arrays & trendline geometry | Low-overhead numerical storage and exact floating-point calculations for $y = mx + c$ trendlines. |
| **Pandas** | Time-series ingestion & audit persistence | Clean OHLC alignment across `1D`, `15m`, and `5m` timeframes and structured CSV trade logging. |
| **FYERS API** | Live WebSocket (`FyersDataSocket`) & Greeks | Low-latency tick streaming, live option LTP, and real-time option Delta for spot-to-option risk scaling. |
| **Dhan API** | Broker execution & position management | Native **Super Orders**, sequential `E0-XXXX` correlation IDs, fund queries, and position reconciliation. |

---

### Algorithmic Zone Detection Samples (`Zones.py` & `Find_Pivots.py`)

The charts below illustrate structural support/resistance bands generated automatically by E0's higher-timeframe analysis layer across distinct NIFTY market sequences—highlighting repeated swing rejections, gap boundaries, and intraday consolidations along computed zone edges:

**Sample 1 — Multi-Session Consolidation & Swing Rejections**
![E0 Algorithmic Structural Zones — Sample 1](../assets/zone_engine_sample1.png)

**Sample 2 — Gap Boundary & Intraday Reaction**
![E0 Algorithmic Structural Zones — Sample 2](../assets/zone_engine_sample2.png)

**Sample 3 — Directional Pullback & Zone Re-Test**
![E0 Algorithmic Structural Zones — Sample 3](../assets/zone_engine_sample3.png)

---

## 4. Three-Environment Architecture (Live-to-Backtest Parity)

The same core analytical logic powers all three environments to eliminate drift between historical research and live execution:

* **`Prod/` (Live Production):** Streams live FYERS ticks and Delta, converts `0.15%` SL / `0.37%` TP spot thresholds into delta-scaled, `0.05` tick-rounded option levels, and routes 25%-sized Dhan Super Orders with partial-fill guards.
* **`Testing/` (Live Paper Trading):** Connects to FYERS `litemode` WebSocket ticks with virtual capital sizing, default `20`-point SL / `50`-point TP brackets, and intratrade MFE/MAE (`Max_LTP` / `Min_LTP`) telemetry logging.
* **`Backtest/` (Historical Simulator):** Pure-Numba chronological engine enforcing strict `< Start_Date` macro initialization (zero look-ahead bias), conservative **SL-before-Target** intrabar resolution, and `0.6`-delta option P&L modeling.

---

[← Back to README](../README.md) · [Next: Module Pipeline & Dependency Map →](PIPELINE_STATE_MACHINE.md)
