# FINAL STANDARDIZED BACKTEST CONFIGURATION & RISK CONTRACT
**Document:** `FINAL_BACKTEST_CONFIGURATION_EXPLANATION.md`  
**Configuration File:** `FINAL_BACKTEST_CONFIGURATION.json` (parameter specification detailed below)  
**Target Exchange:** Binance USDⓈ-M Futures (Isolated Margin, 3x Leverage)  
**Standard Testing Window:** 6 Months (2026-04-15 00:00:00 to 2026-10-15 00:00:00 UTC)

---

## 1. Architectural Principles

This configuration establishes one immutable, reproducible contract that decouples strategy signal generation from portfolio sizing, execution friction, and risk management. Every tested strategy is subjected to identical market conditions, friction models, and margin constraints.

---

## 2. Parameter-by-Parameter Breakdown

### 2.1 Portfolio Capital & Concurrency
* **`dry_run_wallet: 50.0 USDT`**: The initial starting capital. Represents a retail account size where order minimums, margin utilization, and drawdown buffers matter critically.
* **`max_open_trades: 1`**: Restricts the bot to one simultaneous position. Forensic analysis proved that 2+ slots in crypto futures suffer from **correlation cascade** ($r > 0.85$ between altcoins and BTC), causing simultaneous stopouts that double or triple drawdowns. A 1-slot architecture preserves **80% ($40 USDT)** of the wallet as free cash cushion.
* **`stake_amount: 10.0 USDT` (20% Allocation Model)**: Allocates exactly $10 USDT of initial margin. At 3x leverage, the total notional position is **$30.00 USDT**.
* **Binance Minimum Order Compliance**: The Binance USDⓈ-M Futures minimum order notional filter is **$5.00 USDT**. A $30.00 notional order is **6.0x higher** than the exchange limit, eliminating order rejection risk even during deep drawdowns.

### 2.2 Timeframe & Resolution
* **`timeframe: 1h`**: Primary signal generation timeframe. Indicators (EMA, ATR, Volume) are computed on closed 1-hour candles to filter out intrahour market noise.
* **`timeframe_detail: 5m` (Stage 1 Tournament)**: Used for intra-bar execution simulation, stoploss triggers, and trailing-stop evaluation across all 50 pairs.
* **`timeframe_detail: 1m` (Stage 2 High-Resolution Validation)**: Granular 1-minute execution detail applied to the 10-pair benchmark universe to audit trailing stoplocks and slippage sensitivity.
* **`timerange: 20260415-20261015`**: Exactly 6 months (183 days) where all 50 pairs possess continuous, zero-gap historical market data.

### 2.3 Leverage & Margin Mechanics
* **`trading_mode: futures`** and **`margin_mode: isolated`**: Each trade operates in an isolated margin account. If an adverse wick occurs, losses are capped strictly at the allocated margin stake without exposing the entire wallet.
* **`leverage: 3.0`**: 3x isolated leverage strikes the optimal balance between compounding velocity and volatility buffer. At 3x, liquidation occurs only on a **-33.3%** adverse price move, far beyond normal intra-bar crypto noise.

### 2.4 Execution Realism & Friction
* **`fee: 0.0005` (0.05% Taker Fee)**: Realistic Binance Futures taker fee applied at both entry and exit (0.10% round-trip).
* **`slippage: 0.0005` (0.05% Slippage)**: Models execution drag, bid/ask spread crossing, and queue priority delay.
* **Total Modeled Friction**: 0.15% per round trip (equivalent to 0.45% margin ROI at 3x leverage). Strategies must overcome this hurdle to demonstrate positive net expectancy.

### 2.5 Stoploss & Trailing Profit Floor
* **Margin Stoploss:** Configured to bound max adverse trade loss at **-6% to -10% margin ROI** (-2.0% to -3.33% underlying price move).
* **Profit Activation & Trailing Floor:** When trade reaches `+0.74%` price gain (+2.22% margin ROI), trailing ratchet activates with a `0.292%` trail, locking in a minimum net profit before price retraces.
