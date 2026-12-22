# Forward observation log: B1 S3-Yb, B2 SEL-A / SEL-P, B3 S-MISP

Written by `scripts/forward_observation.py` (frozen rules: `docs/forward_observation_checklist.md` section B; owner
decisions 2026-10-09 for B1 / B2 and 2026-10-10 for B3). Do not edit the tables by hand: each run recomputes every forward month from the start and
replaces the rows of the months it computes (one row per month, never duplicated). Returns in percent and dates
only; no vendor price levels.

**Forward window.** In-sample data end at the 2026-10-09 close. The accounts open at the **2026-10-12 close** (base
bought at that close, $10k per account); the first forward return session is the next session. Under the frozen
simulators a signal is read at a close and acted on at the next open, so the earliest T-entry is the open after the
first forward close.

**Columns.**
- *month*: calendar month (New York sessions); *n*: month count since the start (2026-10 = 1, a partial month).
- *T-trades*: trades that closed in the month (`entry→exit` as MM-DD, net return of the traded shares after costs,
  `tgt` = limit / OPP exit, `time` = time stop) and trades still open at the month's last session (`MM-DD→open`).
  B1 lists the symbol. A trade's net return = its P&L after both orders' costs / the entry value of the traded
  shares (as the research trip statistics).
- *strategy*: the month's return of the account (B1: equal-weight mean of the 18 accounts' daily returns, chained).
- *H_base*: the same account (same base, reserve, month-end resets, costs) with no T-trading. Report only.
- *H_match*: same average exposure (the main comparison). Month m uses w = the mean daily exposure the frozen
  simulator reports for the account run from the start through the last forward session of month m (exposure
  realised to date; no later data). H_match's daily return = w × the instrument's daily total return (B1: per
  account, basket mean). *w* is that exposure (B1: mean over the 18 accounts).
- *ONEQ*: buy and hold, bought at the 2026-10-12 close with one order (IBKR Tiered + 2 bp). Report only.
- *excess vs H_match*: strategy − H_match for the month, in percentage points.
- *cum. excess vs H_match*: (strategy chained from the start) − (H_match chained from the start), percentage points.
- *t*: t of the monthly excess vs H_match from the start through the month (mean / sd × √n), shown from n = 3.
- *sessions*: first..last forward session of the month in the data (count).
- *status*: `final` once the data hold a session of a later month; otherwise `provisional`. The frozen simulators
  treat the window's last session specially (an open T-trade is closed at that close with its costs, no month-end
  reset, no new signal), so the month holding the last session of the data is recomputed by the next run. A
  provisional row is replaced by the next run; a final row should never change (the runner warns if it does).

**Evaluation (fixed 2026-10-09).** Main comparison H_match. No verdict before 24 months. At 36 months the verdict is
positive only if the cumulative excess over H_match is > 0 and the monthly-excess t is ≥ 2. No early abandon rule;
observed, not traded.

The B3 table (S-MISP short overlay) has its own columns and evaluation; they are described above that table.

## Status

- As-of date of the last run: 2026-12-21; data through: 2026-12-21.
- B1 S3-Yb (U18 basket): 3 month(s) through 2026-12; cumulative excess vs H_match +0.04 pp, monthly-excess t +0.20; no verdict before month 24, verdict at month 36.
- B2 SEL-A (QQQ, config 29876): 3 month(s) through 2026-12; cumulative excess vs H_match -0.50 pp, monthly-excess t -0.92; no verdict before month 24, verdict at month 36.
- B2 SEL-P (QQQ, config 29916): 3 month(s) through 2026-12; cumulative excess vs H_match -0.50 pp, monthly-excess t -0.92; no verdict before month 24, verdict at month 36.
- B3 S-MISP short overlay (N=10, k=20%, MN): 2 month(s) through 2026-12; cumulative excess vs ONEQ +1.40 pp; no verdict before month 24, verdict at month 36.

## B1 S3-Yb (U18 basket)

Rule: config `S3-Yb`, stock parameters (`scripts/research_selective_t.py`).

