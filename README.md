# STRAT Trading Bot | Market Analytics & Automation

**Independent Python engineering project** · Market data processing · Quantitative analytics · Event-driven notifications

A database-backed research and decision-support application that automates the detection of market price-action patterns, enriches signals with options analytics and contextual indicators, and delivers structured alerts through Discord.

This project demonstrates my approach to solving a data-intensive problem through modular software design, external data integration, scheduled workflows, analytical modeling, and historical outcome tracking.

> **Repository scope:** This is a public technical showcase. The underlying application source code remains private. The documentation describes the system's design and documented capabilities; it does not establish independently verified trading performance.

## Overview

Manual market monitoring requires collecting data, identifying patterns, evaluating context, and recording results consistently. This application brings those activities into a repeatable analytical pipeline, with a persistent record of detected signals for subsequent evaluation.

| Capability | Technical contribution |
| --- | --- |
| Pattern recognition | Rule-based classification of candlesticks and detection of STRAT sequences |
| Data integration | Retrieval of market data and options-chain information |
| Quantitative analytics | Black–Scholes-based calculations of options sensitivities when inputs are available |
| Workflow automation | Scheduled scans, market-session checks, and manual Discord controls |
| Data persistence | SQLite-backed signal logging and historical outcome tracking |
| Decision support | Contextual indicators, historical confidence grades, and structured notifications |
| Visualization | Optional annotated candlestick charts |

## System architecture

The following diagram presents the application's high-level documented workflow, not proprietary implementation details.

```mermaid
flowchart TD
    A["APScheduler / manual Discord trigger"] --> B["Market session checks"]
    B -->|Eligible session| C["Market data and options chains"]
    C --> D["Python analytics and pattern detection"]
    D --> E["Options metrics and contextual indicators"]
    E --> F["Signal record and research levels"]
    F --> G[("SQLite signal history")]
    G --> H["Historical confidence grading"]
    F --> H
    H --> I["Alert formatting and optional chart"]
    I --> J["Discord notifications"]
    K["Scheduled outcome tracking"] --> G
    C --> K
```

### Processing workflow

1. A scheduled or manual trigger initiates a scan, subject to market-session rules.
2. Recent 15-minute price data is retrieved and evaluated for supported candle sequences.
3. Options-chain metrics and additional contextual indicators enrich the detected pattern.
4. Signal details are logged, and historical outcomes inform the confidence grade.
5. A structured alert, optionally accompanied by a chart, is delivered to Discord.
6. A separate outcome-tracking workflow records subsequent observations for later analysis.

## Core functionality

### Market pattern detection

- Classifies candles as inside (1), directional (2u / 2d), or outside (3).
- Detects documented sequences including 2-1-2, 3-1-2, 1-2-2, 2-2, and 3-2-2.
- Evaluates recent 15-minute price action and labels the direction of detected patterns.

### Options and contextual analytics

- Retrieves nearby options-chain data, including bid, ask, open interest, volume, and implied volatility.
- Calculates delta, theta, gamma, and vega using Black–Scholes modeling when the required inputs are available.
- Adds contextual observations such as relative volume, one-hour trend, reference-market correlation, earnings proximity, and Fibonacci confluence.
- Includes underlying-price-based research levels in the structured alert.

### Persistence and historical evaluation

- Records detected signals in SQLite.
- Tracks subsequent observations at 15, 30, and 45 minutes and at 1, 2, and 4 hours.
- Captures closing prices and intrabar highs and lows for retrospective evaluation.
- Assigns confidence grades (A+ through C+) based on historical pattern and ticker outcomes, with an extensible quality component.

Confidence grades are historical research indicators, not calibrated probabilities or guarantees of future results.

### Automation and interface

- Scheduled scanning during supported market sessions.
- Market-hours, holiday, weekend, and early-close logic.
- Manual signal checks through Discord.
- Example commands for test alerts and statistical summaries: `!test` and `!stats`.
- Optional chart rendering highlighting the detected candle sequence.

## Example output

The existing application screenshot illustrates the format of a Discord research alert. It is an example of the interface, not evidence of profitability.

<img width="480" alt="Example STRAT market analytics alert displayed in Discord" src="https://github.com/user-attachments/assets/103fd318-15e6-4c19-85a4-761561595ffa" />

## Technology stack

| Layer | Technologies |
| --- | --- |
| Application logic | Python |
| Market data | yfinance |
| Data processing | pandas, pandas_ta |
| Quantitative modeling | py_vollib, Black–Scholes |
| Database | SQLite |
| Scheduling | APScheduler |
| Messaging and controls | discord.py |
| Visualization | Matplotlib, mplfinance |
| Calendar and timezone handling | holidays, pytz |

## Engineering considerations

- **Separation of concerns:** The documented workflow distinguishes data retrieval, analytical logic, persistence, outcome evaluation, and notifications.
- **Repeatability:** Scheduled scans and structured records support consistent research workflows.
- **Data availability:** Market data and model calculations depend on the quality, completeness, and timeliness of external inputs.
- **Maintainability:** Historical records provide a basis for evaluating configuration changes and refining analytical rules.
- **Intellectual property:** The public showcase intentionally excludes proprietary source code and implementation details.

## Development roadmap

The following items are proposed improvements, not claims of completed functionality.

- Multi-timeframe confirmation and expanded contextual analysis.
- Refined research-level and confidence-scoring logic.
- Improved market-data provider reliability.
- Expanded Discord controls and reporting.
- Additional documentation, validation, and reproducible testing.

The existing documentation also describes an optional weekly configuration optimizer; its current execution status has not been established in this showcase.

## Professional relevance

This independent project complements my enterprise software implementation and technology consulting experience by demonstrating practical capabilities in:

**Python development · Systems integration · Database-backed applications · Data analytics · Process automation · Technical documentation · Solution architecture**

## Source code & demonstrations

The full application source code is private. Recruiters and potential collaborators are welcome to contact me to discuss the architecture or request an appropriate demonstration.

- [LinkedIn — Clarence Burnett](https://www.linkedin.com/in/clarence-burnett/)
- [GitHub — DonClaro](https://github.com/DonClaro)
- [Discord community](https://discord.gg/szXvcmYA)

---

**Disclaimer:** This application is an independent educational and research project. It does not provide personalized financial advice. Market data may be incomplete or delayed, and historical observations do not guarantee future performance.
