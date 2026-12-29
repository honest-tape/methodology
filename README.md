# Honest Tape — Methodology & Preregistered Ledger

> Language: **English (Primary)** · [繁體中文（廣東話）](methodology.zh-HK.md)

**Testing YouTube trading strategies · 15+ years of data · real costs**

This repository holds the public testing framework, preregistration templates, and audit ledger for [Honest Tape](https://www.youtube.com/@HonestTape). Every episode verdict is governed strictly by the rules published here.

| File | Description |
| :--- | :--- |
| [`methodology.md`](methodology.md) | Full testing framework (v3): seven common traps, three verdicts, and explicit limits |
| [`methodology.zh-HK.md`](methodology.zh-HK.md) | Original Cantonese edition (v3, preserved) |
| [`retest/series_ledger.md`](retest/series_ledger.md) | Published English channel audit ledger + HSI retest cumulative trial counter |
| [`retest/process.md`](retest/process.md) | Retest series workflow, human review gates (A–F), data splits, and cost rules |
| [`retest/plan_template.md`](retest/plan_template.md) | Preregistration template committed before running any backtest |
| [`assets/`](assets/) | Figures and simulation data (`stats.json`) for the 100-trade luck demonstration |

## How We Prove Preregistration

Every test plan (rules, variants, pass thresholds, and falsifiable predictions) is committed to Git **before** running on historical data. The commit hash and timestamp verify that rules were written first; after results are generated, only the **Results** and **Bug-Fix Log** sections may be updated — never the rules.

## Our Three Verdicts

| Verdict | Meaning |
| :--- | :--- |
| **KO** | No demonstrated edge: fails to beat random entry before costs, or falls within multiple-testing luck |
| **Eaten by costs** | Real edge before costs, erased by realistic commissions and slippage |
| **Holds up** | Clears development, validation (if applicable), and a locked holdout in order after real costs |

Strategies that pass development (and validation) before the holdout is opened carry the status **"Awaiting holdout"** — not a verdict. See [`methodology.md`](methodology.md) §8.

## Recent Published Audits

| Episode | Strategy | Market & Window | Verdict | Watch |
| :--- | :--- | :--- | :--- | :--- |
| `EP00` | Why Profitable Backtests Lie | Simulation (10,000 × 100 trades) | Methodology | [YouTube](https://youtu.be/iAk9l2LG4jo) |
| `EP01` | 5-Min Opening Range Breakout | NQ / ES / YM / RTY (2010–2024) | **Eaten by costs** | [YouTube](https://youtu.be/COsmfG6nvgY) |
| `EP03` | Liquidity Sweep (PDHL → Asia) | NQ / ES (2010–2024) | **KO** | [YouTube](https://youtu.be/0teO5nG_ONk) |
| `EP04` | Larry Connors' RSI(2) | US Index Futures (2010–2024) | **KO** *(beta)* | [YouTube](https://youtu.be/XjTAti2RsJU) |
| `RT-01` | 5-Min VWAP Wick Pullback | NQ / ES (2010–2024) | **KO** | [YouTube](https://youtu.be/jERcW1kUODI) |
| `RT-02` | "Four Lines" (1H Swing S/R) | NQ / ES / YM / RTY (2010–2024) | **Eaten by costs** | [Shorts](https://youtu.be/elxura8EnEk) |
| `RT-03` | TQQQ 200-Day Moving Average | NDX / TQQQ (1986–2024) | **KO** *(3 gates)* | [YouTube](https://youtu.be/zXtVZlYCc2c) |
| `EP05` | Covered Calls & The Wheel | Cboe Indexes (1990–2026) | **KO** | Scheduled `2026-12-31` |

Full metrics, scopes, and multiple-testing accounting: [`retest/series_ledger.md`](retest/series_ledger.md).

## Free Interactive Tools

- **100-Trade Luck Simulator & Backtest Checker:** [honest-tape.github.io/tools/sim100/](https://honest-tape.github.io/tools/sim100/)
- **Pattern Record Card (Hammer Preview):** [honest-tape.github.io/tools/patterns/hammer.html](https://honest-tape.github.io/tools/patterns/hammer.html)

## Disclaimer & License

For education only. Not investment advice. Backtests do not guarantee future results.  
We test publicly stated rules — not individuals.  
We never DM you, run investment groups, or take money to trade for you.

Text content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to share and adapt with attribution to **Honest Tape**.
