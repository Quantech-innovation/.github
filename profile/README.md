# Quantech Innovation

**Trading systems and automation software.** One developer, in Islamabad.

I am **Arslan Mehmood** — aerospace engineering background, trading since 2021, and working as a
developer since 2025. I work in Python, TypeScript, MQL5, NinjaScript and Pine Script, and I use
Claude and OpenAI Codex every day.

---

## Start here

**[crypto-trading-bots](https://github.com/Quantech-innovation/crypto-trading-bots)** — six trading
and analytics projects in one repository. About 49,000 lines of TypeScript and Python across 109
test files. Every project runs end to end in paper mode from a single command, with no API keys and
no network access, so you can watch it work before reading a line of it.

If you would rather judge the code than the description, start with
[`03-stoploss-guardian-bot`](https://github.com/Quantech-innovation/crypto-trading-bots/tree/main/03-stoploss-guardian-bot):
`Decimal` money throughout, an injected clock so the tests are deterministic, scripted feed and
executor doubles, and 149 tests that run in under four seconds.

---

## What is in this organisation, honestly

Two kinds of repository live here, and it is worth knowing which is which before you click.

**Source code you can read and run**

- **[crypto-trading-bots](https://github.com/Quantech-innovation/crypto-trading-bots)** — the real
  one. 369 source files, six projects, 624 tests, all runnable offline. Start here.
- **[pine-script-v6-toolkit](https://github.com/Quantech-innovation/pine-script-v6-toolkit)** — a
  single Pine v6 indicator: FVG and liquidity-sweep detection.

**Write-ups with screenshots, and no source**

Three repositories document systems I built for clients. The code belongs to the client, so it is
not here — an options-flow ML workstation, an MT5 dual-account trade copier, and a sniper EA for
MT5. The READMEs explain the design and the screenshots show them running, but you will not find a
`.py` or an `.mq5` file in them.

I would rather say that plainly than have you find out by opening them.

**Archived**

Everything else is archived. They were short write-ups of client work with no code behind them, and
a page of those does nobody any good. GitHub marks them as archived, which is what they are.

More of my own work will move into the first group over time. The client work will not, and should
not.

---

## How I work

**Tech geek, AI-first.** Claude and OpenAI Codex daily, both on their top paid plans. I follow
open-source AI closely and try new models and agent tooling as soon as they come out.

**Engineer's habits.** My aerospace engineering training shows in how I work: I measure and verify
before I trust a result. A backtest of mine has to match the trading platform trade for trade, and
when it does not, the backtest is what is wrong.

**Patience, discipline and risk management.** Trading taught me to follow written rules — position
size, stops, daily loss limits — and to wait. I build the same rules into the systems I ship.

**I automate everything.** If I do something twice, I script it: scrapers, alerting, data
pipelines, AI research agents, and a pipeline that turned my trading lessons into 27 videos.

**Fast problem solver.** People bring me broken systems. I found and fixed 16 separate issues in
one gold Expert Advisor, and traced a data flood that was freezing another.

**Quick learner across fields.** Aerospace engineering, CAD and fabrication, then trading,
teaching, digital marketing and SEO, then software. I taught myself MQL5, NinjaScript, Pine Script
and Python trading systems.

**Always up to date.** I follow world news, macro data and the leading companies in finance, tech
and AI every day, because trading demands it.

**Teacher and people person.** A patient teacher — four cohorts, 50+ students. I built and ran a
trading-education community from 2021 to 2025 and grew it through social media. I deal with
students and clients daily, in English and Urdu.

**Hard-working.** I run the studio, teach, and trade at the same time, and I work US client hours
from Pakistan.

---

## 🗺️ Full Trading Ecosystem Architecture

```mermaid
graph TB
  subgraph DATA["🌐 Data & Intelligence Layer"]
    FF[Forex Factory\nEconomic Calendar] --> PW[Playwright Scraper\nCloudflare Bypass]
    CB[Central Banks\nPolicy Feeds] --> PW
    PW --> SQ[(Quantech SQLite Vault\n1.2+ Years · 8 Currencies)]
    AI[Claude MCP\nSchema Validation] --> SQ
  end

  subgraph DASH["📊 Intelligence Dashboard"]
    SQ --> REST[FastAPI REST Server]
    REST --> QD[React SPA\nQuant Dashboard]
    REST --> CS[Currency Strength\nEngine]
    REST --> EV[Economic Events\nTimeline]
  end

  subgraph EXEC["⚡ Execution Layer"]
    TV[TradingView\nPine Script v6] --> WH[FastAPI Webhook\nBridge Server]
    WH --> MT5[MetaTrader 5\nTerminal]
    WH --> NJ[NinjaTrader 8\nPlatform]
    MT5 --> EA[MQL5\nExpert Advisor]
    NJ --> NS[NinjaScript\nStrategy Engine]
  end

  subgraph AUTO["🤖 Automation Layer"]
    N8N[n8n\nWorkflow Engine] --> GWS[Google Workspace\nSheets · Drive · GCP]
    N8N --> TG[Telegram · Slack\nAlert Delivery]
    ZAP[Zapier\nWebhooks] --> CRM[CRM Systems\nHubSpot · Salesforce]
  end

  DASH --> EXEC
  DATA --> AUTO
  EXEC --> AUTO

  style DATA fill:#0d2137,stroke:#00d4ff,color:#fff
  style DASH fill:#1a0a2e,stroke:#9b59b6,color:#fff
  style EXEC fill:#1a0d00,stroke:#f39c12,color:#fff
  style AUTO fill:#0a1f0a,stroke:#00ff88,color:#fff
```

---

## ⚡ Trading Automation — Core Specialty

My core strength is **end-to-end trading automation** — taking a strategy from concept to live execution with zero manual intervention. I build the full chain: signal generation, risk management, execution routing, and real-time monitoring.

### Signal → Execution Pipeline

```mermaid
sequenceDiagram
  participant PS as Pine Script v6
  participant AL as TradingView Alert
  participant FA as FastAPI Bridge
  participant RM as Risk Manager
  participant MT as MT5 Terminal
  participant EA as MQL5 Expert Advisor
  participant TG as Telegram Monitor

  PS->>AL: Condition Triggered
  AL->>FA: POST Webhook (JSON Payload)
  FA->>RM: Validate Signal + Schema
  RM->>RM: Calculate Position Size
  RM->>MT: Route Execution Command
  MT->>EA: EA Handler Receives Order
  EA->>EA: Place Order + SL + TP
  EA->>TG: Execution Confirmed
  TG-->>FA: Loop Monitoring Active
```

### Automation Capabilities

**TradingView → MT5 Bridge**
Custom Python/FastAPI WebSocket bridge servers routing Pine Script alerts to MT5 terminals in milliseconds with built-in retry logic and execution confirmation

**Multi-Platform Signal Distribution**
Single strategy broadcasting simultaneously to MT5, NinjaTrader, Telegram, and Google Sheets through one unified FastAPI server

**Risk Management Engine**
Automated position sizing based on account equity, max drawdown limits, daily loss caps, and prop firm compliance — fully configurable per account

**Live Execution Monitoring**
Real-time dashboard showing open positions, PnL, drawdown status, and alert logs across all connected terminals simultaneously

---

## 📐 Pine Script v6 — TradingView Systems

Pine Script v6 indicators and strategies across SMC/ICT, divergence, price action and quantitative models.

### Indicator Architecture

```mermaid
flowchart TD
  subgraph INPUT["📥 Market Data"]
    OHLCV[OHLCV Price Data]
    VOL[Volume Data]
    MTF[Multi-Timeframe\nRequest]
  end

  subgraph CALC["⚙️ Calculation Engine"]
    LIQ[Liquidity Sweep\nDetection]
    DIV[Triple Divergence\nHER · GER · RSI]
    BOS[BOS · CHoCH\nStructure Analysis]
    SMC[Order Block\nFair Value Gap]
    OHLCV & VOL & MTF --> LIQ & DIV & BOS & SMC
  end

  subgraph SIGNAL["🎯 Signal Layer"]
    LIQ & DIV & BOS & SMC --> CONF[Confirmation Engine]
    CONF --> ENTRY[Entry Signal\n+ SL/TP Levels]
    CONF --> ALERT[Alert Trigger]
  end

  subgraph OUTPUT["📤 Output"]
    ENTRY --> VIZ[Visual Labels\n+ Zone Boxes]
    ALERT --> WH2[Webhook →\nFastAPI Bridge]
    VIZ & WH2 --> DASH3[Dashboard Overlay]
  end

  style INPUT fill:#0d2137,stroke:#00d4ff,color:#fff
  style CALC fill:#0a1f0a,stroke:#00ff88,color:#fff
  style SIGNAL fill:#1a0d00,stroke:#f39c12,color:#fff
  style OUTPUT fill:#1a0a2e,stroke:#9b59b6,color:#fff
```

**What I Build**
- Smart Money Concepts — Order Blocks, FVG, BOS, CHoCH, Inducement zones
- Liquidity sweep detection with triple divergence confirmation
- Multi-timeframe state machine indicators across combo pairs
- RSI divergence systems with precise sweep-enforcement logic
- Session overlays, No Trade Zone detection, Switch logic
- Multi-pattern candlestick detection with SL/TP projection
- Full strategy backtesting with commission and slippage modeling
- Screeners scanning multiple assets simultaneously

---

## 🤖 MT5 Expert Advisors — MQL5

MQL5 Expert Advisors and trading tools, run on prop-firm accounts, my own accounts and client live environments.

### EA Internal Architecture

```mermaid
flowchart TD
  subgraph RECV["📡 Signal Reception"]
    WH3[Webhook Listener]
    IND[Internal Indicator]
    WH3 & IND --> PARSE[Signal Parser\n+ Validator]
  end

  subgraph RISK["🛡️ Risk Engine"]
    PARSE --> DD[Max Drawdown\nChecker]
    DD --> SZ[Position Size\nCalculator]
    SZ --> NEWS[News Filter\nHigh Impact]
    NEWS --> SESS[Session Filter\nLondon · NY · Asia]
  end

  subgraph EXEC2["⚡ Execution"]
    SESS --> ORD[Order Placement\nMarket · Limit · Stop]
    ORD --> SL[Stop Loss\nPlacement]
    SL --> TP[Take Profit\nMultiple Targets]
    TP --> TRAIL[Trailing Stop\nManagement]
  end

  subgraph MON["📊 Monitoring"]
    TRAIL --> LOG[Trade Logger]
    LOG --> TG2[Telegram\nAlerts]
  end

  style RECV fill:#0d2137,stroke:#00d4ff,color:#fff
  style RISK fill:#0a1f0a,stroke:#00ff88,color:#fff
  style EXEC2 fill:#1a0d00,stroke:#f39c12,color:#fff
  style MON fill:#1a0a2e,stroke:#9b59b6,color:#fff
```

**EA Capabilities**
- Webhook and internal indicator signal reception
- Multi-layer risk — equity protection, daily limits, prop firm compliance
- News filter pausing during high-impact economic events
- Session-based execution filters — London, New York, Asian
- Multi-target take profit with partial close logic
- Real-time Telegram alerts with full trade summary

---

## 📊 NinjaTrader 8 — NinjaScript Systems

NinjaScript indicators and strategies: multi-timeframe systems, order-flow tooling and volume analysis.

**Specialisations**
- Multi-timeframe combo systems — D1+H4, H4+H1, H1+M15 state machines
- Indication / Correction / Continuation phase detection
- No Trade Zone logic and Switch detection
- Order flow integration — volume delta, footprint chart overlays
- Liquidity Sweep + Order Flow Absorption tools

---

## 📊 Macroeconomic Intelligence Platform

An internal macro platform: a dashboard over 8 major currencies, built on about 1.2 years of continuously collected economic-calendar data. The data volume is a fact about the database, not a performance claim.

### Data Pipeline

```mermaid
flowchart LR
  subgraph SRC["🌐 Sources"]
    A[Forex Factory] --> C[Playwright\n4-Worker Parallel\nQueue]
    B[Central Banks] --> C
  end

  subgraph ETL["⚙️ ETL Pipeline"]
    C --> D[Raw JSON Files]
    D --> E[build_data_vault.py]
    E --> F[Auto Schema\nHealer]
    F --> G[viewgen.py\nSQL Compiler]
  end

  subgraph STORE["🗄️ Vault"]
    G --> I[(SQLite Database\n1.2+ Years\n8 Currencies)]
  end

  subgraph API["🚀 Serve"]
    I --> J[FastAPI REST]
    J --> K[React SPA\nDashboard]
    J --> L[External API\nConsumers]
  end

  style SRC fill:#0d2137,stroke:#00d4ff,color:#fff
  style ETL fill:#0a1f0a,stroke:#00ff88,color:#fff
  style STORE fill:#1a0a2e,stroke:#9b59b6,color:#fff
  style API fill:#1a0d00,stroke:#f39c12,color:#fff
```

- ✅ 8 Major Currencies — USD, EUR, GBP, JPY, AUD, CAD, CHF, NZD
- ✅ 1.2+ Years of historical fundamental data
- ✅ Self-healing SQLite schema with automatic migration engine
- ✅ 10x parallel scrapers with Cloudflare bypass
- ✅ Production React SPA with live currency strength analysis
- ✅ FastAPI REST open for downstream integration

---

## 🤖 AI Agents & Workflow Automation

### Automation Architecture

```mermaid
flowchart TD
  subgraph INPUTS["📥 Inputs"]
    A[Market Alerts]
    B[Email · Slack]
    C[Webhooks · APIs]
    D[Documents · PDFs]
  end

  subgraph MODELS["🧠 AI Models"]
    E[Claude Sonnet\nMCP Servers]
    F[GPT-4o\nFunction Calling]
    G[Gemini Flash\nMultimodal]
  end

  subgraph ORCH["⚙️ Orchestration"]
    H[n8n Engine]
    I[FastAPI Agents]
    J[Zapier Connectors]
  end

  subgraph OUTPUTS["📤 Actions"]
    K[Telegram · WhatsApp]
    L[Google Sheets Reports]
    M[MT5 Execution]
    N[CRM · HubSpot Sync]
  end

  INPUTS --> ORCH
  ORCH <--> MODELS
  ORCH --> OUTPUTS

  style INPUTS fill:#0d2137,stroke:#00d4ff,color:#fff
  style MODELS fill:#0a1f0a,stroke:#00ff88,color:#fff
  style ORCH fill:#1a0d00,stroke:#f39c12,color:#fff
  style OUTPUTS fill:#1a0a2e,stroke:#9b59b6,color:#fff
```

---

## On-chain and crypto

Solana and EVM work: swap decoding straight from balance changes rather than per-DEX instruction
parsing, wallet copy-trading with a replay backtester, multi-chain stop-loss and take-profit
automation for tokens that have no order book, and pump.fun token and wallet analytics with an
Anchor event decoder.

All of it is in the
[crypto-trading-bots](https://github.com/Quantech-innovation/crypto-trading-bots) repository, and
all of it runs offline in paper mode so you can see it work without connecting an account.

---

## A note on numbers

I do not publish win rates, returns, Sharpe ratios or a count of systems delivered.

Results depend on the account, the broker, the symbol and the period, and a performance number
without its conditions is worth nothing — the first thing a good engineer asks about a backtest is
what it left out. Where a repository of mine shows results, it states whether the data is synthetic
and what the figures do not establish.

If you want evidence, read the tests and run the demos. They are built to be run.

---

## Get in touch

Open to full-time roles, and available for trading-systems and automation work.

- **Email** — [contact@quantechinnovation.com](mailto:contact@quantechinnovation.com)
- **LinkedIn** — [arslanmehmoodcryptonauticx](https://www.linkedin.com/in/arslanmehmoodcryptonauticx/)
- **Code** — the repositories on this page

Based in Islamabad, Pakistan (UTC+5). I work US and European hours when a project needs it.

