# File Index: Freqtrade Binance Futures High-Compounding Strategy Fleet

> **Context Identifier:** `2026-11-crypto-futures-trading-fleet`  
> **Total Files Documented:** 25 files (across 4 functional subdirectories)  
> **Last Verified:** 2026-11-26  

---

## 1. Master File Registry

| File | Type | Description | Importance | Reading Order |
| :--- | :---: | :--- | :---: | :---: |
| [`instructions/FINAL_BACKTEST_CONFIGURATION_EXPLANATION.md`](./instructions/FINAL_BACKTEST_CONFIGURATION_EXPLANATION.md) | Instruction | Execution parameters, 3x leverage rules, fee/slippage model, margin safety | Critical | 1 |
| [`reports/MASTER_FINAL_RESEARCH_REPORT.md`](./reports/MASTER_FINAL_RESEARCH_REPORT.md) | Report | Comprehensive 12-phase technical research report, tournament leaderboard, forensic resolution | Critical | 2 |
| [`datasets/STAGE_1_5M_TOURNAMENT_RESULTS.csv`](./datasets/STAGE_1_5M_TOURNAMENT_RESULTS.csv) | Dataset | Full 339-strategy 5m intra-bar execution tournament rankings across 50 pairs | Critical | 3 |
| [`datasets/STAGE_2_1M_TOURNAMENT_RESULTS.csv`](./datasets/STAGE_2_1M_TOURNAMENT_RESULTS.csv) | Dataset | 1-minute execution detail multi-slot (1 vs 2 vs 3 slots) concurrency tournament | Critical | 4 |
| [`datasets/BREAKEVEN_EXPECTANCY_ANALYSIS.csv`](./datasets/BREAKEVEN_EXPECTANCY_ANALYSIS.csv) | Dataset | Mathematical break-even win rate, actual win rate, gap percentage, Sharpe/Sortino | High | 5 |
| [`datasets/COMPOUNDING_PORTFOLIO_COMPARISON.csv`](./datasets/COMPOUNDING_PORTFOLIO_COMPARISON.csv) | Dataset | Chronological compounding simulations comparing 5 allocation models ($50 start) | High | 6 |
| [`datasets/WALK_FORWARD_OOS_RESULTS.csv`](./datasets/WALK_FORWARD_OOS_RESULTS.csv) | Dataset | Out-of-sample stress test results (Oct 15 - Nov 20, 2026) with Deflated Sharpe & PBO | High | 7 |
| [`datasets/STAGE_3_FINALISTS_MONTHLY_RESULTS.csv`](./datasets/STAGE_3_FINALISTS_MONTHLY_RESULTS.csv) | Dataset | 35 monthly performance breakdown slices for top 5 finalists over 6 months | High | 8 |
| [`datasets/STRATEGY_CATALOG.csv`](./datasets/STRATEGY_CATALOG.csv) | Dataset | Complete AST-parsed inventory of 344 quantitative strategy classes | High | 9 |
| [`documents/PAPER_TRADING_READINESS.md`](./documents/PAPER_TRADING_READINESS.md) | Document | Two-bot paper-trading launch specifications, ports 8086/8087, database isolation | High | 10 |
| [`reports/EXISTING_BOTS_READ_ONLY_AUDIT.md`](./reports/EXISTING_BOTS_READ_ONLY_AUDIT.md) | Report | Forensic read-only audit of 3 live running bots on Oracle Ampere1 VPS | High | 11 |
| [`documents/FLEET_OVERVIEW.md`](./documents/FLEET_OVERVIEW.md) | Document | Original fleet catalog, top zenith & apex champions (>120k%), dashboard sync | Medium | 12 |
| [`documents/REPRODUCIBILITY_MANIFEST.json`](./documents/REPRODUCIBILITY_MANIFEST.json) | Document | Environment specifications, Python/CCXT/Freqtrade versions, commit hashes | Medium | 13 |
| [`instructions/setup.ps1`](./instructions/setup.ps1) | Instruction | Automated Windows PowerShell environment installer & dependency manager | Medium | 14 |
| [`instructions/prompt.md`](./instructions/prompt.md) | Instruction | Master prompt log, research queries, and historical execution transcripts | Medium | 15 |
| [`documents/Dockerfile`](./documents/Dockerfile) | Document | Production container specification for Freqtrade environment | Low | 16 |
| [`documents/pyproject.toml`](./documents/pyproject.toml) | Document | Python build system configuration and package dependencies | Low | 17 |
| [`documents/.pre-commit-config.yaml`](./documents/.pre-commit-config.yaml) | Document | Git hooks for code quality, ruff linting, and formatting | Low | 18 |
| [`documents/freqtrade.gitignore`](./documents/freqtrade.gitignore) | Document | Original Freqtrade repository ignore patterns | Low | 19 |
| [`documents/requirements.txt`](./documents/requirements.txt) | Document | Core runtime dependencies (ccxt, sqlalchemy, pandas, scipy) | Low | 20 |
| [`documents/requirements-dev.txt`](./documents/requirements-dev.txt) | Document | Development, testing, and linting dependencies (pytest, ruff) | Low | 21 |
| [`documents/requirements-freqai.txt`](./documents/requirements-freqai.txt) | Document | Machine learning dependencies for FreqAI module | Low | 22 |
| [`documents/requirements-freqai-rl.txt`](./documents/requirements-freqai-rl.txt) | Document | Reinforcement learning dependencies (torch, gymnasium) | Low | 23 |
| [`documents/requirements-hyperopt.txt`](./documents/requirements-hyperopt.txt) | Document | Hyperparameter optimization dependencies (scikit-optimize) | Low | 24 |
| [`documents/requirements-plot.txt`](./documents/requirements-plot.txt) | Document | Plotting and visualization dependencies (plotly) | Low | 25 |