<!-- table:B1:start -->
| month | n | T-trades | strategy | H_base | H_match | w | ONEQ | excess vs H_match (pp) | cum. excess vs H_match (pp) | t | sessions | status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-10 | 1 | INTC 10-14→open; AMD 10-19→open; META 10-23→open; GOOGL 10-30→open | -4.58% | -3.99% | -4.49% | 0.750 | -6.65% | -0.09 | -0.09 |  | 10-13..10-30 (14) | final |
| 2026-11 | 2 | INTC 10-14→11-10 -41.67% time; AMD 10-19→11-12 +5.92% tgt; META 10-23→11-13 +0.28% tgt; GOOGL 10-30→11-12 +5.92% tgt; AVGO 11-06→11-10 +5.92% tgt; CSCO 11-06→11-12 +5.92% tgt; NVDA 11-06→open; INTC 11-11→open; AMD 11-23→open; QCOM 11-23→11-25 +1.90% tgt; TSLA 11-23→11-23 +2.61% tgt | -0.49% | -0.67% | -0.64% | 0.759 | -3.74% | +0.15 | +0.05 |  | 11-02..11-30 (20) | final |
| 2026-12 | 3 | NVDA 11-06→12-04 -27.43% time; INTC 11-11→12-09 -6.77% time; AMD 11-23→12-17 +5.92% tgt; MSFT 12-07→12-21 +1.07% tgt; NVDA 12-07→12-17 +5.91% tgt; TSLA 12-10→12-14 +5.92% tgt | +2.39% | +2.13% | +2.40% | 0.758 | +2.33% | -0.02 | +0.04 | +0.20 | 12-01..12-21 (15) | provisional |
<!-- table:B1:end -->

## B2 SEL-A (QQQ, config 29876)

Rule: config 29876 `RSI2 p2 B OPP H10 1/2 res25 ALL` (`scripts/research_t_grid.py`).

<!-- table:SEL-A:start -->
| month | n | T-trades | strategy | H_base | H_match | w | ONEQ | excess vs H_match (pp) | cum. excess vs H_match (pp) | t | sessions | status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-10 | 1 | 10-19→10-22 -0.89% tgt | -5.76% | -5.57% | -5.88% | 0.787 | -6.65% | +0.12 | +0.12 |  | 10-13..10-30 (14) | final |
| 2026-11 | 2 | 11-23→11-24 -2.49% tgt | -3.95% | -3.42% | -3.41% | 0.757 | -3.74% | -0.54 | -0.40 |  | 11-02..11-30 (20) | final |
| 2026-12 | 3 | none | +2.32% | +2.30% | +2.43% | 0.747 | +2.33% | -0.11 | -0.50 | -0.92 | 12-01..12-21 (15) | provisional |
<!-- table:SEL-A:end -->

## B2 SEL-P (QQQ, config 29916)

Rule: config 29916 `RSI2 p2 B OPP H20 1 res25 ALL` (`scripts/research_t_grid.py`).

<!-- table:SEL-P:start -->
| month | n | T-trades | strategy | H_base | H_match | w | ONEQ | excess vs H_match (pp) | cum. excess vs H_match (pp) | t | sessions | status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-10 | 1 | 10-19→10-22 -0.89% tgt | -5.76% | -5.57% | -5.88% | 0.787 | -6.65% | +0.12 | +0.12 |  | 10-13..10-30 (14) | final |
| 2026-11 | 2 | 11-23→11-24 -2.49% tgt | -3.95% | -3.42% | -3.41% | 0.757 | -3.74% | -0.54 | -0.40 |  | 11-02..11-30 (20) | final |
| 2026-12 | 3 | none | +2.32% | +2.30% | +2.43% | 0.747 | +2.33% | -0.11 | -0.50 | -0.92 | 12-01..12-21 (15) | provisional |
<!-- table:SEL-P:end -->

## B3 S-MISP short overlay (N=10, k=20%, MN)

Rule: configuration S-MISP N=10 k=20% MN of `docs/research_ledger_short_overlay.md` section 0 (frozen code
`scripts/research_short_overlay.py`; fresh monthly signal from `scripts/forward_smisp.py`; checklist section B3).
Observed, not traded.

**Forward window.** In-sample data end at the 2026-10-09 close. Signal at the last session of each month, executed at
the next session's close: the first signal is the 2026-10-30 close, the account ($10k) opens at the 2026-11-02 close,
so month 1 is the partial 2026-11 measured from that close (month 24 = 2028-10, month 36 = 2029-10).

