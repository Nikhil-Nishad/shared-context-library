# EXISTING BOTS READ-ONLY FORENSIC AUDIT
**Environment:** Oracle Ampere1 A1 Flex VPS (`[REDACTED_VPS_IP]`)  
**Audit Protocol:** Strictly READ-ONLY (Zero Mutations, No Process Interruptions, Non-Destructive URI Sqlite Mode)  
**Audit Timestamp:** 2026-11-25 15:45:46 UTC (21:15:46 Local)

---

## 1. Executive Summary & Active Fleet Health

All three production and paper bots are actively running, healthy, and completely uninterrupted on the Oracle Ampere1 host under process isolation.

| Bot Name / ID | Role | Strategy Class | PID | Port | Closed Trades | Wins | Win Rate (%) | Total Realized PnL (USDT) | Open Positions | Active Margin Stake |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`FreqTrade_Prod_Trading_Bot_Oct_2026`** | 🔴 Production Real Money | `VolBreakout3xModerate` | `1017339` | 8085 | 90 | 83 | **92.22%** | **-$5.4323** | 0 | $0.00 |
| **`bot1_binance_3x`** | 🧪 Paper Bot 1 | `Apex_Top5_8Pair_Atr176_Surge1219` | `1017325` | 8081 | 119 | 88 | **73.95%** | **-$10.0050** | 1 (`SOL/USDT`) | $89.84 |
| **`demo_paper_top28`** | 🧪 Paper Bot 2 | `Apex_Combo_Top28_Naive166k_Max1T` | `1017327` | 8088 | 274 | 248 | **90.51%** | **-$11.6054** | 3 (`TRX`, `LINK`, `ADA`) | $37.04 |

---

## 2. Granular Bot Performance & Execution Details

### A. Production Bot (`FreqTrade_Prod_Trading_Bot_Oct_2026`)
* **Strategy File:** `/home/ubuntu/freqtrade-crypto-bot/user_data/strategies/VolBreakout3xModerate.py`
* **Configuration:** `/home/ubuntu/freqtrade-crypto-bot/user_data/config_FreqTrade_Prod_Trading_Bot_Oct_2026.json`
* **Database:** `/home/ubuntu/freqtrade-crypto-bot/user_data/tradesv3_FreqTrade_Prod_Trading_Bot_Oct_2026.sqlite`
* **Trading Parameters:** Binance USDⓈ-M Futures, 3x Isolated Leverage, 5-Pair Universe.
* **Closed Trades Breakdown:** 83 Wins / 7 Losses out of 90 closed trades (**92.22% Win Rate**).
* **Recent Closed Trades:**
  1. `BTC/USDT:USDT` | Open: 2026-11-25 14:35:24 | Close: 2026-11-25 14:45:46 | ROI: `+0.97%` | Profit: `+$0.3740`
  2. `SOL/USDT:USDT` | Open: 2026-11-25 14:00:12 | Close: 2026-11-25 14:35:12 | ROI: `+0.71%` | Profit: `+$0.3549`
  3. `ETH/USDT:USDT` | Open: 2026-11-25 08:00:03 | Close: 2026-11-25 13:46:13 | ROI: `+2.33%` | Profit: `+$1.1364`
* **Realized PnL Dynamics:** While achieving a 92.22% win rate with positive intraday trades, net PnL is -$5.43 due to asymmetric stop-loss hits (-9.0% margin ROI vs +0.7% average win), confirming the mathematical Breakeven Gap diagnostic.

---

### B. Paper Bot 1 (`bot1_binance_3x`)
* **Strategy File:** `/home/ubuntu/freqtrade-crypto-bot/user_data/strategies/Apex_Top5_8Pair_Atr176_Surge1219.py`
* **Configuration:** `/home/ubuntu/freqtrade-crypto-bot/user_data/config_bot1_binance_3x.json`
* **Database:** `/home/ubuntu/freqtrade-crypto-bot/user_data/tradesv3_bot1_binance_3x.sqlite`
* **Trading Parameters:** Binance USDⓈ-M Futures, 3x Isolated Leverage, 8-Pair Universe, Dynamic Compounding.
* **Closed Trades Breakdown:** 88 Wins / 31 Losses out of 119 closed trades (**73.95% Win Rate**).
* **Active Open Position:**
  * `SOL/USDT:USDT` | Open: 2026-11-25 14:44:12 | Stake: `$89.84` (3x Leverage, $269.52 Notional)
* **Recent Closed Trades:**
  1. `BTC/USDT:USDT` | Open: 2026-11-25 14:36:32 | Close: 2026-11-25 14:44:03 | ROI: `+1.32%` | Profit: `+$1.1721`
  2. `ETH/USDT:USDT` | Open: 2026-11-25 14:00:13 | Close: 2026-11-25 14:36:23 | ROI: `+1.16%` | Profit: `+$1.0117`
  3. `BTC/USDT:USDT` | Open: 2026-11-25 08:00:23 | Close: 2026-11-25 11:32:03 | ROI: `+0.51%` | Profit: `+$0.4419`

---

### C. Paper Bot 2 (`demo_paper_top28`)
* **Strategy File:** `/home/ubuntu/freqtrade-crypto-bot/user_data/strategies/Apex_Combo_Top28_Naive166k_Max1T.py`
* **Configuration:** `/home/ubuntu/freqtrade-crypto-bot/user_data/config_demo_paper_top28.json`
* **Database:** `/home/ubuntu/freqtrade-crypto-bot/user_data/tradesv3_demo_paper_top28.sqlite`
* **Trading Parameters:** Binance USDⓈ-M Futures, 3x Isolated Leverage, Top 28 Pair Universe, Multi-Slot Concurrency.
* **Closed Trades Breakdown:** 248 Wins / 26 Losses out of 274 closed trades (**90.51% Win Rate**).
* **Active Open Positions (3 Slots):**
  1. `TRX/USDT:USDT` | Open: 2026-11-21 04:30:32 | Stake: `$11.75` | 3x Leverage
  2. `LINK/USDT:USDT` | Open: 2026-11-25 14:44:33 | Stake: `$12.63` | 3x Leverage
  3. `ADA/USDT:USDT` | Open: 2026-11-25 14:45:25 | Stake: `$12.65` | 3x Leverage
* **Recent Closed Trades:**
  1. `DOGE/USDT:USDT` | Open: 2026-11-25 14:41:33 | Close: 2026-11-25 14:44:32 | ROI: `+0.62%` | Profit: `+$0.0777`
  2. `XRP/USDT:USDT` | Open: 2026-11-25 14:36:37 | Close: 2026-11-25 14:45:23 | ROI: `+0.74%` | Profit: `+$0.0422`
  3. `BTC/USDT:USDT` | Open: 2026-11-25 14:36:36 | Close: 2026-11-25 14:41:32 | ROI: `+0.43%` | Profit: `+$0.0826`

---

## 3. Strict Safety & Isolation Verification
* **Zero Host Alterations:** No files on Oracle Ampere1 were created, edited, moved, or deleted.
* **Process Continuity:** No PID was interrupted, signaled, or restarted. Uptime since Nov 24 remains continuous.
* **Exchange Safety:** No API keys were extracted, exposed, or transmitted. No trade actions were dispatched.
* **Source of Truth:** Live database metrics directly corroborate the research findings on win rates and breakeven requirements.
