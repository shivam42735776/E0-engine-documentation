# E0 Price Engine — Module Pipeline & Dependency Map (V1.1)

This document maps all **27 production Python files** and their **55 internal import connections** across **E0 Price Engine (V1.1)**—using a direct arrow list, a hierarchical ownership mind map, color-coded dependency flowcharts, and a complete file inventory.

---

## 1. Complete Production File List (27 Files)

1. `Brain.py`
2. `Dhan_API.py`
3. `Dhan_Authentication.py`
4. `Entry_Finder.py`
5. `Entry_Validation.py`
6. `Execution.py`
7. `FYERS_Authentication.py`
8. `FYERS_Live_Data.py`
9. `Find_Anchor.py`
10. `Find_Pivots.py`
11. `Helper_Functions.py`
12. `Logger.py`
13. `Main.py`
14. `Market_Analysis.py`
15. `Market_Structure.py`
16. `Market_Validation.py`
17. `Option_Contract.py`
18. `Position_Manager.py`
19. `Setup_Finder.py`
20. `Setup_Manager.py`
21. `Storing_Trade_Into_CSV.py`
22. `Trade_Manager.py`
23. `Trendline.py`
24. `Websocket.py`
25. `Websocket_P_L.py`
26. `Zones.py`
27. `pid.py`

---

## 2. Complete File-to-File Import List (`Importer -> Imported`)

Every internal Python import extracted directly from the production codebase:

```text
Main.py -> Brain.py
Main.py -> Dhan_Authentication.py
Main.py -> FYERS_Authentication.py
Main.py -> Dhan_API
Main.py -> Helper_Functions.py
Main.py -> Logger.py
Main.py -> Position_Manager.py
Main.py -> pid.py

Brain.py -> Entry_Finder.py
Brain.py -> Entry_Validation.py
Brain.py -> Execution.py
Brain.py -> FYERS_Live_Data.py
Brain.py -> Helper_Functions.py
Brain.py -> Market_Analysis.py
Brain.py -> Market_Validation.py
Brain.py -> Option_Contract.py
Brain.py -> Setup_Manager.py
Brain.py -> Trade_Manager.py
Brain.py -> Websocket.py

Market_Analysis.py -> Find_Pivots.py
Market_Analysis.py -> Helper_Functions.py
Market_Analysis.py -> Market_Structure.py
Market_Analysis.py -> Zones.py
Zones.py -> Find_Pivots.py

Setup_Manager.py -> FYERS_Live_Data.py
Setup_Manager.py -> Helper_Functions.py
Setup_Manager.py -> Setup_Finder.py
Setup_Manager.py -> Websocket.py
Setup_Finder.py -> Helper_Functions.py

Entry_Finder.py -> Entry_Validation.py
Entry_Finder.py -> FYERS_Live_Data.py
Entry_Finder.py -> Find_Anchor.py
Entry_Finder.py -> Helper_Functions.py
Entry_Finder.py -> Trendline.py
Entry_Finder.py -> Websocket.py

Entry_Validation.py -> FYERS_Live_Data.py
Entry_Validation.py -> Find_Anchor.py
Entry_Validation.py -> Helper_Functions.py
Entry_Validation.py -> Trendline.py
Find_Anchor.py -> Helper_Functions.py
Trendline.py -> Helper_Functions.py

Execution.py -> Dhan_API.py
Execution.py -> Entry_Validation.py
Execution.py -> FYERS_Live_Data.py
Execution.py -> Option_Contract.py
Execution.py -> Storing_Trade_Into_CSV.py
Execution.py -> Trade_Manager.py

Trade_Manager.py -> Dhan_API.py
Trade_Manager.py -> Option_Contract.py
Trade_Manager.py -> Websocket_P_L.py
Websocket_P_L.py -> Helper_Functions.py

Position_Manager.py -> Dhan_API.py
Position_Manager.py -> FYERS_Live_Data.py

Dhan_API.py -> Helper_Functions.py
FYERS_Live_Data.py -> Helper_Functions.py
Websocket.py -> Helper_Functions.py
```

---

## 3. Hierarchical Ownership Mind Map

