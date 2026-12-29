# Honest Tape Retest Series — Process & Gates

Written `2026-10-18` *(English edition aligned `2026-12-29` — rules unchanged)*.  
This document defines the workflow for the Hang Seng Index (`HSI`) daily retest series; each episode has its own preregistration plan built from [`plan_template.md`](plan_template.md) and committed before running any data.

---

## 0. Purpose & Scope

- **Series premise:** Take trading rules **publicly explained** by other backtest or trading channels, encode them cleanly, and test them on decades of Hang Seng Index data with realistic costs, matched random-entry benchmarks, and multiple-testing adjustments.
- **Rules, not people:** Original videos are paraphrased with source links — never re-uploading clips, screenshots, or thumbnails.
- **Framework:** [`../methodology.md`](../methodology.md) (v3).
- **Human-in-the-loop:** No automated live trading, no automated publishing, no automated unlocking of validation/holdout splits, and no silent decisions on ambiguous rules.

---

## 1. Workflow & Human Review Gates

```text
R0 Discover candidates ──► R1 Extract rules ──► [Gate A: Resolve ambiguous rules]
   ──► R2 Draft plan ──► [Gate B: Approve & commit plan]
   ──► R3 Prepare data ──► [Gate C: Approve paid data quotes, if any]
   ──► R4 Code + pytest + independent audit
   ──► R5 Run dev ──► R6 Mechanical dev verdict
   ──► [Gate D: Unlock val if dev passes] ──► R7 Run val
   ──► R8 Draft script & charts ──► [Gate E: Human review & publish]
Series-level: [Gate F: Unlock holdout once across the full series]
```

| Gate | Human Decision | Why It Cannot Be Automated |
| :--- | :--- | :--- |
| **A** | Define ambiguous rules; list multiple reasonable readings as variants | Research judgment, not engineering |
| **B** | Approve and commit plan; log commit hash in `series_ledger.md` | Proof of preregistration before testing |
| **C** | Approve paid data quotes before downloading | Strict cost control |
| **D** | Unlock `val` (once per strategy) | Data-split discipline |
| **E** | Review script/QA and hit publish | Brand & editorial accountability |
| **F** | Unlock `holdout` | Single-use final exam shared by the series |

**Post-result bugs:** If a bug is discovered after viewing results, stop and confirm it is genuinely a bug (not tuning), fix it, and document it in the plan's **Bug-Fix Log**.

---

## 2. Data & Splits

| Market | Role | Development (`dev`) | Validation (`val`) | Holdout (`holdout`) |
| :--- | :--- | :--- | :--- | :--- |
| **HSI daily (`^HSI`, Yahoo)** | **Primary verdict** | `1987-01` – `2012-12` | `2013-01` – `2019-12` | `2020-01` onward (locked) |
| **ES / NQ daily (Databento)** | Source-market check (descriptive only) | `2010-06` – `2020-12` | Unused | Unused |

- HSI splits match our P1 pattern study for direct comparability. Because no index-level HSI pattern entered `val` in P1, `2013–2019` remains untouched for the HSI index series.
- Intraday strategies (`5m`, `15m`, `1H`, `4H`) are held as **"needs data"** until clean HSI futures intraday history is sourced (never approximated with daily bars).
- HSI is a price index; execution is modeled via the Tracker Fund ETF (`2800.HK`).

---

## 3. Cost Assumptions

- **Default (`2800.HK`):** ~`0.109%` per side (`0.08%` commission + ~`0.0086%` levies/fees + `0.02%` slippage).
- **Sensitivity sweeps:** `0×`, `0.5×`, and `2×` baseline costs.
- **HSI / Mini-HSI futures:** Broker fee schedule and 1-tick slippage must be written into the plan before first use.

---

## 4. Standard Evaluation Battery

1. **Exact rule execution:** Entry, stop, target, and holding rules as specified.
2. **Matched random benchmark:** 1,000 random-entry trials on the same market, window, holding length, and direction (`Strategy − Random` + `t`-stat), plus buy-and-hold over the same window.
3. **100-trade luck check (descriptive):** 5th–95th percentile range from random 100-trade draws within `dev`, illustrating small-sample variance.
4. **Multiple testing:** Both the **episode family** (all variants in that episode) and the **cumulative series family** (all strategies × variants in [`series_ledger.md`](series_ledger.md)) via White's Reality Check, Hansen's SPA, and DSR (`N` = cumulative trial count).

---

## 5. Verdict Mapping (Defaults — Plans May Tighten, Never Loosen)

| Verdict | Criteria |
| :--- | :--- |
| **KO** | All variants fail gross `Strategy − Random` `t ≥ 2.0`, or fail multiple-testing adjustment before costs |
| **Eaten by costs** | At least one variant clears gross `t ≥ 2.0` and multiple-testing, but fails net of costs |
| **Passed `dev` (pending)** | Clears all `dev` criteria net of costs → awaits Gate D |
| **Awaiting holdout** | Clears `val` → awaits series-wide Gate F holdout |
| **Holds up** | Reserved strictly for strategies passing `dev` → `val` → `holdout` after real costs |

- **Default `dev` pass thresholds:**
  1. Gross `Strategy − Random` `t ≥ 2.0`;
  2. Net mean return per trade `> 0` AND net `Strategy − Random` `t ≥ 2.0`;
  3. Cumulative series White's Reality Check `p < 0.10` **or** `DSR ≥ 0.95`.
- **Default `val` confirmation thresholds:** Same direction, net return `> 0`, `Strategy − Random` `t ≥ 1.5`.
