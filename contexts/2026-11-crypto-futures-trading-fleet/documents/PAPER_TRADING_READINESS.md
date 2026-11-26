# PAPER TRADING READINESS & TWO-BOT LAUNCH SPECIFICATION
**Status:** FULLY CONFIGURED & VERIFIED — **LAUNCH GATED (AWAITING USER COMMAND)**  
**Safety Protocol:** Strictly zero automated launches; existing production bot (PID 1017339) and paper bots (PIDs 1017325, 1017327) remain isolated and untouched.

---

## 1. Selected Candidates for Local Paper Trading

Based on the 339-strategy Stage 1 tournament, 1-minute execution Stage 2 tournament, and walk-forward out-of-sample validation:

| Bot Identifier | Role | Strategy Class | Timeframe | Execution Detail | Concurrency | Initial Dummy Wallet | Stake per Trade | Target Port | Database Path |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`Paper_Bot_1`** | Primary Growth Champion | **`B18_KcWidth_Trail298_WideRsi`** | 1h | 5m / 1m | 1 Slot | $50.00 USDT | $10.00 (20%) | **8086** | `tradesv3_paper_b18.sqlite` |
| **`Paper_Bot_2`** | Low-Drawdown Anchor | **`Altcoin_EmaTrend_AtrFilter_Trail300`** | 1h | 5m / 1m | 1 Slot | $50.00 USDT | $10.00 (20%) | **8087** | `tradesv3_paper_ematrend.sqlite` |

---

## 2. Risk & Execution Parameters
* **Exchange:** Binance USDⓈ-M Futures (Testnet / Paper Simulation).
* **Leverage:** 3x Isolated Margin.
* **Capital Protection Cushion:** 80% free cash cushion ($40 USDT) reserved at all times.
* **Stoploss:** -10% Margin ROI (-3.33% underlying price move).
* **Trailing Floor:** Micro-trailing ratchet triggers at +0.74% price gain (+2.22% margin ROI), locking profit with a 0.298% trailing offset.
* **Order Minimum Compliance:** $10 margin stake $\times$ 3x leverage = $30 notional position (6x above Binance $5.00 minimum notional limit).

---

## 3. Dedicated Paper Configuration Files

### A. `user_data/config_paper_b18_kcwidth.json`
* Port: `8086`
* Strategy: `B18_KcWidth_Trail298_WideRsi`
* Database: `sqlite:///user_data/tradesv3_paper_b18.sqlite`
* Logfile: `user_data/logs/paper_b18.log`

### B. `user_data/config_paper_ematrend_atr.json`
* Port: `8087`
* Strategy: `Altcoin_EmaTrend_AtrFilter_Trail300`
* Database: `sqlite:///user_data/tradesv3_paper_ematrend.sqlite`
* Logfile: `user_data/logs/paper_ematrend.log`

---

## 4. Launch Commands (To Be Executed ONLY Upon Your Approval)

```bash
# Terminal 1 — Launch Paper Bot 1 (Port 8086)
freqtrade trade --config user_data/config_paper_b18_kcwidth.json --strategy B18_KcWidth_Trail298_WideRsi --db-url sqlite:///user_data/tradesv3_paper_b18.sqlite --logfile user_data/logs/paper_b18.log

# Terminal 2 — Launch Paper Bot 2 (Port 8087)
freqtrade trade --config user_data/config_paper_ematrend_atr.json --strategy Altcoin_EmaTrend_AtrFilter_Trail300 --db-url sqlite:///user_data/tradesv3_paper_ematrend.sqlite --logfile user_data/logs/paper_ematrend.log
```

---

## 5. Pre-Flight Verification Checklist
- [x] Official Freqtrade 2026.11 core merged and active.
- [x] Oracle Ampere1 VPS audited in strictly read-only mode (all 3 running bots untouched).
- [x] Historical discrepancies reconciled (1,021 vs 1,624 trades verified as 5-pair vs 10-pair universes).
- [x] Market datasets verified (50 pairs 1h/5m, 10 benchmark pairs 1m).
- [x] Stage 1 339-strategy tournament completed with reproducible JSON/ZIP archives.
- [x] Stage 2 1-minute execution tournament completed across 1, 2, and 3 slots.
- [x] Stage 3 monthly breakdown and walk-forward out-of-sample validation verified.
- [x] Ports 8086 and 8087 assigned without port conflict.
- [x] Dedicated isolated databases configured.
- [ ] **AWAITING USER COMMAND TO LAUNCH**.