High-level module ownership branching outward from `Main.py`:

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'primaryColor': '#0f172a',
    'primaryTextColor': '#ffffff',
    'lineColor': '#94a3b8',
    'cScale0': '#0f172a',
    'cScaleLabel0': '#ffffff',
    'cScale1': '#14532d',
    'cScaleLabel1': '#ffffff',
    'cScale2': '#1e3a8a',
    'cScaleLabel2': '#ffffff',
    'cScale3': '#7c2d12',
    'cScaleLabel3': '#ffffff'
  }
}}%%
mindmap
  root((E0 Price Engine<br/>Main.py))
    Startup & Safety
      pid.py
      Logger.py
      Helper_Functions.py
      Dhan_Authentication.py
      FYERS_Authentication.py
      Dhan_API.py
      Position_Manager.py
        Dhan_API.py
        FYERS_Live_Data.py
    Core Decision Engine (Brain.py)
      Market Structure & Zones
        Market_Analysis.py
          Market_Structure.py
          Find_Pivots.py
          Zones.py
        Market_Validation.py
      Setup Pipeline
        Setup_Manager.py
          Setup_Finder.py
      Entry & Geometry Pipeline
        Entry_Finder.py
          Find_Anchor.py
          Trendline.py
          Entry_Validation.py
      Live Data & Streaming
        Websocket.py
        FYERS_Live_Data.py
    Execution & Trade Lifecycle
      Option_Contract.py
      Execution.py
        Storing_Trade_Into_CSV.py
      Trade_Manager.py
        Websocket_P_L.py
        Dhan_API.py
```

---

## 4. Module Dependency Flowcharts

### 4A. Core Control & Analytical Hierarchy

*Arrow Colors:* **Green** = Startup/Auth · **Blue** = Market Structure · **Purple** = Setup Pipeline · **Amber** = Entry Geometry · **Coral** = Execution & Risk

```mermaid
%%{init: {'flowchart': {'curve': 'linear', 'nodeSpacing': 30, 'rankSpacing': 50}}}%%
flowchart TD
    classDef entry fill:#143625,stroke:#34d399,stroke-width:2px,color:#ffffff;
    classDef core fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#ffffff;

    subgraph SG_Start["Startup & Process Safety"]
        direction TB
        Main["Main.py"]
        pid["pid.py"]
        Logger["Logger.py"]
        Dhan_Authentication["Dhan_Authentication.py"]
        FYERS_Authentication["FYERS_Authentication.py"]
        Position_Manager["Position_Manager.py"]
    end

    Brain["Brain.py (Core Orchestrator)"]

    subgraph SG_Struct["1. Market Structure (1D / 15m)"]
        direction TB
        Market_Analysis["Market_Analysis.py"]
        Market_Validation["Market_Validation.py"]
        Market_Structure["Market_Structure.py"]
        Zones["Zones.py"]
        Find_Pivots["Find_Pivots.py"]
    end

    subgraph SG_Setup["2. Setup Pipeline (15m)"]
        direction TB
        Setup_Manager["Setup_Manager.py"]
        Setup_Finder["Setup_Finder.py"]
    end

    subgraph SG_Entry["3. Entry Geometry (5m + 15m)"]
        direction TB
        Entry_Finder["Entry_Finder.py"]
        Entry_Validation["Entry_Validation.py"]
        Find_Anchor["Find_Anchor.py"]
        Trendline["Trendline.py"]
    end

    subgraph SG_Exec["4. Execution & Active Risk"]
        direction TB
        Execution["Execution.py"]
        Trade_Manager["Trade_Manager.py"]
        Storing_Trade_Into_CSV["Storing_Trade_Into_CSV.py"]
        Websocket_P_L["Websocket_P_L.py"]
    end

    %% Startup (Green: 0-5)
    Main --> pid
    Main --> Logger
    Main --> Dhan_Authentication
    Main --> FYERS_Authentication
    Main --> Position_Manager
    Main --> Brain

    %% Market Structure (Blue: 6-11)
    Brain --> Market_Analysis
    Brain --> Market_Validation
    Market_Analysis --> Market_Structure
    Market_Analysis --> Zones
    Market_Analysis --> Find_Pivots
    Zones --> Find_Pivots

    %% Setup Pipeline (Purple: 12-13)
    Brain --> Setup_Manager
    Setup_Manager --> Setup_Finder

    %% Entry Geometry (Amber: 14-20)
    Brain --> Entry_Finder
    Brain --> Entry_Validation
    Entry_Finder --> Entry_Validation
    Entry_Finder --> Find_Anchor
    Entry_Finder --> Trendline
    Entry_Validation --> Find_Anchor
    Entry_Validation --> Trendline

    %% Execution & Risk (Coral: 21-26)
    Brain --> Execution
    Brain --> Trade_Manager
    Execution --> Entry_Validation
    Execution --> Trade_Manager
    Execution --> Storing_Trade_Into_CSV
    Trade_Manager --> Websocket_P_L

    linkStyle 0,1,2,3,4,5 stroke:#34d399,stroke-width:1.8px;
    linkStyle 6,7,8,9,10,11 stroke:#38bdf8,stroke-width:1.8px;
    linkStyle 12,13 stroke:#a78bfa,stroke-width:1.8px;
    linkStyle 14,15,16,17,18,19,20 stroke:#fbbf24,stroke-width:1.8px;
    linkStyle 21,22,23,24,25,26 stroke:#f87171,stroke-width:1.8px;

    class Main entry
    class Brain core
