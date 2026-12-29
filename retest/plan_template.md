# RT-NN: `<Strategy Name>` (HSI Retest — Preregistration)

Written `YYYY-MM-DD`, **before** running any test on historical data. Rules, variants, pass thresholds, and predictions are frozen below; do not change rules or tune parameters after viewing results. Confirmed bugs require human review and are recorded in the **Bug-Fix Log**.  
Workflow and default thresholds: [`process.md`](process.md).

---

## 0. Source
- **Original video:** `<Channel>`, `<Title>`, `<URL>`, `<Upload Date>` (reviewed `YYYY-MM-DD`).
- **Original market / timeframe:** `<e.g., EURUSD 15m>`.
- **Claimed result (paraphrased):** `<e.g., 100 trades, X% win rate>`.
- Scope: Tests only the publicly stated rules; interpretations are declared explicitly in §2.

## 1. Rules (Explicit)
| Item | Source Claim (Paraphrased) | Mechanical Coding |
| :--- | :--- | :--- |
| Indicators / parameters | | |
| Long entry | | |
| Short entry | | |
| Stop-loss | | |
| Target / exit | | |
| Max holding period | | |
| Execution price | | Next bar open after signal close |

## 2. Ambiguities & Variants (Gate A — Human Sign-Off)
| # | Ambiguity | Option A | Option B | Option C | Decision |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | | | | | |

- **Total variants:** combinations × directions = **`N`** (all counted toward multiple testing & [`series_ledger.md`](series_ledger.md)).
- **Primary variant (closest to source intent):** `<specify>`. Report primary and full family separately.

## 3. Data & Splits
- **HSI daily (`^HSI`):** `dev` `1987-01` – `2012-12` · `val` `2013-01` – `2019-12` (Gate D) · `holdout` `2020-01` onward (locked).
- **Source-market reference (optional):** `<ES / NQ dev 2010-06 – 2020-12, descriptive>`.
- **Data quality gate:** Invalid OHLC bars `≤ 0.5%`; missing-open handling: `<specify>`.
- **Paid data required:** `<No / Yes — quote $X, approved YYYY-MM-DD>`.

## 4. Costs
- **HSI via `2800.HK`:** ~`0.109%` per side; sensitivities: `0×`, `0.5×`, `2×`.
- **Other (if futures):** `<broker, commission/side, exchange fees, 1-tick slippage>`.

## 5. Evaluation
- Per `process.md` §4: trade stats, 1,000 matched random entries, buy-and-hold, 100-trade range, and episode + cumulative series multiple testing.
- Cumulative series trials before this episode: **`M`**; after: **`M + N`**.

## 6. Pass / Fail Criteria
- **`dev`:** `process.md` §5 defaults (or stricter: `<specify>`).
- **`val`:** `process.md` §5 defaults (or stricter: `<specify>`).
- **Verdict mapping:** `KO` / `Eaten by costs` / `Passed dev (pending)` / `Awaiting holdout`. Never call `Holds up` on a single episode before holdout.

## 7. Predictions (Falsifiable — Written Before Running)
1. Gross `Strategy − Random` `t`: `<prediction>`
2. Net after costs: `<prediction>`
3. Source claim vs. HSI: `<prediction>`
4. Expected verdict: `<prediction>`

## 8. Outputs
- Append results below and update [`series_ledger.md`](series_ledger.md).
- Episode link: `<add after publishing>`.

## Bug-Fix Log
- *(None)*

## Results
- *(Not yet run)*