**Columns.** *shorts*: the names held after the rebalance at the close of the month's first session (whole shares,
the research simulator). *strategy*: the month's return of the simulated account (registered tiered borrow fee;
research `month_returns`, the first month from the first trade's close). *QQQ*, *ONEQ*: total return over the same
days (ONEQ is the judged benchmark). *excess vs ONEQ*: strategy − ONEQ. *short leg*: the research ideal equal-weight
loser basket (no rounding, no costs) from the month's trade close to the next trade close (dates shown), and
*short leg − QQQ* over the same days (negative is good for a short). *IBKR fee*: report only; each short's FEERATE
from the latest IBKR snapshot on or before each calendar day of that holding period: mean over the names of each
name's mean, and the maximum (% a year); names with AVAILABLE = 0 or missing from the file are listed.
*strategy at IBKR fees*: report-only sensitivity, the strategy with the IBKR fee instead of the registered tier
(each short's value approximated as an equal share of the short book). *cum. excess vs ONEQ*: (strategy chained
from the start) − (ONEQ chained from the start), percentage points. *t*: monthly-excess t vs ONEQ (shown from
n = 3). *status*: `final` once the data hold the next month's trade session; else `provisional`.

**Evaluation (fixed 2026-10-10).** No verdict before 24 months. At 36 months positive only if the cumulative excess
over ONEQ is > 0 and the monthly-excess t vs ONEQ is ≥ 2. QQQ and the short leg vs QQQ are reported alongside.
The registered tiered borrow fee is the rule; the IBKR fees are report only.