```

### 4B. Shared Data, Contract & Broker Service Wiring

Isolates every import into shared runtime hubs—highlighting that **`Dhan_API.py` (Green)** is imported exclusively by `Position_Manager.py`, `Execution.py`, and `Trade_Manager.py`.

```mermaid
%%{init: {'flowchart': {'curve': 'linear', 'nodeSpacing': 30, 'rankSpacing': 120}}}%%
flowchart LR
    classDef fyers fill:#0c2d48,stroke:#38bdf8,stroke-width:2px,color:#ffffff;
    classDef ws fill:#2e1065,stroke:#a78bfa,stroke-width:2px,color:#ffffff;
    classDef opt fill:#451a03,stroke:#fbbf24,stroke-width:2px,color:#ffffff;
    classDef dhan fill:#143625,stroke:#34d399,stroke-width:2px,color:#ffffff;

    subgraph Callers["Consuming Modules"]
        direction TB
        Main["Main.py"]
        Position_Manager["Position_Manager.py"]
        Brain["Brain.py"]
        Setup_Manager["Setup_Manager.py"]
        Entry_Finder["Entry_Finder.py"]
        Entry_Validation["Entry_Validation.py"]
        Execution["Execution.py"]
        Trade_Manager["Trade_Manager.py"]
    end

    subgraph Hubs["Shared Service Hubs"]
        direction TB
        FYERS_Live_Data["FYERS_Live_Data.py<br/>(6 dependents)"]
        Websocket["Websocket.py<br/>(3 dependents)"]
        Option_Contract["Option_Contract.py<br/>(3 dependents)"]
        Dhan_API["Dhan_API.py<br/>(4 dependents — Startup & Execution)"]
    end

    %% FYERS_Live_Data (Cyan: 0-5)
    Position_Manager --> FYERS_Live_Data
    Brain --> FYERS_Live_Data
    Setup_Manager --> FYERS_Live_Data
    Entry_Finder --> FYERS_Live_Data
    Entry_Validation --> FYERS_Live_Data
    Execution --> FYERS_Live_Data

    %% Websocket (Purple: 6-8)
    Brain --> Websocket
    Setup_Manager --> Websocket
    Entry_Finder --> Websocket

    %% Option_Contract (Amber: 9-11)
    Brain --> Option_Contract
    Execution --> Option_Contract
    Trade_Manager --> Option_Contract

    %% Dhan_API (Green: 12-15)
    Main --> Dhan_API
    Position_Manager --> Dhan_API
    Execution --> Dhan_API
    Trade_Manager --> Dhan_API

    linkStyle 0,1,2,3,4,5 stroke:#38bdf8,stroke-width:1.8px;
    linkStyle 6,7,8 stroke:#a78bfa,stroke-width:1.8px;
    linkStyle 9,10,11 stroke:#fbbf24,stroke-width:1.8px;
    linkStyle 12,13,14,15 stroke:#34d399,stroke-width:2px;

    class FYERS_Live_Data fyers
    class Websocket ws
    class Option_Contract opt
    class Dhan_API dhan
```

---

[← Back to System Architecture](ARCHITECTURE.md) · [Next: Risk & Execution Engineering →](RISK_AND_EXECUTION.md)
