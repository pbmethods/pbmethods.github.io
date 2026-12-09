# Remarriage after divorce by weekly religious attendance, age at separation and sex

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-09.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/remarriage-by-attendance/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `remarriage_by_age.py`

```text
Remarriage after divorce, by sex and age when the first marriage broke up (US).

Question
    A commenter's advice: "if you're going to divorce, do it young, because you're much more likely to
    remarry". How much more likely, for men and for women?

Data
    Main: SIPP 2025 file (Census Survey of Income and Program Participation, panels 2022-2025, reference
    month December 2024, interviewed in 2025), marital-history module, via the local extract
    `us_public_data/sipp/sipp2025_marhist.parquet`. One row per person, weight WPFINWGT.
    Cross-check: CPS June 1990 Fertility and Marital History supplement (IPUMS CPS), women only (men were
    not asked marriage dates in 1990), weight FRSUPPWT.

Sample (spells)
    People whose FIRST marriage ended in divorce (SIPP EWIDIV1 == 2; CPS: once-married and now
    separated/divorced, or married 2+ times with first marriage ended by divorce, MHMAR1WIDIV == 2).
    The clock starts at the year of SEPARATION from the first spouse (SIPP TSEP1_YR, CPS MHMAR1SEPY or, for
    the once-married, MHMARLSEPY), which is when people actually become single; legal divorce usually
    comes about a year later. The event is the year of second marriage (SIPP TMAR2_YR; CPS MHMAR2Y,
    month-precise in CPS). Main SIPP sample: separations 1990-2024, so the figures describe roughly the
    last three decades rather than the 1960s-70s remarriage boom. Results for separations 1970-1989 are
    written too, for comparison.

Age at separation
    SIPP reports age (TAGE) in December 2024 and event years only, so age at separation =
    TAGE - (2024.96 - (TSEP1_YR + 0.5)), i.e. mid-year events, accurate to about +/- 1 year. CPS has the
    age at separation in months (MHAGESEP1 / MHAGESEPL), used directly.
    Bands: under 25, 25-29, 30-34, 35-39, 40-44, 45-49, 50-59.

Estimator
    Weighted Kaplan-Meier on years since separation. People still unremarried at interview are
    right-censored at the interview (SIPP: 2025.3 - (TSEP1_YR + 0.5); CPS: June 1990). The reported
    quantity is 1 - S(t), the share remarried within t = 5 and 10 years of separation, for the people
    who survive to be interviewed (so mortality is not a competing risk here: these are survivors'
    histories). SIPP years are whole years, so "within 5 years" means a second-marriage year no more than
    5 calendar years after the separation year. 95% intervals: 400 bootstrap resamples of households
    (SIPP SSUID; CPS person), since the public extract lacks the SIPP replicate weights.

Not counted
    Cohabitation. Younger divorcees increasingly re-partner without remarrying, so "remarriage" undercounts
    re-partnering, more so for recent separations.

Outputs (data/): remarriage_by_age.csv (all estimates), km_curves.csv (SIPP 1990-2024 curves by band).
```

### `remarriage_by_attendance.py`

```text
Remarriage after a first divorce, by sex, age at separation and weekly religious attendance (US).

Question
    Does the "divorce young and you'll remarry" curve (remarriage_by_age.py, SIPP 2025) look different for
    people who attend religious services weekly? SIPP and CPS do not ask about religion, so this uses the two
    US surveys that have both dated marital histories and attendance.

Data
    1. NSFH Wave 1 (National Survey of Families and Households, 1987-88, ages 19+, n = 13,007), weight AWEIGHT.
       First marriage ended in divorce (M99 == 1). Clock starts when the couple stopped living together
       (M101M, century month), or 12 months before the divorce date (M100M) when that is missing. Event:
       second marriage (M103T02M). Censored at interview (MYEAR/MMONTH).
       Age at separation = current age (M2BP01) minus years since separation, minus half a year.
       Attendance: M492A times per M492B unit (day/week/month/year), converted to times per year;
       "weekly" = 45+ times a year, "not weekly" = less (including never).
    2. NSFG 2022-23 (National Survey of Family Growth, ages 15-49), weight WGT2022_2023, as a recent check.
       First marriage ended in divorce or separation (MAREND01 1 = divorced/annulled, 2 = separated). Dates are years (NSFG public file),
       clock starts at the year the first marriage ended (MARDIS01), event = year of second marriage (MARDAT02).
       Women only: the public male file has no usable second-marriage date for men whose second marriage ended.
       Attendance: weekly now (ATTNDNOW 1-2, "once a week or more"). Attendance at age 14 (ATTND14) would
       predate the marriage, but the public file has it for under 1% of these divorcees, so it is not used.
       NSFG stops at age 49, so it only covers separations before about 45 and short follow-up for the oldest.

Estimator
    Weighted Kaplan-Meier, share remarried within 10 years of separation, as in remarriage_by_age.py, with
    400-resample person bootstrap 95% intervals. Age bands are coarser than the main chart (under 30, 30-39,
    40-59) because splitting by attendance halves the cells.

Big caveat
    NSFH attendance and NSFG "attendance now" are measured at interview, after the divorce and any
    remarriage. Remarrying can change attendance (a new spouse's church, children), and so can divorce
    (people drift away, or come back). Attendance at 14 avoids that but measures upbringing, not adult belief.
```

