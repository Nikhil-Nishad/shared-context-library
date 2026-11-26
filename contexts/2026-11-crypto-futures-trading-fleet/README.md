# Context: Freqtrade Binance Futures High-Compounding Strategy Fleet

> **Context Identifier:** `2026-11-crypto-futures-trading-fleet`  
> **Domain / Category:** Quantitative Trading / Algorithmic Finance / Crypto Derivatives  
> **Execution Core:** Freqtrade `2026.11-dev-585578aee` | CCXT `4.5.94` | Python `3.14.2` / `3.12+`  
> **Target Exchange:** Binance USDⓈ-M Futures (Isolated Margin, 3x Leverage)  
> **Primary Documentation:** [FILE_INDEX.md](./FILE_INDEX.md) | [Global Library README](../../README.md)  

---

## 1. Context Overview

### A. What This Context Is About
This context encapsulates the complete quantitative research cycle, empirical tournament backtesting, forensic audit, portfolio compounding simulations, and deployment readiness for an algorithmic trading bot fleet operating on **Binance USDⓈ-M Futures**. The research was conducted using high-resolution historical tick data (1-year testing window, 1h strategy candles, with 5m and 1m intra-bar execution detail) starting from a retail initial wallet of **$50.00 USDT** under a 3x isolated margin regime.

### B. Purpose & Core Goals
The primary purpose of this context library is to provide AI coding agents, quantitative analysts, and automated execution assistants with verified, reproducible domain knowledge regarding:
1. **The 339-Strategy Tournament:** Empirical ranking of 339 distinct quantitative strategy classes evaluated across a 50-pair Binance Futures universe.
2. **Intra-Bar High-Resolution Validation:** 1-minute execution detail audit across 1, 2, and 3 slots for top finalists, exposing and solving the *Correlation Cascade* phenomenon.
3. **Forensic Discrepancy Resolution:** Definitive archival proof resolving historical trade count and profit discrepancies between 5-pair and 10-pair backtest runs.
4. **Micro-Trailing Stop Dynamics:** Mathematical confirmation of why trailing ratchets at `+0.74%` gain with `0.298%` offsets generate win rates $>90\%$ with a $+16\%$ safety margin above the break-even threshold.
5. **Live Fleet Health & Isolation:** Forensic read-only audit of 3 live running bots on an Oracle Ampere1 VPS and the launch configuration for 2 local paper-trading champion bots.

### C. Background & Problem Statement
Prior to this research cycle, quantitative bot deployment was hindered by:
- Historical trade count contradictions (1,021 trades vs 1,624 trades for baseline Bot A).
- Unrealistic offline compounding models ($50 \to \$49,000$) that failed to model exchange minimum notional filters, cash cushion depletion, and intrahour liquidation risks.
- Drawdown spikes during altcoin market downturns caused by multi-slot position concurrency.

This context provides the standardized configuration contract, data ledgers, and forensic evidence that solved these challenges.

---

## 2. Objectives & AI Assistant Mission

### A. User Objectives
The user seeks to maintain, evaluate, backtest, and deploy high-probability, low-drawdown algorithmic trading strategies for Binance Futures with mathematical rigor, strict risk bounding, and zero hallucination.

### B. What an AI Assistant Is Expected to Help With
When loaded with this context, an AI assistant is expected to:
1. **Analyze Strategy Mechanics:** Explain entry signals, indicators, and micro-trailing stop dynamics for champion models (e.g., `B18_KcWidth_Trail298_WideRsi`, `Altcoin_EmaTrend_AtrFilter_Trail300`).
2. **Formulate Backtest & Optimization Commands:** Provide exact, syntax-accurate Freqtrade CLI commands for backtesting, hyperopt, and paper trading without guessing flags or parameters.
3. **Audit Risk & Compounding:** Evaluate capital allocation models, cash cushion ratios, and margin requirements against Binance exchange constraints.
4. **Synthesize Findings:** Answer quantitative queries regarding win rates, Calmar/Sharpe/Sortino ratios, max drawdowns, and out-of-sample stability by citing exact rows and columns from `datasets/`.
5. **Ensure Operational Safety:** Never suggest commands that would disrupt running live production processes or mutate isolated paper-trading databases.