<!-- table:B3:start -->
| month | n | shorts (after the month's rebalance) | strategy | QQQ | ONEQ | excess vs ONEQ (pp) | short leg (holding period) | short leg − QQQ (pp) | IBKR fee mean / max (%/yr) | unborrowable / not in IBKR file | strategy at IBKR fees | cum. excess vs ONEQ (pp) | t | status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11 | 1 | AAOI APLD ASTS AVAV CELH CRWV IONS KTOS RGTI SMCI | -0.52% | -3.37% | -2.77% | +2.25 | -11.22% (11-02→12-01) | -9.60 | no snapshot | none | -0.52% | +2.25 |  | final |
| 2026-12 | 2 | AAOI APLD ASTS AVAV AXON CELH CRWV IONS KTOS SMCI | +1.42% | +3.19% | +2.33% | -0.91 | +5.38% (12-01→12-21) | +4.02 | no snapshot | none | +1.42% | +1.40 |  | provisional |
<!-- table:B3:end -->

## B4: seven candidates added 2026-10-24

Owner decision 2026-10-24 (`docs/forward_observation_checklist.md` section B4): M1, M2, M3, M6
(`docs/research_ledger_megacap.md` 0.4), LEV-B3 (`docs/research_ledger_sector_lev.md` B3; the S-MISP line above
keeps the name B3), V3 (`docs/research_ledger_voltarget.md`) and BT4b (`docs/research_ledger_bitcoin.md`), with the
rules frozen as registered (`quant/strategies/registry.py`), simulated by the research code
(`quant/observation/b4.py`). Observed, not traded. Returns in percent, tickers and ratios only; no price levels.

**Forward window.** Data after the 2026-10-23 close. LEV-B3 and V3 open at the **2026-10-26 close** ($10k, traded to
the target in force: B3's SMA state at the 10-23 close, V3's exposure decided at the 2026-09-30 month end); month 1
is the partial 2026-10 (month 24 = 2028-09, month 36 = 2029-09). The monthly lines take their first signal at the
**2026-10-30 month end** and open at the next close (2026-11-02, $10k); month 1 is the partial 2026-11 (month 24 =
2028-10, month 36 = 2029-10). Months are calendar months, the first one measured from the opening close.

**Columns.** *strategy*: the month's return of the simulated account (research engines, IBKR costs). *ONEQ*, *QQQ*:
buy and hold from the same opening close (one order, research costs). *excess*: strategy − benchmark (pp).
*cum. excess*: (strategy chained from the start) − (benchmark chained from the start), pp. *t*: monthly-excess t
(mean / sd × √n, shown from n = 3). *status*: `final` once the line itself holds a session of a later month (a
mega-cap line waits for its month-end signal file, BT4b for the BTC close of the session, i.e. 00:00 UTC);
otherwise `provisional`, replaced by the next run. Matched comparisons: LEV-B3 vs **constant 1.37x** (63% QQQ +
37% QLD, monthly; the audit's benchmark); V3 vs **the constant portfolio at V3's average realised exposure ē to
date** (month m uses ē from the start through m's last session); BT4b vs QQQ alone; the mega-cap lines are fully
invested, their matched comparison is QQQ.

**Evaluation (fixed 2026-10-24, before any forward data).** No verdict before 24 months. At 36 months a line is
positive only if its cumulative excess over ONEQ is > 0 **and** its monthly-excess t vs ONEQ is ≥ 2. The matched
comparison is reported alongside and decides whether there is any edge beyond leverage / exposure: only with a
cumulative excess > 0 and t ≥ 2 against it too; otherwise a positive result vs ONEQ is recorded as exposure, not an
edge. No early abandon rule. 36 months has low power for these high-tracking-error lines (checklist B4).

### B4 status

- As-of date of the B4 run: 2026-12-21.
- B4 M1 mega-cap top 10, equal weight: 2 month(s) through 2026-12; cumulative excess vs ONEQ +1.64 pp; vs QQQ +1.42 pp; no verdict before month 24, verdict at month 36.
- B4 M2 mega-cap top 5, equal weight: 2 month(s) through 2026-12; cumulative excess vs ONEQ -4.34 pp; vs QQQ -4.56 pp; no verdict before month 24, verdict at month 36.
- B4 M3 mega-cap top 20, best 5 by 6-month momentum: 2 month(s) through 2026-12; cumulative excess vs ONEQ +2.15 pp; vs QQQ +1.92 pp; no verdict before month 24, verdict at month 36.
- B4 M6 mega-cap top 10, cap-weighted: 2 month(s) through 2026-12; cumulative excess vs ONEQ -2.14 pp; vs QQQ -2.36 pp; no verdict before month 24, verdict at month 36.
- B4 LEV-B3 QQQ SMA200 1.5x / 1.0x (sector_lev B3): 3 month(s) through 2026-12; cumulative excess vs ONEQ -4.56 pp, t -1.17; vs constant 1.37x -1.40 pp, t -2.92; no verdict before month 24, verdict at month 36.
- B4 V3 QQQ volatility target (long-run vol / 20-day vol, cap 1.5x): 3 month(s) through 2026-12; cumulative excess vs ONEQ -3.73 pp, t -1.28; vs constant ē to date -0.20 pp, t -1.18; no verdict before month 24, verdict at month 36.
- B4 BT4b 90% QQQ + 10% BTC, monthly: 2 month(s) through 2026-12; cumulative excess vs ONEQ -4.39 pp; vs QQQ -4.61 pp; no verdict before month 24, verdict at month 36.

### B4 M1 mega-cap top 10, equal weight

Top 10 Nasdaq common stocks by point-in-time market cap (one class per company), equal weight. Signal at each month's last session from fresh data (Nasdaq listing after the close, SEC filings before it, Alpaca / Yahoo prices; `state/forward_observation/megacap/m_<date>.csv`), traded at the next close; 25% rebalance band, IBKR costs. *holdings*: the targets executed in the month.

<!-- table:M1:start -->
| month | n | holdings after the month's rebalance | strategy | ONEQ | QQQ | excess vs ONEQ (pp) | excess vs QQQ (pp) | cum. excess vs ONEQ (pp) | t vs ONEQ | cum. excess vs QQQ (pp) | t vs QQQ | sessions | status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11 | 1 | AAPL NVDA MSFT GOOGL AMZN SPCX AVGO META TSLA MU | -2.09% | -2.77% | -3.37% | +0.68 | +1.28 | +0.68 |  | +1.28 |  | 11-03..11-30 (19) | final |
| 2026-12 | 2 | AAPL NVDA GOOGL MSFT AMZN SPCX META AVGO TSLA WMT | +3.30% | +2.33% | +3.19% | +0.97 | +0.11 | +1.64 |  | +1.42 |  | 12-01..12-21 (15) | provisional |
<!-- table:M1:end -->

### B4 M2 mega-cap top 5, equal weight

Top 5 by point-in-time market cap, equal weight. Signal at each month's last session from fresh data (Nasdaq listing after the close, SEC filings before it, Alpaca / Yahoo prices; `state/forward_observation/megacap/m_<date>.csv`), traded at the next close; 25% rebalance band, IBKR costs. *holdings*: the targets executed in the month.

<!-- table:M2:start -->
| month | n | holdings after the month's rebalance | strategy | ONEQ | QQQ | excess vs ONEQ (pp) | excess vs QQQ (pp) | cum. excess vs ONEQ (pp) | t vs ONEQ | cum. excess vs QQQ (pp) | t vs QQQ | sessions | status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11 | 1 | AAPL NVDA MSFT GOOGL AMZN | -2.48% | -2.77% | -3.37% | +0.29 | +0.89 | +0.29 |  | +0.89 |  | 11-03..11-30 (19) | final |
| 2026-12 | 2 | AAPL NVDA GOOGL MSFT AMZN | -2.43% | +2.33% | +3.19% | -4.76 | -5.62 | -4.34 |  | -4.56 |  | 12-01..12-21 (15) | provisional |
<!-- table:M2:end -->

### B4 M3 mega-cap top 20, best 5 by 6-month momentum

Among the top 20 by market cap, the 5 with the best 126-session total return, equal weight. Signal at each month's last session from fresh data (Nasdaq listing after the close, SEC filings before it, Alpaca / Yahoo prices; `state/forward_observation/megacap/m_<date>.csv`), traded at the next close; 25% rebalance band, IBKR costs. *holdings*: the targets executed in the month.

<!-- table:M3:start -->
| month | n | holdings after the month's rebalance | strategy | ONEQ | QQQ | excess vs ONEQ (pp) | excess vs QQQ (pp) | cum. excess vs ONEQ (pp) | t vs ONEQ | cum. excess vs QQQ (pp) | t vs QQQ | sessions | status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11 | 1 | PANW MU AMD PLTR MSFT | -4.00% | -2.77% | -3.37% | -1.23 | -0.63 | -1.23 |  | -0.63 |  | 11-03..11-30 (19) | final |
| 2026-12 | 2 | PANW COST AAPL WMT MSFT | +5.88% | +2.33% | +3.19% | +3.55 | +2.69 | +2.15 |  | +1.92 |  | 12-01..12-21 (15) | provisional |
<!-- table:M3:end -->

### B4 M6 mega-cap top 10, cap-weighted

Top 10 by market cap, weighted by market cap (a sanity line: should track QQQ). Signal at each month's last session from fresh data (Nasdaq listing after the close, SEC filings before it, Alpaca / Yahoo prices; `state/forward_observation/megacap/m_<date>.csv`), traded at the next close; 25% rebalance band, IBKR costs. *holdings*: the targets executed in the month.

<!-- table:M6:start -->
| month | n | holdings after the month's rebalance | strategy | ONEQ | QQQ | excess vs ONEQ (pp) | excess vs QQQ (pp) | cum. excess vs ONEQ (pp) | t vs ONEQ | cum. excess vs QQQ (pp) | t vs QQQ | sessions | status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11 | 1 | AAPL NVDA MSFT GOOGL AMZN SPCX AVGO META TSLA MU | -3.02% | -2.77% | -3.37% | -0.25 | +0.35 | -0.25 |  | +0.35 |  | 11-03..11-30 (19) | final |
| 2026-12 | 2 | AAPL NVDA GOOGL MSFT AMZN SPCX META AVGO TSLA WMT | +0.39% | +2.33% | +3.19% | -1.94 | -2.80 | -2.14 |  | -2.36 |  | 12-01..12-21 (15) | provisional |
<!-- table:M6:end -->

### B4 LEV-B3 QQQ SMA200 1.5x / 1.0x (sector_lev B3)

QQQ adjusted close vs its 200-session SMA with a 2% band: on (above 1.02 × SMA) → 50% QQQ + 50% QLD (1.5x), off (below 0.98 × SMA) → 100% QQQ; traded at the close after a state change and after each month end. *SMA200 state*: at the month's last session; in parentheses the switches decided in the month (→on / →off at that close, traded at the next close).

<!-- table:LEV-B3:start -->
| month | n | SMA200 state | exposure (mean held) | strategy | constant 1.37x | excess vs 1.37x (pp) | ONEQ | QQQ | excess vs ONEQ (pp) | cum. excess vs ONEQ (pp) | t vs ONEQ | cum. excess vs 1.37x (pp) | t vs 1.37x | sessions | status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-10 | 1 | on | 1.502 | -4.61% | -4.21% | -0.41 | -2.81% | -3.05% | -1.80 | -1.80 |  | -0.41 |  | 10-27..10-30 (4) | final |
| 2026-11 | 2 | off (→off 11-05) | 1.124 | -7.37% | -7.10% | -0.26 | -3.74% | -4.68% | -3.63 | -5.20 |  | -0.63 |  | 11-02..11-30 (20) | final |
| 2026-12 | 3 | off | 1.000 | +3.19% | +4.03% | -0.84 | +2.33% | +3.19% | +0.86 | -4.56 | -1.17 | -1.40 | -2.92 | 12-01..12-21 (15) | provisional |
<!-- table:LEV-B3:end -->

### B4 V3 QQQ volatility target (long-run vol / 20-day vol, cap 1.5x)

e = min(1.5, σLR / σ20) at each month end (σLR: std of every QQQ daily return since 1999-03-11, σ20: the last 20, both × √252); e ≥ 1 → (2 − e) QQQ + (e − 1) QLD, e < 1 → e QQQ + T-bill ETF. *target e*: decided at the previous month end (traded at the month's first close; the first month: the target in force at the opening close) → decided at this month's end.

<!-- table:V3:start -->
| month | n | target e in force → next | exposure (mean held) | strategy | constant ē | ē to date | excess vs constant ē (pp) | ONEQ | QQQ | excess vs ONEQ (pp) | cum. excess vs ONEQ (pp) | t vs ONEQ | cum. excess vs constant ē (pp) | t vs constant ē | sessions | status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-10 | 1 | 1.500 → 1.187 | 1.502 | -4.61% | -4.62% | 1.502 | +0.01 | -2.81% | -3.05% | -1.80 | -1.80 |  | +0.01 |  | 10-27..10-30 (4) | final |
| 2026-11 | 2 | 1.187 → 0.563 | 1.197 | -6.34% | -6.31% | 1.248 | -0.03 | -3.74% | -4.68% | -2.60 | -4.21 |  | -0.02 |  | 11-02..11-30 (20) | final |
| 2026-12 | 3 | 0.563 | 0.597 | +2.99% | +3.19% | 0.998 | -0.20 | +2.33% | +3.19% | +0.65 | -3.73 | -1.28 | -0.20 | -1.18 | 12-01..12-21 (15) | provisional |
<!-- table:V3:end -->

### B4 BT4b 90% QQQ + 10% BTC, monthly

90% QQQ + 10% BTC (Bitstamp close of UTC day S on US session S; IBKR spot crypto costs, Paxos $0.15 a month), rebalanced at the close after each month end. *IBIT variant*: the BTC leg as IBIT (stock costs), report only.

<!-- table:BT4b:start -->
| month | n | BTC weight (mean held) | BTC | strategy | ONEQ | QQQ | excess vs ONEQ (pp) | excess vs QQQ (pp) | IBIT variant (report only) | cum. excess vs ONEQ (pp) | t vs ONEQ | cum. excess vs QQQ (pp) | t vs QQQ | sessions | status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11 | 1 | 0.093 | -22.35% | -5.27% | -2.77% | -3.37% | -2.50 | -1.90 | -5.44% | -2.50 |  | -1.90 |  | 11-03..11-30 (19) | final |
| 2026-12 | 2 | 0.085 | -24.44% | +0.40% | +2.33% | +3.19% | -1.94 | -2.80 | +0.55% | -4.39 |  | -4.61 |  | 12-01..12-21 (15) | provisional |
<!-- table:BT4b:end -->