### `chart_attendance.py`

```text
Chart: share remarried within 10 years of separating from a first spouse, weekly religious attenders vs
everyone else, by sex and age at separation.

Reads data/remarriage_by_attendance.csv from remarriage_by_attendance.py (full method in that docstring:
NSFH Wave 1 1987-88 marital histories, weighted Kaplan-Meier, person bootstrap 95% intervals; attendance
measured at interview). Panels: A men, B women (NSFH). Writes the unmarked PNG to
Substack Notes/Unwatermarked graphs/ and the watermarked copy to Substack Notes/.
```

## Results

### `remarriage_by_attendance.csv`

| source | measure | sex | band | group | pct | lo | hi | n |
|---|---|---|---|---|---|---|---|---|
| NSFH 1987-88 | Weekly attendance at interview | Men | 30-39 | Not weekly | 67.900 | 60.100 | 74.800 | 242 |
| NSFH 1987-88 | Weekly attendance at interview | Men | 30-39 | Weekly | 69.900 | 55.700 | 81.300 | 85 |
| NSFH 1987-88 | Weekly attendance at interview | Men | 40-59 | Not weekly | 53.600 | 37.000 | 70.400 | 87 |
| NSFH 1987-88 | Weekly attendance at interview | Men | 40-59 | Weekly | 83.400 | 68.200 | 95.500 | 39 |
| NSFH 1987-88 | Weekly attendance at interview | Men | Under 30 | Not weekly | 74.300 | 70.200 | 79.100 | 595 |
| NSFH 1987-88 | Weekly attendance at interview | Men | Under 30 | Weekly | 85.200 | 76.500 | 93.600 | 120 |
| NSFH 1987-88 | Weekly attendance at interview | Women | 30-39 | Not weekly | 59.100 | 49.900 | 67.700 | 271 |
| NSFH 1987-88 | Weekly attendance at interview | Women | 30-39 | Weekly | 41.700 | 31.200 | 51.700 | 169 |
| NSFH 1987-88 | Weekly attendance at interview | Women | 40-59 | Not weekly | 29.600 | 13.500 | 45.100 | 70 |
| NSFH 1987-88 | Weekly attendance at interview | Women | 40-59 | Weekly | 41.400 | 27.400 | 54.200 | 74 |
| NSFH 1987-88 | Weekly attendance at interview | Women | Under 30 | Not weekly | 67.500 | 63.900 | 71.200 | 1060 |
| NSFH 1987-88 | Weekly attendance at interview | Women | Under 30 | Weekly | 72.000 | 67.300 | 77.900 | 463 |
| NSFH 1987-88 | Weekly attendance at interview | Men | All ages | Not weekly | 71.100 | 67.100 | 75.000 | 924 |
| NSFH 1987-88 | Weekly attendance at interview | Men | All ages | Weekly | 80.300 | 74.100 | 86.500 | 244 |
| NSFH 1987-88 | Weekly attendance at interview | Women | All ages | Not weekly | 64.100 | 60.600 | 67.100 | 1401 |
| NSFH 1987-88 | Weekly attendance at interview | Women | All ages | Weekly | 62.200 | 57.200 | 66.400 | 706 |
| NSFH 1987-88 | Weekly attendance at interview | Men | 30-39 | Everyone | 68.400 | 61.200 | 73.700 | 327 |
| NSFH 1987-88 | Weekly attendance at interview | Men | 40-59 | Everyone | 64.000 | 50.300 | 75.400 | 126 |
| NSFH 1987-88 | Weekly attendance at interview | Men | Under 30 | Everyone | 76.500 | 72.500 | 80.200 | 715 |
| NSFH 1987-88 | Weekly attendance at interview | Women | 30-39 | Everyone | 52.600 | 45.500 | 59.700 | 440 |
| NSFH 1987-88 | Weekly attendance at interview | Women | 40-59 | Everyone | 35.900 | 25.400 | 46.400 | 144 |
| NSFH 1987-88 | Weekly attendance at interview | Women | Under 30 | Everyone | 69.000 | 65.600 | 72.300 | 1523 |
| NSFG 2022-23 | Weekly attendance now | Women | 30-39 | Not weekly | 34.600 | 25.600 | 44.600 | 196 |
| NSFG 2022-23 | Weekly attendance now | Women | 30-39 | Weekly | 24.400 | 9.200 | 47.400 | 39 |
| NSFG 2022-23 | Weekly attendance now | Women | 40-59 | Not weekly | 19.800 | 2.100 | 42.900 | 46 |
| NSFG 2022-23 | Weekly attendance now | Women | 40-59 | Weekly | 5.600 | 0.000 | 20.600 | 13 |
| NSFG 2022-23 | Weekly attendance now | Women | Under 30 | Not weekly | 58.100 | 49.600 | 66.300 | 336 |
| NSFG 2022-23 | Weekly attendance now | Women | Under 30 | Weekly | 63.400 | 49.100 | 79.200 | 70 |
| NSFG 2022-23 | Weekly attendance now | Women | All ages | Not weekly | 51.000 | 43.800 | 58.300 | 578 |
| NSFG 2022-23 | Weekly attendance now | Women | All ages | Weekly | 51.900 | 38.600 | 65.200 | 122 |
| NSFG 2022-23 | Weekly attendance now | Women | 30-39 | Everyone | 32.500 | 24.400 | 41.100 | 237 |
| NSFG 2022-23 | Weekly attendance now | Women | 40-59 | Everyone | 17.600 | 2.600 | 37.300 | 60 |
| NSFG 2022-23 | Weekly attendance now | Women | Under 30 | Everyone | 59.300 | 52.500 | 65.600 | 415 |

