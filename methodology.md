# Honest Tape Testing Methodology

> Language: **English (Primary)** · [繁體中文（廣東話）](methodology.zh-HK.md)

**Version 3**, `2026-10-21` *(English edition aligned `2026-12-29` — rules unchanged)*.  
This is the public methodology behind every episode on [Honest Tape](https://www.youtube.com/@HonestTape). Every verdict follows the rules documented here. Whenever rules change, the version number is bumped and the change and reason are logged at the bottom.

**In one sentence:** We only call a strategy an edge after its rules are written before testing, real trading costs are deducted, it beats matched random entry, it survives multiple-testing adjustment, and it holds up on data that was never used to build it.

---

## 1. Trap 1: Test Enough Ideas, and Something Looks Great

**The problem:** If you test 100 useless strategies at the 5% significance threshold, roughly 5 will look "statistically significant" by pure luck. Report only those 5 and you have manufactured a winning strategy out of noise.

**How we handle it**
- Every study declares in advance how many variants will be tested, and every single variant is counted — never cherry-picked.
- We adjust for multiple testing using White's Reality Check, Hansen's SPA, and the Deflated Sharpe Ratio (DSR).
- The retest series maintains a cumulative ledger ([`retest/series_ledger.md`](retest/series_ledger.md)). Every episode stays in the count; **KO** verdicts are never deleted.

**Real example:** In our P1 chart-pattern study across 142 `market × pattern × variant` combinations, 14 hit `t ≥ 2` before costs — right inside the ~7–14 false positives expected from pure luck. After multiple-testing adjustment, zero patterns beat random entry in validation.

---

## 2. Trap 2: 100 Trades Is Not Enough

**The problem:** A strategy with literally zero edge can still produce a gorgeous equity curve over 100 trades.

**Illustration** *(pure simulation, not a real strategy test)*: 40% win rate, `+1.5R` win, `-1.0R` loss → expected return per trade is **`0.00R`**. Run 100 trades, repeated 10,000 times:
- **47%** (`46.6%`) of runs finish **profitable** after 100 trades;
- **24%** (`23.9%`) gain **`+10R` or more**, and **6%** (`6.4%`) gain **`+20R` or more**;
- The middle 90% range spans **`−20R` to `+20R`**; the luckiest run hit **`+47.5R`**;
- Per-trade standard deviation is ~`1.22R`, so the standard error of a 100-trade average is ~`0.12R`. A true `+0.1R` edge needs roughly **600 trades** on average just to reach `t = 2`.

![100-trade paths from a zero-edge strategy](assets/01_100_trade_paths.png)

![Distribution of 100-trade total return](assets/02_100_trade_distribution.png)

Exact numbers: [`assets/stats.json`](assets/stats.json) (40% win rate, `+1.5R` win, `-1.0R` loss, 100 trades, 10,000 runs, seed `20261018`).

**How we handle it:** We use the longest clean historical datasets available (e.g., Hang Seng daily data from 1987, Cboe option indexes from 1990, US index futures minute data from 2010) and report `t`-statistics and bootstrap intervals rather than raw P&L totals.

---

## 3. Trap 3: Ignoring Trading Costs

**The problem:** Many strategies earn only a few basis points per trade before friction — commissions and slippage eat the entire apparent profit.

**How we handle it**
- **Futures:** `$2.25` commission per contract per side **plus `1 tick` slippage per side** (using historical contract specs).
- **HSI via Tracker Fund (`2800.HK`):** ~`0.109%` per side. Hong Kong single stocks (incl. stamp duty): ~`0.24%` per side (~`0.48%` round-trip).
- We always report both `0`-cost and stressed-cost sensitivities to separate **predictive signal** from **tradable net profit**.

**Real example:** In our Noise Area futures study (`v11`) across NQ, ES, YM, and RTY, raw directional edge reached **`t = 5.1`**. After `$2.25` commission + `1 tick` slippage per side, net return shrank to `+0.53 bps/day` (`P(≤0) = 32%`) — failing the development gate. That is what we call **Eaten by costs**.

---

## 4. Trap 4: Skipping the Random-Entry Benchmark

**The problem:** In a rising equity market, almost any long-biased rule looks profitable. Making money does not prove an edge — you may just be riding market beta.

**How we handle it**
- We compare against 1,000 random-entry trials matched on the same market, period, holding length, and direction, reporting **`Strategy − Random`** and its `t`-statistic.
- We also compare against buy-and-hold over the exact same window to separate **alpha** from **beta**.

**Real example:** Our P1 study tested current Hang Seng Index constituents. After *any* chart pattern — bullish or bearish — the average 10-day return was **`+0.85%`**, simply because stocks still in the index today are survivors. Compared against random days in the same sample, most of that gap vanished.

---

## 5. Trap 5: Changing Rules After Seeing Results

**The problem:** Run a backtest, dislike the chart, tweak a parameter, repeat until the curve points up. The final result was discovered by curve-fitting, not confirmed by testing.

**How we handle it**
- Every test starts with a written plan: exact rules, parameters, variants, pass criteria, and falsifiable predictions.
- The plan is committed to Git **before** running the test; the commit hash and timestamp prove the sequence.
- Rules are frozen once results are seen. Bugs discovered later are fixed **only** as verified bugs and documented in the plan's **Bug-Fix Log**.
- Ambiguous rules (e.g., "clear support level") are explicitly defined in the plan; where several reasonable interpretations exist, all are tested and counted as variants.

---

## 6. Trap 6: Spending All Your Data

**The problem:** Developing and validating on the same dataset is writing your own exam and grading it yourself.

**How we handle it:** Every study splits data into three strictly separated windows:

| Split | Purpose | Rule |
| :--- | :--- | :--- |
| **Development (`dev`)** | Build and initial pass/fail test | Reusable |
| **Validation (`val`)** | Only unlocked if `dev` passes | Used **once** per strategy |
| **Holdout (`holdout`)** | Final confirmation | **Locked** until all research is complete; used **once** |

HSI daily retest series: `dev` `1987–2012` · `val` `2013–2019` · `holdout` `2020 onward`.

**Real example — why even one passing holdout is not enough:** In our intraday futures research, `NQ Noise Area` (`v20`) is the only strategy for which we have unlocked the holdout (`2025-01` to `2026-09`, `225` trading days): net return after costs was **`+7.56 bps/day`**, clearing the preregistered threshold. Yet `t` was only **`1.37`**, and roughly **60% of profits came from one single month (April 2025)**. That sample is too small and too concentrated to prove durable edge, so we track it only in paper trading — no real capital, no recommendation.  
*Note:* This is a research record, not a channel verdict. Because `v11` missed one development criterion, it does **not** qualify as **Holds up** under §8 even after a positive holdout; individual episodes can at most report **"Awaiting holdout"**.

---

## 7. Trap 7: Look-Ahead Bias

**The problem:** Using information that was not available when the trade had to be executed makes backtests look impossibly good. Two classic mistakes:
- Using today's **close** to decide whether to buy at today's **open**;
- Using today's index constituent list to test the 1990s (**survivorship bias**).

**How we handle it**
- Signals only use data available up to the signal bar's close; execution starts no earlier than the **next** bar's open.
- Patterns confirmed only after subsequent bars (e.g., head-and-shoulders final peak) wait until the confirmation bar to fire; kernel-regression patterns wait 3 bars past the final extremum.
- Automated unit tests explicitly mutate future prices and assert that earlier signals do not change.
- Any sample based on current constituents explicitly discloses survivorship bias and evaluates excess return over matched random days (see Trap 4).

**Real example:** In Hang Seng Index Yahoo data prior to October 1987, true open prices were missing (`Open = Close`). Without filtering that span, candlestick tests would have traded fictitious opens. We excluded those dates from candlestick tests and recorded it in the plan.

---

## 8. Our Three Verdicts

| Verdict | Meaning |
| :--- | :--- |
| **KO** | No demonstrated edge: fails to beat random entry before costs, or falls within multiple-testing luck |
| **Eaten by costs** | Real directional edge before costs, but realistic commissions and slippage erase net profit |
| **Holds up** | Clears all three stages **in order**: `dev` pass → `val` pass (if the study has a validation split) → `holdout` pass after real costs |

- **Sequential requirement:** A strategy that fails `dev` does **not** become **Holds up** even if its holdout happens to look good. The holdout exists for confirmation, not discovery.
- Strategies that clear `dev` (and `val`) while the holdout remains locked carry the status **"Awaiting holdout"** — not a verdict.
- Because the holdout is used once at the end, single episodes report at most **"Awaiting holdout"**, never **Holds up** prematurely.
- Even **Holds up** does not guarantee future profits — it means the claim was not falsified within the tested scope and sample.

---

## 9. What We Cannot Do

- **Backtests are not live trading:** Slippage, fills, psychology, and execution errors can only be estimated.
- **History does not guarantee the future:** Market regimes shift, and real edges can decay once crowded.
- **Data boundaries:** The HSI retest series currently uses daily bars only; 5-min, 15-min, 1-hour, and 4-hour HSI strategies are not tested until clean intraday data is acquired.
- **Rule interpretation:** Where a source video leaves rules vague, our exact mechanical definition may differ from the original trader's discretion. Every episode explicitly discloses how rules were coded.

---

## 10. Disclaimer

For education only. Not investment advice. Backtests do not guarantee future results.  
We test publicly stated rules — not individuals.  
We never DM you, run investment groups, or take money to trade for you.

---

## Revision History

- **Version 3 (`2026-10-21`; English edition aligned `2026-12-29`):** Tightened **Holds up** (`企得住`) to require sequential passes through `dev` → `val` (if applicable) → `holdout`; clarified **"Awaiting holdout"** (`等 holdout`) as a status, not a verdict. Previously v2 phrasing could literally allow a strategy that failed `dev` to pass on a lucky holdout. No episode had used **Holds up**, so zero verdicts changed; tightening only makes verdicts more conservative.
- **Version 2 (`2026-10-21`):** Added Trap 7 (**Look-Ahead Bias**); clarified the `NQ Noise Area` holdout example in Trap 6 as a research record rather than a channel verdict, and why one passing holdout is insufficient. Subsequent sections renumbered.
- **Version 1 (`2026-10-18`):** Initial public release (Cantonese edition preserved at [`methodology.zh-HK.md`](methodology.zh-HK.md)).