---

## 2. Dataset Documentation & Deep Schemas

### A. `datasets/STAGE_1_5M_TOURNAMENT_RESULTS.csv`
- **Dimensions:** 339 rows × 21 columns
- **Time Range:** 2026-04-15 to 2026-10-15 (183 days, 6 months)
- **Universe:** 50 Binance Futures USDT-M pairs
- **Execution Resolution:** 1h candles with 5m intra-bar detail
- **Capital Sizing:** $50 starting wallet, 1 slot, $10 stake (20% dynamic allocation), 3x leverage
- **Summary:** Complete performance audit of 339 distinct strategy models. 338 strategies passed natively without runtime exceptions; 300 were net-profitable; 239 achieved win rates $>80\%$.
- **Column Schema:**
  1. `strategy`: Class name of the quantitative strategy.
  2. `status`: Execution status (`PASS` / `FAIL`).
  3. `trades`: Total closed trades executed over the 6-month period.
  4. `wins`: Total winning trades.
  5. `losses`: Total losing trades.
  6. `win_rate_pct`: Win rate percentage ($wins / trades \times 100$).
  7. `net_profit_usdt`: Absolute net profit in USDT after modeled fees and slippage.
  8. `net_profit_pct`: Percentage net profit relative to $50 starting wallet.
  9. `profit_factor`: Gross profits divided by gross losses.
  10. `max_drawdown_pct`: Peak-to-trough equity reduction percentage.
  11. `max_drawdown_usdt`: Peak-to-trough absolute equity reduction in USDT.
  12. `avg_win_usdt`: Average profit per winning trade.
  13. `avg_loss_usdt`: Average loss per losing trade.
  14. `be_win_rate_pct`: Break-even win rate required by the strategy's payoff ratio.
  15. `breakeven_gap_pct`: Margin of safety ($win\_rate\_pct - be\_win\_rate\_pct$).
  16. `expectancy_usdt`: Mathematical net expected return per trade.
  17. `calmar_ratio`: Annualized return divided by maximum drawdown.
  18. `sharpe_ratio`: Annualized risk-adjusted return over risk-free rate.
  19. `sortino_ratio`: Annualized return divided by downside deviation.
  20. `zip_file`: Name of the source backtest archive.
  21. `execution_time_sec`: Execution duration in seconds.

---

### B. `datasets/STAGE_2_1M_TOURNAMENT_RESULTS.csv`
- **Dimensions:** 30 rows × 24 columns
- **Time Range:** 2026-04-15 to 2026-10-15 (183 days)
- **Universe:** 10 Benchmark pairs (`SOL`, `ETH`, `BTC`, `DOGE`, `AVAX`, `LINK`, `NEAR`, `SUI`, `ADA`, `BNB`)
- **Execution Resolution:** High-resolution 1-minute execution detail
- **Evaluated Slots:** 1 Slot (20% allocation), 2 Slots (40% allocation), 3 Slots (60% allocation)
- **Summary:** Empirical proof of the *Correlation Cascade* phenomenon. Testing 10 top finalist models across 1, 2, and 3 concurrent slots revealed that multi-slot execution during correlated market downturns doubles or triples drawdown while degrading net expectancy.
- **Key Columns:** `strategy`, `slots`, `slot_description`, `detail_timeframe`, `pairs_universe`, `trades`, `wins`, `losses`, `win_rate_pct`, `net_profit_usdt`, `profit_factor`, `max_drawdown_pct`, `calmar_ratio`, `sharpe_ratio`, `sortino_ratio`.

---

### C. `datasets/BREAKEVEN_EXPECTANCY_ANALYSIS.csv`
- **Dimensions:** 5 rows × 17 columns
- **Target Models:** Top 5 tournament champions (`B18_KcWidth_Trail298_WideRsi`, `Altcoin_EmaTrend_AtrFilter_Trail300`, `Apex_BotA_Original_Baseline`, `VolBreakout3x_Scen_HyperCompounding_Ratchet72`, `Apex_Combo_Top28_NewsSentiment_Confirmed`).
- **Summary:** Mathematical proof of the micro-trailing stop buffer. The required break-even win rate across all top models is $73\%–74\%$, while empirical win rates exceed $90\%–96\%$, providing a **$+15.5\%$ to $+17.1\%$ Breakeven Gap**.
- **Key Columns:** `strategy`, `win_rate_pct`, `be_win_rate_pct`, `breakeven_gap_pct`, `net_expectancy_usdt`, `win_loss_ratio`, `avg_win_usdt`, `avg_loss_usdt`.