## Notes and caveats

# Caveats: remarriage by religious attendance

- **Attendance is measured after the fact.** Both surveys ask how often people attend services at the interview,
  which comes after the divorce and after any remarriage. Remarrying can raise attendance (a new spouse's church,
  stepchildren), and divorce can lower or raise it. The men's gap in particular could be partly remarried men
  being brought to church, not churchgoers finding wives. NSFG's attendance-at-14 item would avoid this, but the
  public file has it for under 1% of these divorcees.
- **Older divorces.** NSFH was fielded in 1987-88, so most of these separations happened in the 1960s-80s,
  when remarriage was more common than today. The 2022-23 NSFG check covers recent divorces but only women aged
  15-49 (about 700), because the public male file lacks usable second-marriage dates.
- **Small cells at older ages.** The 40-59 groups have about 40-90 people each; the intervals are wide and the
  men's 83% vs 54% gap in that band rests on 39 weekly attenders.
- **Weekly vs everyone else.** "Not weekly" lumps monthly attenders with people who never go.
- **Remarriage only.** Cohabitation is not counted.
- **Separation, not divorce.** The clock starts when the couple stopped living together (NSFH) or the year the
  marriage ended (NSFG).

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `remarriage_by_age.py`

```python
"""Remarriage after divorce, by sex and age when the first marriage broke up (US).

Question
    A commenter's advice: "if you're going to divorce, do it young, because you're much more likely to
    remarry". How much more likely, for men and for women?

Data
    Main: SIPP 2025 file (Census Survey of Income and Program Participation, panels 2022-2025, reference
    month December 2024, interviewed in 2025), marital-history module, via the local extract
    `us_public_data/sipp/sipp2025_marhist.parquet`. One row per person, weight WPFINWGT.
    Cross-check: CPS June 1990 Fertility and Marital History supplement (IPUMS CPS), women only (men were
    not asked marriage dates in 1990), weight FRSUPPWT.

Sample (spells)
    People whose FIRST marriage ended in divorce (SIPP EWIDIV1 == 2; CPS: once-married and now
    separated/divorced, or married 2+ times with first marriage ended by divorce, MHMAR1WIDIV == 2).
    The clock starts at the year of SEPARATION from the first spouse (SIPP TSEP1_YR, CPS MHMAR1SEPY or, for
    the once-married, MHMARLSEPY), which is when people actually become single; legal divorce usually
    comes about a year later. The event is the year of second marriage (SIPP TMAR2_YR; CPS MHMAR2Y,
    month-precise in CPS). Main SIPP sample: separations 1990-2024, so the figures describe roughly the
    last three decades rather than the 1960s-70s remarriage boom. Results for separations 1970-1989 are
    written too, for comparison.

Age at separation
    SIPP reports age (TAGE) in December 2024 and event years only, so age at separation =
    TAGE - (2024.96 - (TSEP1_YR + 0.5)), i.e. mid-year events, accurate to about +/- 1 year. CPS has the
    age at separation in months (MHAGESEP1 / MHAGESEPL), used directly.
    Bands: under 25, 25-29, 30-34, 35-39, 40-44, 45-49, 50-59.

Estimator
    Weighted Kaplan-Meier on years since separation. People still unremarried at interview are
    right-censored at the interview (SIPP: 2025.3 - (TSEP1_YR + 0.5); CPS: June 1990). The reported
    quantity is 1 - S(t), the share remarried within t = 5 and 10 years of separation, for the people
    who survive to be interviewed (so mortality is not a competing risk here: these are survivors'
    histories). SIPP years are whole years, so "within 5 years" means a second-marriage year no more than
    5 calendar years after the separation year. 95% intervals: 400 bootstrap resamples of households
    (SIPP SSUID; CPS person), since the public extract lacks the SIPP replicate weights.

Not counted
    Cohabitation. Younger divorcees increasingly re-partner without remarrying, so "remarriage" undercounts
    re-partnering, more so for recent separations.

Outputs (data/): remarriage_by_age.csv (all estimates), km_curves.csv (SIPP 1990-2024 curves by band).
"""
from pathlib import Path

import numpy as np
import pandas as pd

ROOT = Path(__file__).resolve().parent
DATA = Path(__file__).resolve().parents[1] / "us_public_data"
OUT = ROOT / "data"
OUT.mkdir(exist_ok=True)

BANDS = [(0, 25, "Under 25"), (25, 30, "25-29"), (30, 35, "30-34"), (35, 40, "35-39"),
         (40, 45, "40-44"), (45, 50, "45-49"), (50, 60, "50-59")]
HORIZONS = (5, 10)
NBOOT = 400
rng = np.random.default_rng(20261208)


def band_of(age):
    lab = pd.Series(pd.NA, index=age.index, dtype="object")
    for lo, hi, name in BANDS:
        lab[(age >= lo) & (age < hi)] = name
    return lab


def km_cdf(t, event, w, horizons):
    """Weighted Kaplan-Meier: share with the event by each horizon (1 - S(h))."""
    order = np.argsort(t, kind="stable")
    t, event, w = t[order], event[order], w[order]
    times = np.unique(t[event])
    s, out, hi_iter = 1.0, {}, iter(sorted(horizons))
    h = next(hi_iter)
    surv_at = []
    for u in times:
        at_risk = w[t >= u].sum()
        d = w[(t == u) & event].sum()
        if at_risk > 0:
            s *= 1 - d / at_risk
        surv_at.append((u, s))
    for h in horizons:
        prior = [sv for u, sv in surv_at if u <= h]
        out[h] = 1 - (prior[-1] if prior else 1.0)
    return out, surv_at


def estimate(df, horizons=HORIZONS, cluster="cluster"):
    t, e, w = df.t.to_numpy(float), df.event.to_numpy(bool), df.w.to_numpy(float)
    point, _ = km_cdf(t, e, w, horizons)
    # cluster bootstrap
    groups = df.groupby(cluster).indices
    keys = np.array(list(groups))
    boots = {h: [] for h in horizons}
    for _ in range(NBOOT):
        pick = rng.choice(len(keys), len(keys), replace=True)
        idx = np.concatenate([groups[keys[i]] for i in pick])
        b, _ = km_cdf(t[idx], e[idx], w[idx], horizons)
        for h in horizons:
            boots[h].append(b[h])
    rows = []
    for h in horizons:
        lo, hi = np.percentile(boots[h], [2.5, 97.5])
        rows.append(dict(horizon=h, pct=100 * point[h], lo=100 * lo, hi=100 * hi,
                         n=len(df), n_event_by_h=int(((df.t <= h) & df.event).sum()),
                         n_observed_full=int((df.t >= h).sum() + ((df.t <= h) & df.event).sum())))
    return rows


# ---------------------------------------------------------------- SIPP 2025
def sipp_spells():
    d = pd.read_parquet(DATA / "sipp/sipp2025_marhist.parquet")
    d = d[(d.EWIDIV1 == 2) & d.TSEP1_YR.notna()].copy()
    d["sex"] = d.ESEX.map({1: "Men", 2: "Women"})
    d["age_sep"] = d.TAGE - (2024.96 - (d.TSEP1_YR + 0.5))
    remarried = (d.EXMAR >= 2) & d.TMAR2_YR.notna()
    d["event"] = remarried
    d["t"] = np.where(remarried, d.TMAR2_YR - d.TSEP1_YR, 2025.3 - (d.TSEP1_YR + 0.5))
    d.loc[d.t < 0, "t"] = 0  # a handful report remarriage year before separation year (rounding / coding)
    d["w"] = d.WPFINWGT
    d["cluster"] = d.SSUID
    d["sep_year"] = d.TSEP1_YR
    d["band"] = band_of(d.age_sep)
    return d[["sex", "age_sep", "band", "event", "t", "w", "cluster", "sep_year"]]


# ---------------------------------------------------------------- CPS June 1990 (women)
def cps1990_spells():
    cols = ["SEX", "AGE", "MARST", "MHMARNUM", "MHMAR1WIDIV", "MHAGESEP1", "MHMAR1SEPY", "MHMAR2Y",
            "MHMAR2M", "MHMAR1SEPM", "MHAGESEPL", "MHMARLSEPY", "MHMARLSEPM", "FRSUPPWT", "SERIAL", "PERNUM"]
    c = pd.read_parquet(DATA / "ipums/cps_00001/YEAR=1990", columns=cols)
    c = c[c.SEX == 2]
    once = c[(c.MHMARNUM == 1) & c.MARST.isin([3, 4]) & (c.MHMARLSEPY < 9000)].copy()
    once["sep_ym"] = once.MHMARLSEPY + (once.MHMARLSEPM.where(once.MHMARLSEPM <= 12, 6) - 0.5) / 12
    once["age_sep"] = once.MHAGESEPL / 12
    once["event"] = False
    once["t"] = 1990 + 5.5 / 12 - once.sep_ym
    re = c[(c.MHMARNUM >= 2) & (c.MHMAR1WIDIV == 2) & (c.MHMAR1SEPY < 9000) & (c.MHMAR2Y < 9000)].copy()
    re["sep_ym"] = re.MHMAR1SEPY + (re.MHMAR1SEPM.where(re.MHMAR1SEPM <= 12, 6) - 0.5) / 12
    re["age_sep"] = re.MHAGESEP1 / 12
    re["event"] = True
    re["t"] = (re.MHMAR2Y + (re.MHMAR2M.where(re.MHMAR2M <= 12, 6) - 0.5) / 12 - re.sep_ym).clip(lower=0)
    d = pd.concat([once, re])
    d = d[d.age_sep < 900]
    d["sex"] = "Women"
    d["w"] = d.FRSUPPWT
    d["cluster"] = d.SERIAL.astype(str) + "-" + d.PERNUM.astype(str)
    d["sep_year"] = np.floor(d.sep_ym)
    d["band"] = band_of(d.age_sep)
    return d[["sex", "age_sep", "band", "event", "t", "w", "cluster", "sep_year"]]


def run(spells, source, period, years):
    s = spells[(spells.sep_year >= years[0]) & (spells.sep_year <= years[1]) & spells.band.notna()]
    rows = []
    for (sex, band), g in s.groupby(["sex", "band"]):
        for r in estimate(g):
            rows.append(dict(source=source, period=period, sex=sex, band=band, **r))
    for sex, g in s.groupby("sex"):
        for r in estimate(g):
            rows.append(dict(source=source, period=period, sex=sex, band="All ages", **r))
    return rows


if __name__ == "__main__":
    sipp = sipp_spells()
    cps = cps1990_spells()
    print(f"SIPP first-marriage divorces: {len(sipp):,}; CPS 1990 women: {len(cps):,}")
    rows = []
    rows += run(sipp, "SIPP 2025", "Separated 1990-2024", (1990, 2024))
    rows += run(sipp, "SIPP 2025", "Separated 1970-1989", (1970, 1989))
    rows += run(cps, "CPS June 1990", "Separated 1970-1989", (1970, 1989))
    res = pd.DataFrame(rows)
    order = {name: i for i, (_, _, name) in enumerate(BANDS)} | {"All ages": 99}
    res = res.sort_values(["source", "period", "horizon", "sex", "band"], key=lambda s: s.map(order) if s.name == "band" else s)
    res.round(1).to_csv(OUT / "remarriage_by_age.csv", index=False)

    # KM curves for the main sample, for the appendix / sanity
    curves = []
    main = sipp[(sipp.sep_year >= 1990) & sipp.band.notna()]
    for (sex, band), g in main.groupby(["sex", "band"]):
        _, sa = km_cdf(g.t.to_numpy(float), g.event.to_numpy(bool), g.w.to_numpy(float), [0])
        curves += [dict(sex=sex, band=band, years=u, pct_remarried=round(100 * (1 - s), 2)) for u, s in sa if u <= 20]
    pd.DataFrame(curves).to_csv(OUT / "km_curves.csv", index=False)

    with pd.option_context("display.width", 160, "display.max_rows", 200):
        for (src, per, h), g in res.groupby(["source", "period", "horizon"], sort=False):
            print(f"\n{src} | {per} | remarried within {h} years (%)")
            print(g.pivot(index="band", columns="sex", values="pct").reindex([b[2] for b in BANDS] + ["All ages"]).round(0))
            print(g.pivot(index="band", columns="sex", values="n").reindex([b[2] for b in BANDS] + ["All ages"]))
```

