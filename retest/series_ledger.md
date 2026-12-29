# Honest Tape — Audit & Retest Ledger

This ledger tracks two separate records so statistical accounting stays transparent:
1. **Published & Completed Audits** on the [Honest Tape](https://www.youtube.com/@HonestTape) English channel (US index futures, ETFs, and Cboe option indexes).
2. **HSI Daily Retest Series** cumulative multiple-testing counter (kept separate so cross-market trial counts never mix).

**Rules:** Rows are **never deleted**. Every **KO** and **Eaten by costs** result stays permanently on the record.

---

## 1. Published & Completed Audits (English Channel)

| Episode | Strategy | Market & Window | Scope / Key Finding | Verdict | Video |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`EP00`** | Why Profitable Backtests Lie | Simulation (`40%` WR, `+1.5R`/`-1R`, `0.00R` EV) | `10,000 × 100` trades: `47%` profitable, best `+47.5R` with zero edge | **Methodology** | [Watch](https://youtu.be/iAk9l2LG4jo) |
| **`EP01`** | 5-Min Opening Range Breakout (`v7–v10`) | NQ / ES / YM / RTY (`2010–2024`) | `6,478` trades: `+777R` gross (`t = 4.3` vs random) → `-172R` net after `1 tick` slippage | **Eaten by costs** | [Watch](https://youtu.be/COsmfG6nvgY) |
| **`EP03`** | Liquidity Sweep — PDHL → Asia (`v23`) | NQ / ES (`2010–2024`) | `922` NQ trades: `+0.110R` gross, `-0.067R` net; `t = 0.15` vs matched random | **KO** | [Watch](https://youtu.be/0teO5nG_ONk) |
| **`EP04`** | Larry Connors' RSI(2) (`v17`) | US Index Futures (`2010–2024`) | `411` trades, `~70%` win rate; net positive, failed bull-market beta benchmark (`t = 1.3`) | **KO** *(beta)* | [Watch](https://youtu.be/XjTAti2RsJU) |
| **`RT-01`** | 5-Min VWAP Wick Pullback | NQ / ES (`2010–2024`) | `6,294` total (`3,572` NQ/ES): `34.7%` WR, lost in all 15 years net (`-1,016R`) | **KO** | [Watch](https://youtu.be/jERcW1kUODI) |
| **`RT-02`** | "Four Lines" (1H Swing S/R) | NQ / ES / YM / RTY (`2010–2024`) | `36,196` trades: `+542.2R` gross on NQ/ES (`smr t = +2.87`), erased after costs | **Eaten by costs** | [Shorts](https://youtu.be/elxura8EnEk) |
| **`RT-03`** | TQQQ 200-Day Moving Average | NDX / TQQQ (`1986–2024`) | Tax-free `$10K → $8.66M` headline real, **but** `-96.2%` MaxDD & `0/3` honesty gates | **KO** | [Watch](https://youtu.be/zXtVZlYCc2c) |
| **`EP05`** | Covered Calls & The Wheel (`O1/O2`) | Cboe Indexes (`1990–2026`) | VRP real (`+3.76` pts), `0/5` passed after-beta α; Mar 2020 BXM `-14.9%` vs SPX `-12.4%` | **KO** | Scheduled `2026-12-31` (`cF9Us1pLGw8`) |

> **Research Record Note (`2025+` Futures Holdout):** Intraday futures `2025–2026` holdout was unlocked once for `NQ Noise Area` (`v20`, `225` days, `+7.56 bps/day`, `t = 1.37`, ~60% from Apr 2025). It failed one development gate and is **not** a channel **Holds up** verdict (tracked in paper trading only). See [`../methodology.md`](../methodology.md) §6.

---

## 2. HSI Daily Retest Series — Cumulative Multiple-Testing Counter

- **Cumulative variants tested:** **`0`**
- **HSI `2020+` holdout:** **LOCKED** (unused)

| Ep | Strategy | Source Link | Timeframe | Variants | Cumulative `N` | Plan Commit | `dev` Verdict | `val` | Final Verdict |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| — | *(No HSI retest episodes committed yet)* | — | Daily | `0` | `0` | — | — | — | — |

### Deferred Candidates (Needs Intraday Data or Ambiguous Rules)

| Strategy | Source Link | Reason |
| :--- | :--- | :--- |
| — | — | — |