### C. Critical Operational Constraints
- **Leverage Limit:** Strictly **3.0x isolated leverage**. Higher leverage (3.3x–4.0x) triggers early wicks and stopouts, increasing trade losses by $35\%–75\%$ and collapsing net returns.
- **Capital Allocation:** Dynamic equity allocation capped at **20% initial margin** ($10 USDT on a $50 wallet), strictly maintaining an **80% liquid cash cushion** ($40 USDT).
- **Exchange Compliance:** Minimum notional position size must remain $\ge \$5.00$ USDT at all times. A $10 stake $\times$ 3x leverage = **$30.00 notional**, providing a **6.0x safety buffer**.
- **Concurrency Guardrail:** Strictly **1 concurrent slot (`max_open_trades = 1`)** per bot. Crypto assets share correlation $r > 0.85$ with Bitcoin; running 2 or 3 slots causes simultaneous stopouts during intra-day flash crashes, tripling drawdown from $5.6\%$ to $22.8\%$.

---

## 3. Available Files & Directory Structure

```
contexts/2026-11-crypto-futures-trading-fleet/
├── README.md                                          # This master context guide
├── FILE_INDEX.md                                      # Detailed registry & CSV schemas
├── instructions/
│   ├── prompt.md                                      # Master research execution logs & prompts
│   ├── FINAL_BACKTEST_CONFIGURATION_EXPLANATION.md    # Standardized backtesting contract & risk rules
│   └── setup.ps1                                      # PowerShell Freqtrade automated environment setup
├── documents/
│   ├── FLEET_OVERVIEW.md                              # Original fleet catalog, top champions & dashboard sync
│   ├── PAPER_TRADING_READINESS.md                     # 2-bot paper-trading launch specifications & checklists
│   ├── REPRODUCIBILITY_MANIFEST.json                  # Environment specs, versions, hashes, and CLI commands
│   ├── Dockerfile                                     # Production container build specification
│   ├── pyproject.toml                                 # Python packaging, dependency definitions & build metadata
│   ├── .pre-commit-config.yaml                        # Quality gates, linting & formatting hooks
│   ├── freqtrade.gitignore                            # Upstream Freqtrade gitignore patterns
│   └── requirements*.txt                              # Core, dev, FreqAI, hyperopt, and plot dependencies
├── datasets/
│   ├── STRATEGY_CATALOG.csv                           # AST-parsed inventory of 344 quantitative strategy classes
│   ├── STAGE_1_5M_TOURNAMENT_RESULTS.csv              # Full 339-strategy 5m tournament results across 50 pairs
│   ├── STAGE_2_1M_TOURNAMENT_RESULTS.csv              # 1m execution detail multi-slot (1, 2, 3 slots) tournament
│   ├── STAGE_3_FINALISTS_MONTHLY_RESULTS.csv          # Monthly performance breakdown slices for top 5 finalists
│   ├── BREAKEVEN_EXPECTANCY_ANALYSIS.csv              # Mathematical break-even win rate, gap %, and expectancy
│   ├── COMPOUNDING_PORTFOLIO_COMPARISON.csv           # 30 chronological compounding simulations across 5 models
│   └── WALK_FORWARD_OOS_RESULTS.csv                   # Out-of-sample walk-forward stress tests (Deflated Sharpe)
└── reports/
    ├── MASTER_FINAL_RESEARCH_REPORT.md                # 12-phase technical research and system validation report
    └── EXISTING_BOTS_READ_ONLY_AUDIT.md               # Forensic read-only audit of 3 live bots on Oracle VPS
```

---

## 4. Recommended Reading Order for AI Agents

To minimize token usage while achieving deep technical context, read in this sequence:

1. **Orientation:** [`README.md`](./README.md) *(this file)* — Grasp the domain, operating constraints, and tournament scope.
2. **Schema & Inventory:** [`FILE_INDEX.md`](./FILE_INDEX.md) — Review the file dictionary and column schemas before reading raw tables.
3. **Execution Rules & Contract:** [`instructions/FINAL_BACKTEST_CONFIGURATION_EXPLANATION.md`](./instructions/FINAL_BACKTEST_CONFIGURATION_EXPLANATION.md) — Learn the exact margin, leverage, fee, slippage, and candle parameters.
4. **Primary Research Report:** [`reports/MASTER_FINAL_RESEARCH_REPORT.md`](./reports/MASTER_FINAL_RESEARCH_REPORT.md) — Review executive findings, correlation cascade analysis, and leaderboard rankings.
5. **Key Datasets:**
   - [`datasets/STAGE_1_5M_TOURNAMENT_RESULTS.csv`](./datasets/STAGE_1_5M_TOURNAMENT_RESULTS.csv) — Inspect 339-strategy ranking.
   - [`datasets/STAGE_2_1M_TOURNAMENT_RESULTS.csv`](./datasets/STAGE_2_1M_TOURNAMENT_RESULTS.csv) — Inspect 1m execution and slot concurrency impact.
   - [`datasets/BREAKEVEN_EXPECTANCY_ANALYSIS.csv`](./datasets/BREAKEVEN_EXPECTANCY_ANALYSIS.csv) — Verify mathematical margin of safety.
   - [`datasets/WALK_FORWARD_OOS_RESULTS.csv`](./datasets/WALK_FORWARD_OOS_RESULTS.csv) — Inspect out-of-sample validation.
6. **Live Operations & Deployment:**
   - [`documents/PAPER_TRADING_READINESS.md`](./documents/PAPER_TRADING_READINESS.md) — Review candidate configurations for Paper Bot 1 & 2.
   - [`reports/EXISTING_BOTS_READ_ONLY_AUDIT.md`](./reports/EXISTING_BOTS_READ_ONLY_AUDIT.md) — Review VPS live bot audit.
   - [`documents/REPRODUCIBILITY_MANIFEST.json`](./documents/REPRODUCIBILITY_MANIFEST.json) — Verify exact execution commands and environment checksums.

---

## 5. Important Notes, Assumptions & Known Limitations

1. **Historical Discrepancy Reconciliation:**
   - **Bot A (5 Major Pairs):** 1,021 trades, `+$14.61` USDT net profit, 14.57% max drawdown.
   - **Bot A (10 Major + Altcoin Pairs):** 1,624 trades, `+$76.43` USDT net profit, 5.13% max drawdown.
   - *Conclusion:* Both were authentic native Freqtrade runs using 1m detail with 1 slot. Expanding the universe allowed the bot to find high-probability breakout setups when majors consolidated.
2. **Modeled Friction vs. Live Execution:**
   - Backtests model a **0.05% taker entry fee + 0.05% taker exit fee + 0.05% slippage** (total 0.15% per round trip, equivalent to 0.45% margin ROI at 3x leverage).
   - In live execution, VIP fee tiers or BNB fee deductions will lower this friction, slightly improving live expectancy.
3. **The Micro-Trailing Stop Dynamic:**
   - Micro-trailing stops activate when profit reaches `+0.74%` price gain (+2.22% margin ROI) with a `0.298%` trailing distance.
   - This ratchet locks in $+0.298\%$ to $+0.44\%$ net gain before sudden pullbacks, elevating win rates above $90\%$.
4. **Environment Requirements:**
   - Python 3.12, 3.13, or 3.14 (3.14.2 verified).
   - TA-Lib C-library binary required.
   - CCXT version $\ge 4.5.76$ (4.5.94 tested).
   - Freqtrade 2026.11-dev core.

---

## 6. Direct File Links