### `remarriage_by_attendance.py`

```python
"""Remarriage after a first divorce, by sex, age at separation and weekly religious attendance (US).

Question
    Does the "divorce young and you'll remarry" curve (remarriage_by_age.py, SIPP 2025) look different for
    people who attend religious services weekly? SIPP and CPS do not ask about religion, so this uses the two
    US surveys that have both dated marital histories and attendance.

Data
    1. NSFH Wave 1 (National Survey of Families and Households, 1987-88, ages 19+, n = 13,007), weight AWEIGHT.
       First marriage ended in divorce (M99 == 1). Clock starts when the couple stopped living together
       (M101M, century month), or 12 months before the divorce date (M100M) when that is missing. Event:
       second marriage (M103T02M). Censored at interview (MYEAR/MMONTH).
       Age at separation = current age (M2BP01) minus years since separation, minus half a year.
       Attendance: M492A times per M492B unit (day/week/month/year), converted to times per year;
       "weekly" = 45+ times a year, "not weekly" = less (including never).
    2. NSFG 2022-23 (National Survey of Family Growth, ages 15-49), weight WGT2022_2023, as a recent check.
       First marriage ended in divorce or separation (MAREND01 1 = divorced/annulled, 2 = separated). Dates are years (NSFG public file),
       clock starts at the year the first marriage ended (MARDIS01), event = year of second marriage (MARDAT02).
       Women only: the public male file has no usable second-marriage date for men whose second marriage ended.
       Attendance: weekly now (ATTNDNOW 1-2, "once a week or more"). Attendance at age 14 (ATTND14) would
       predate the marriage, but the public file has it for under 1% of these divorcees, so it is not used.
       NSFG stops at age 49, so it only covers separations before about 45 and short follow-up for the oldest.

Estimator
    Weighted Kaplan-Meier, share remarried within 10 years of separation, as in remarriage_by_age.py, with
    400-resample person bootstrap 95% intervals. Age bands are coarser than the main chart (under 30, 30-39,
    40-59) because splitting by attendance halves the cells.

Big caveat
    NSFH attendance and NSFG "attendance now" are measured at interview, after the divorce and any
    remarriage. Remarrying can change attendance (a new spouse's church, children), and so can divorce
    (people drift away, or come back). Attendance at 14 avoids that but measures upbringing, not adult belief.
"""
from pathlib import Path

import numpy as np
import pandas as pd

from remarriage_by_age import km_cdf

ROOT = Path(__file__).resolve().parent
DATA = Path(__file__).resolve().parents[1] / "us_public_data"
OUT = ROOT / "data"
BANDS = [(0, 30, "Under 30"), (30, 40, "30-39"), (40, 60, "40-59")]
H = 10
NBOOT = 400
rng = np.random.default_rng(20261209)


def band_of(age):
    lab = pd.Series(pd.NA, index=age.index, dtype="object")
    for lo, hi, name in BANDS:
        lab[(age >= lo) & (age < hi)] = name
    return lab


def est(g):
    t, e, w = g.t.to_numpy(float), g.event.to_numpy(bool), g.w.to_numpy(float)
    p = km_cdf(t, e, w, [H])[0][H]
    b = []
    for _ in range(NBOOT):
        i = rng.integers(0, len(g), len(g))
        b.append(km_cdf(t[i], e[i], w[i], [H])[0][H])
    lo, hi = np.percentile(b, [2.5, 97.5])
    return dict(pct=100 * p, lo=100 * lo, hi=100 * hi, n=len(g))


def nsfh():
    cols = ["AWEIGHT", "M2BP01", "M2DP01", "MYEAR", "MMONTH", "M99", "M100M", "M101M", "M103NUM", "M103T02M",
            "M492A", "M492B"]
    d = pd.read_stata(DATA / "nsfh/wave1/ICPSR_06041/DS0001/06041-0001-Data.dta", columns=cols,
                      convert_categoricals=False)
    d = d[d.M99 == 1].copy()
    icm = d.MYEAR * 12 + d.MMONTH
    sep = d.M101M.where(d.M101M < 9000, d.M100M.where(d.M100M < 9000) - 12)
    d = d[sep.notna() & (sep <= icm) & (d.M2BP01 < 99)].copy()
    sep = sep[d.index]
    icm = icm[d.index]
    rem = (d.M103NUM.between(1, 5)) & (d.M103T02M < 9000)
    d["event"] = rem
    d["t"] = np.where(rem, (d.M103T02M - sep) / 12, (icm - sep) / 12).clip(min=0)
    d["age_sep"] = d.M2BP01 - (icm - sep) / 12 - 0.5
    per = d.M492B.map({1: 365, 2: 52, 3: 12, 4: 1})
    yearly = np.where(d.M492B == 6, 0, d.M492A.where(d.M492A < 99) * per)
    d["weekly"] = pd.Series(yearly, index=d.index).map(lambda v: np.nan if pd.isna(v) else v >= 45)
    d["sex"] = d.M2DP01.map({1: "Men", 2: "Women"})
    d["w"] = d.AWEIGHT
    d["band"] = band_of(d.age_sep)
    return d.dropna(subset=["weekly"])



def nsfg2223():
    base = DATA / "nsfg"
    rows = []
    for f, sexname in (("NSFG-2022-2023-FemRespPUFData.sas7bdat", "Women"),):
        d = pd.read_sas(base / f)
        d.columns = [c.upper() for c in d.columns]
        d = d[d.MAREND01.isin([1, 2]) & d.MARDIS01.notna()].copy()
        yr_int = (d.CMINTVW - 1) // 12 + 1900  # century month -> year
        second = d.MARDAT02
        rem = (d.FMARNO >= 2) & second.notna()
        d["event"] = rem
        d["t"] = np.where(rem, second - d.MARDIS01, yr_int + 0.5 - (d.MARDIS01 + 0.5)).clip(min=0)
        d["age_sep"] = d.AGE_R - (yr_int - d.MARDIS01)
        d["weekly14"] = d.ATTND14.map(lambda v: np.nan if v not in (1, 2, 3, 4, 5, 6, 7) else v in (1, 2))
        d["weeklynow"] = d.ATTNDNOW.map(lambda v: np.nan if v not in (1, 2, 3, 4, 5, 6, 7) else v in (1, 2))
        d["sex"] = sexname
        d["w"] = d.WGT2022_2023
        d["band"] = band_of(d.age_sep)
        rows.append(d[["sex", "band", "age_sep", "event", "t", "w", "weekly14", "weeklynow"]])
    return pd.concat(rows)


def table(d, flag, source, measure):
    out = []
    for (sex, band, wk), g in d.dropna(subset=["band", flag]).groupby(["sex", "band", flag]):
        out.append(dict(source=source, measure=measure, sex=sex, band=band,
                        group="Weekly" if wk else "Not weekly", **est(g)))
    for (sex, wk), g in d.dropna(subset=["band", flag]).groupby(["sex", flag]):
        out.append(dict(source=source, measure=measure, sex=sex, band="All ages",
                        group="Weekly" if wk else "Not weekly", **est(g)))
    for (sex, band), g in d.dropna(subset=["band"]).groupby(["sex", "band"]):
        out.append(dict(source=source, measure=measure, sex=sex, band=band, group="Everyone", **est(g)))
    return out


if __name__ == "__main__":
    a = nsfh()
    print(f"NSFH first-marriage divorces with attendance: {len(a):,}; weekly share "
          f"{np.average(a.weekly, weights=a.w):.0%}")
    rows = table(a, "weekly", "NSFH 1987-88", "Weekly attendance at interview")
    b = nsfg2223()
    print(f"NSFG 2022-23 first marriages ended: {len(b):,}")
    rows += table(b, "weeklynow", "NSFG 2022-23", "Weekly attendance now")
    res = pd.DataFrame(rows)
    res.round(1).to_csv(OUT / "remarriage_by_attendance.csv", index=False)
    order = [x[2] for x in BANDS] + ["All ages"]
    with pd.option_context("display.width", 200):
        for (src, m), g in res.groupby(["source", "measure"], sort=False):
            print(f"\n{src} | {m} | % remarried within {H} years of separation [95% CI] (n)")
            g = g.assign(cell=g.apply(lambda r: f"{r.pct:4.0f} [{r.lo:.0f}-{r.hi:.0f}] ({r.n})", axis=1))
            print(g.pivot(index="band", columns=["sex", "group"], values="cell").reindex(order).T.to_string())
```