---

### D. `datasets/COMPOUNDING_PORTFOLIO_COMPARISON.csv`
- **Dimensions:** 30 rows × 10 columns
- **Allocation Models Tested:**
  1. Fixed $10 Stake (20% Initial, Static)
  2. 20% Dynamic Equity Compounding
  3. 25% Dynamic Equity Compounding
  4. 33% Aggressive Compounding
  5. 50% High-Risk Compounding
  6. 100% Full-Balance Replay
- **Summary:** 30 chronological compounding simulations demonstrating that 20% dynamic equity compounding scales a $50 account to $\$419.10$ safely, whereas $>33\%$ compounding risks margin depletion and severe drawdown spikes during flash-crashes.
- **Key Columns:** `strategy`, `allocation_model`, `deployable_equity_ratio`, `concurrent_slots`, `per_trade_margin_pct`, `starting_wallet`, `final_wallet_usdt`, `total_return_pct`, `max_drawdown_pct`, `calmar_ratio`.

---

### E. `datasets/WALK_FORWARD_OOS_RESULTS.csv`
- **Dimensions:** 5 rows × 19 columns
- **Time Periods:**
  - Development Period: 2026-04-15 to 2026-08-15 (4 months)
  - Validation Period: 2026-08-15 to 2026-10-15 (2 months)
  - Out-of-Sample (OOS): 2026-10-15 to 2026-11-20 (36 days)
- **Summary:** Overfitting audit utilizing Bailey-López de Prado Deflated Sharpe Ratio (DSR) and Probability of Backtest Overfitting (PBO). All 5 champions passed out-of-sample testing with win rates $>89\%$ and zero negative monthly returns.
- **Key Columns:** `strategy`, `dev_profit_usdt`, `val_profit_usdt`, `oos_profit_usdt`, `oos_win_rate_pct`, `deflated_sharpe_ratio`, `pbo_overfitting_prob`, `oos_verdict`.

---

### F. `datasets/STAGE_3_FINALISTS_MONTHLY_RESULTS.csv`
- **Dimensions:** 35 rows × 8 columns
- **Summary:** Granular monthly performance breakdown (April through October 2026) for the top 5 finalists, demonstrating consistent positive returns across chop, bull, and high-volatility market regimes.
- **Key Columns:** `strategy`, `month`, `trades`, `wins`, `losses`, `win_rate_pct`, `net_profit_usdt`, `net_profit_pct`.

---

### G. `datasets/STRATEGY_CATALOG.csv`
- **Dimensions:** 344 rows × 11 columns
- **Summary:** Complete AST-parsed inventory of all 344 quantitative strategy classes available in the repository.
- **Key Columns:** `strategy_class`, `source_file`, `strategy_family`, `timeframe`, `stoploss`, `trailing_stop`, `custom_stoploss`, `custom_exit`, `indicators`, `in_user_data_dir`, `compatibility`.

---

## 3. Instructions & Reports Inventory

- [`instructions/FINAL_BACKTEST_CONFIGURATION_EXPLANATION.md`](./instructions/FINAL_BACKTEST_CONFIGURATION_EXPLANATION.md): Foundational backtest contract. Defines the exact parameters for Binance Futures 3x isolated leverage, 1-slot execution, fee/slippage modeling, and Binance minimum notional compliance.
- [`instructions/setup.ps1`](./instructions/setup.ps1): Automated PowerShell script for setting up Freqtrade, TA-Lib, and virtual environments on Windows systems.
- [`instructions/prompt.md`](./instructions/prompt.md): 119 KB master research log detailing the iterative prompting, testing phases, and analytical transcripts from the research cycle.
- [`reports/MASTER_FINAL_RESEARCH_REPORT.md`](./reports/MASTER_FINAL_RESEARCH_REPORT.md): 15.9 KB master report covering all 12 research phases, the forensic resolution of the 1,021 vs 1,624 trade discrepancy, and the executive tournament winners leaderboard.
- [`reports/EXISTING_BOTS_READ_ONLY_AUDIT.md`](./reports/EXISTING_BOTS_READ_ONLY_AUDIT.md): 5.3 KB forensic read-only audit of the 3 active production and paper bots running on an Oracle Ampere1 VPS, including PIDs, ports, win rates, and live position stakes.
- [`documents/PAPER_TRADING_READINESS.md`](./documents/PAPER_TRADING_READINESS.md): Launch guide and configuration specification for local paper trading with `Paper_Bot_1` (Port 8086) and `Paper_Bot_2` (Port 8087).
- [`documents/REPRODUCIBILITY_MANIFEST.json`](./documents/REPRODUCIBILITY_MANIFEST.json): Exact environment hash, versions, and CLI execution commands to reproduce every tournament result.