| Subdirectory | Component | Description | Relative Link |
| :--- | :--- | :--- | :--- |
| **Root** | `FILE_INDEX.md` | Master file index & schemas | [FILE_INDEX.md](./FILE_INDEX.md) |
| **Instructions** | `FINAL_BACKTEST_CONFIGURATION_EXPLANATION.md` | Backtesting contract | [instructions/FINAL_BACKTEST_CONFIGURATION_EXPLANATION.md](./instructions/FINAL_BACKTEST_CONFIGURATION_EXPLANATION.md) |
| **Instructions** | `prompt.md` | Master prompt log | [instructions/prompt.md](./instructions/prompt.md) |
| **Instructions** | `setup.ps1` | Environment installer | [instructions/setup.ps1](./instructions/setup.ps1) |
| **Reports** | `MASTER_FINAL_RESEARCH_REPORT.md` | Final research report | [reports/MASTER_FINAL_RESEARCH_REPORT.md](./reports/MASTER_FINAL_RESEARCH_REPORT.md) |
| **Reports** | `EXISTING_BOTS_READ_ONLY_AUDIT.md` | VPS bot forensic audit | [reports/EXISTING_BOTS_READ_ONLY_AUDIT.md](./reports/EXISTING_BOTS_READ_ONLY_AUDIT.md) |
| **Datasets** | `STAGE_1_5M_TOURNAMENT_RESULTS.csv` | 339-strategy results | [datasets/STAGE_1_5M_TOURNAMENT_RESULTS.csv](./datasets/STAGE_1_5M_TOURNAMENT_RESULTS.csv) |
| **Datasets** | `STAGE_2_1M_TOURNAMENT_RESULTS.csv` | 1m detail multi-slot results | [datasets/STAGE_2_1M_TOURNAMENT_RESULTS.csv](./datasets/STAGE_2_1M_TOURNAMENT_RESULTS.csv) |
| **Datasets** | `STAGE_3_FINALISTS_MONTHLY_RESULTS.csv` | Monthly breakdown | [datasets/STAGE_3_FINALISTS_MONTHLY_RESULTS.csv](./datasets/STAGE_3_FINALISTS_MONTHLY_RESULTS.csv) |
| **Datasets** | `STRATEGY_CATALOG.csv` | Strategy class inventory | [datasets/STRATEGY_CATALOG.csv](./datasets/STRATEGY_CATALOG.csv) |
| **Datasets** | `BREAKEVEN_EXPECTANCY_ANALYSIS.csv` | Breakeven analysis | [datasets/BREAKEVEN_EXPECTANCY_ANALYSIS.csv](./datasets/BREAKEVEN_EXPECTANCY_ANALYSIS.csv) |
| **Datasets** | `COMPOUNDING_PORTFOLIO_COMPARISON.csv` | Compounding comparison | [datasets/COMPOUNDING_PORTFOLIO_COMPARISON.csv](./datasets/COMPOUNDING_PORTFOLIO_COMPARISON.csv) |
| **Datasets** | `WALK_FORWARD_OOS_RESULTS.csv` | Out-of-sample results | [datasets/WALK_FORWARD_OOS_RESULTS.csv](./datasets/WALK_FORWARD_OOS_RESULTS.csv) |
| **Documents** | `FLEET_OVERVIEW.md` | Original fleet catalog | [documents/FLEET_OVERVIEW.md](./documents/FLEET_OVERVIEW.md) |
| **Documents** | `PAPER_TRADING_READINESS.md` | Paper trading setup | [documents/PAPER_TRADING_READINESS.md](./documents/PAPER_TRADING_READINESS.md) |
| **Documents** | `REPRODUCIBILITY_MANIFEST.json` | Execution manifest | [documents/REPRODUCIBILITY_MANIFEST.json](./documents/REPRODUCIBILITY_MANIFEST.json) |
| **Documents** | `Dockerfile` | Container spec | [documents/Dockerfile](./documents/Dockerfile) |
| **Documents** | `pyproject.toml` | Build dependencies | [documents/pyproject.toml](./documents/pyproject.toml) |