### `chart_attendance.py`

```python
"""Chart: share remarried within 10 years of separating from a first spouse, weekly religious attenders vs
everyone else, by sex and age at separation.

Reads data/remarriage_by_attendance.csv from remarriage_by_attendance.py (full method in that docstring:
NSFH Wave 1 1987-88 marital histories, weighted Kaplan-Meier, person bootstrap 95% intervals; attendance
measured at interview). Panels: A men, B women (NSFH). Writes the unmarked PNG to
Substack Notes/Unwatermarked graphs/ and the watermarked copy to Substack Notes/.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

ROOT = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop/Recent Projects/Substack Notes"
RAW = NOTES / "Unwatermarked graphs/remarriage_by_attendance.png"
WM = NOTES / "remarriage_by_attendance_wm.png"

BANDS = ["Under 30", "30-39", "40-59"]
LABELS = ["Under 30", "30–39", "40–59"]

pal = pb.apply()
res = pd.read_csv(ROOT / "data/remarriage_by_attendance.csv")
res = res[res.source == "NSFH 1987-88"]

fig, axes = plt.subplots(1, 2, figsize=(11, 6.4), dpi=200, sharey=True)
fig.subplots_adjust(left=0.07, right=0.97, top=0.74, bottom=0.2, wspace=0.12)

for ax, sex, tag in zip(axes, ["Men", "Women"], ["A", "B"]):
    allages = res[(res.sex == sex) & (res.band == "All ages")].set_index("group")
    ser = {g: res[(res.sex == sex) & (res.group == g)].set_index("band").reindex(BANDS)
           for g in ("Not weekly", "Weekly")}
    for group, col, dx in (("Not weekly", pb.NAVY, -0.09), ("Weekly", pb.RED, 0.09)):
        s, other = ser[group], ser["Weekly" if group == "Not weekly" else "Not weekly"]
        x = [i + dx for i in range(len(BANDS))]
        ax.vlines(x, s.lo, s.hi, color=col, lw=1.6, alpha=0.45, zorder=2)
        ax.plot(x, s.pct, color=col, lw=2.4, marker="o", ms=8, zorder=3)
        # label sits beside the point, outside the pair (left for navy, right for red), nudged away from
        # the other series so it doesn't sit on a crossing line
        for xi, v, o in zip(x, s.pct, other.pct):
            dy = 7 if v >= o else -7
            ax.annotate(f"{v:.0f}%", (xi, v), xytext=(-8 if dx < 0 else 8, dy), textcoords="offset points",
                        ha="right" if dx < 0 else "left", va="center", fontsize=10.5, fontweight="bold",
                        color=pal["INK"], zorder=5,
                        bbox=dict(boxstyle="square,pad=0.1", fc=pal["SURFACE"], ec="none", alpha=0.85))
    a_w, a_n = allages.loc["Weekly", "pct"], allages.loc["Not weekly", "pct"]
    ax.set_title(f"{tag}  {sex}", loc="left", fontsize=13.5, fontweight="bold", color=pal["INK"], pad=26)
    ax.text(0, 1.035, f"All ages: weekly {a_w:.0f}%, not weekly {a_n:.0f}%", transform=ax.transAxes,
            fontsize=10, color=pal["INK2"])
    ax.set_xticks(range(len(BANDS)), LABELS, fontsize=11)
    ax.set_xlim(-0.5, len(BANDS) - 0.5)
    ax.set_ylim(0, 100)
    ax.set_yticks(range(0, 101, 20), [f"{v}%" for v in range(0, 101, 20)], fontsize=10.5)
    ax.set_xlabel("Age when the first marriage broke up", fontsize=10.5, labelpad=8)

# direct series labels on panel A
axA = axes[0]
axA.text(0.06, 0.06, "●", color=pb.RED, transform=axA.transAxes, fontsize=12, va="center")
axA.text(0.11, 0.06, "Attends religious services weekly", color=pal["INK"], transform=axA.transAxes,
         fontsize=10.5, fontweight="bold", va="center")
axA.text(0.06, 0.135, "●", color=pb.NAVY, transform=axA.transAxes, fontsize=12, va="center")
axA.text(0.11, 0.135, "Less than weekly or never", color=pal["INK"], transform=axA.transAxes,
         fontsize=10.5, fontweight="bold", va="center")

fig.text(0.07, 0.94, "Churchgoing divorced men remarry more. For women, only age matters",
         fontsize=17, fontweight="bold", color=pal["INK"])
fig.text(0.07, 0.895, "Share remarried within 10 years of separating from their first spouse, by religious "
         "attendance and age at separation.\nUS, divorces mostly 1960s–80s. Vertical bars: 95% interval.",
         fontsize=11.5, color=pal["INK2"], va="top", linespacing=1.35)
fig.text(0.07, 0.035,
         "Source: National Survey of Families and Households 1987–88 (n = 3,282 first marriages ended by divorce; "
         "weighted Kaplan–Meier).\nAttendance was asked at interview, after any remarriage, so it may partly be "
         "an effect of remarrying. Recent check (NSFG 2022–23,\nwomen 15–49): 52% of weekly attenders vs 51% of "
         "others remarried within 10 years. Cohabitation not counted.",
         fontsize=8.6, color=pal["MUTED"], linespacing=1.4)

fig.savefig(RAW)
print("wrote", RAW)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(RAW), str(WM)], check=True)
print("wrote", WM)
```
