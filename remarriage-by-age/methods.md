# Remarriage after divorce by age at separation and sex

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-07.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/remarriage-by-age/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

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

### `chart.py`

```text
Chart: share remarried within 10 years of separating from a first spouse, by age at separation and sex.

Reads data/remarriage_by_age.csv from remarriage_by_age.py (see that docstring for the full method:
SIPP 2025 marital histories, separations 1990-2024, weighted Kaplan-Meier, household bootstrap 95% CIs;
CPS June 1990 women, separations 1970-1989, as the historical comparison line).
Writes the unmarked PNG to Substack Notes/Unwatermarked graphs/Divorce/ and the watermarked copy to
Substack Notes/Divorce/.
```

## Results

### `remarriage_by_age.csv`

| source | period | sex | band | horizon | pct | lo | hi | n | n_event_by_h | n_observed_full |
|---|---|---|---|---|---|---|---|---|---|---|
| CPS June 1990 | Separated 1970-1989 | Women | Under 25 | 5 | 51.900 | 50.000 | 54.000 | 3103 | 1485 | 2691 |
| CPS June 1990 | Separated 1970-1989 | Women | 30-34 | 5 | 31.000 | 28.400 | 33.800 | 1531 | 422 | 1165 |
| CPS June 1990 | Separated 1970-1989 | Women | 40-44 | 5 | 21.500 | 17.700 | 25.500 | 629 | 126 | 478 |
| CPS June 1990 | Separated 1970-1989 | Women | 50-59 | 5 | 12.200 | 6.800 | 17.700 | 175 | 19 | 99 |
| CPS June 1990 | Separated 1970-1989 | Women | Under 25 | 10 | 73.300 | 71.100 | 75.200 | 3103 | 1952 | 2423 |
| CPS June 1990 | Separated 1970-1989 | Women | 30-34 | 10 | 48.900 | 45.600 | 52.200 | 1531 | 581 | 898 |
| CPS June 1990 | Separated 1970-1989 | Women | 40-44 | 10 | 34.300 | 29.100 | 39.300 | 629 | 170 | 336 |
| CPS June 1990 | Separated 1970-1989 | Women | 50-59 | 10 | 13.700 | 8.000 | 19.600 | 175 | 20 | 41 |
| SIPP 2025 | Separated 1970-1989 | Men | Under 25 | 5 | 50.900 | 44.200 | 57.100 | 284 | 153 | 311 |
| SIPP 2025 | Separated 1970-1989 | Men | 30-34 | 5 | 36.000 | 27.700 | 44.300 | 182 | 56 | 190 |
| SIPP 2025 | Separated 1970-1989 | Men | 40-44 | 5 | 24.100 | 11.600 | 37.200 | 59 | 12 | 60 |
| SIPP 2025 | Separated 1970-1989 | Men | 50-59 | 5 | 76.300 | 0.000 | 100.000 | 2 | 1 | 2 |
| SIPP 2025 | Separated 1970-1989 | Women | Under 25 | 5 | 47.800 | 42.600 | 52.800 | 512 | 260 | 566 |
| SIPP 2025 | Separated 1970-1989 | Women | 30-34 | 5 | 27.600 | 21.700 | 33.400 | 279 | 77 | 293 |
| SIPP 2025 | Separated 1970-1989 | Women | 40-44 | 5 | 26.100 | 13.900 | 39.300 | 57 | 14 | 60 |
| SIPP 2025 | Separated 1970-1989 | Women | 50-59 | 5 | 0.000 | 0.000 | 0.000 | 1 | 0 | 1 |
| SIPP 2025 | Separated 1970-1989 | Men | Under 25 | 10 | 72.600 | 64.200 | 78.900 | 284 | 210 | 293 |
| SIPP 2025 | Separated 1970-1989 | Men | 30-34 | 10 | 67.800 | 60.100 | 74.800 | 182 | 123 | 190 |
| SIPP 2025 | Separated 1970-1989 | Men | 40-44 | 10 | 35.100 | 21.500 | 48.600 | 59 | 19 | 59 |
| SIPP 2025 | Separated 1970-1989 | Men | 50-59 | 10 | 100.000 | 100.000 | 100.000 | 2 | 2 | 2 |
| SIPP 2025 | Separated 1970-1989 | Women | Under 25 | 10 | 69.700 | 65.000 | 73.900 | 512 | 358 | 524 |
| SIPP 2025 | Separated 1970-1989 | Women | 30-34 | 10 | 50.900 | 44.200 | 57.600 | 279 | 143 | 289 |
| SIPP 2025 | Separated 1970-1989 | Women | 40-44 | 10 | 37.800 | 23.500 | 53.900 | 57 | 20 | 58 |
| SIPP 2025 | Separated 1970-1989 | Women | 50-59 | 10 | 0.000 | 0.000 | 0.000 | 1 | 0 | 1 |
| SIPP 2025 | Separated 1990-2024 | Men | Under 25 | 5 | 50.600 | 42.800 | 58.400 | 217 | 97 | 231 |
| SIPP 2025 | Separated 1990-2024 | Men | 30-34 | 5 | 29.800 | 23.500 | 37.100 | 334 | 90 | 329 |
| SIPP 2025 | Separated 1990-2024 | Men | 40-44 | 5 | 26.400 | 19.300 | 33.200 | 235 | 59 | 231 |
| SIPP 2025 | Separated 1990-2024 | Men | 50-59 | 5 | 14.700 | 7.800 | 22.400 | 177 | 20 | 152 |
| SIPP 2025 | Separated 1990-2024 | Women | Under 25 | 5 | 41.400 | 34.700 | 47.500 | 325 | 132 | 358 |
| SIPP 2025 | Separated 1990-2024 | Women | 30-34 | 5 | 24.700 | 18.600 | 30.700 | 348 | 81 | 343 |
| SIPP 2025 | Separated 1990-2024 | Women | 40-44 | 5 | 21.100 | 14.900 | 27.000 | 260 | 50 | 243 |
| SIPP 2025 | Separated 1990-2024 | Women | 50-59 | 5 | 7.800 | 3.200 | 12.300 | 157 | 10 | 139 |
| SIPP 2025 | Separated 1990-2024 | Men | Under 25 | 10 | 70.900 | 64.600 | 77.800 | 217 | 136 | 205 |
| SIPP 2025 | Separated 1990-2024 | Men | 30-34 | 10 | 60.000 | 53.200 | 66.700 | 334 | 187 | 309 |
| SIPP 2025 | Separated 1990-2024 | Men | 40-44 | 10 | 42.400 | 34.800 | 49.500 | 235 | 91 | 201 |
| SIPP 2025 | Separated 1990-2024 | Men | 50-59 | 10 | 29.600 | 19.900 | 39.500 | 177 | 38 | 109 |
| SIPP 2025 | Separated 1990-2024 | Women | Under 25 | 10 | 69.700 | 63.100 | 75.500 | 325 | 212 | 320 |
| SIPP 2025 | Separated 1990-2024 | Women | 30-34 | 10 | 56.100 | 48.900 | 62.600 | 348 | 172 | 321 |
| SIPP 2025 | Separated 1990-2024 | Women | 40-44 | 10 | 29.200 | 22.400 | 36.200 | 260 | 71 | 219 |
| SIPP 2025 | Separated 1990-2024 | Women | 50-59 | 10 | 12.200 | 6.500 | 18.400 | 157 | 15 | 104 |

_Every 2th row of 80 shown; full file: [remarriage_by_age.csv](remarriage_by_age.csv)._

## Notes and caveats

# Caveats: remarriage by age at divorce

- **Separation, not divorce.** The clock starts when the first marriage broke up (the separation year), because
  that is when people become single. Legal divorce usually follows about a year later, so "age at divorce" runs
  about a year older than the ages shown, and "within 10 years of divorce" would be somewhat higher than "within
  10 years of separation" would suggest.
- **Remarriage only.** Cohabiting with a new partner is not counted. Re-partnering without remarrying has grown,
  especially among younger divorcees, so these figures understate how many people find a new partner.
- **Survivors.** These are histories reported by people alive at interview in 2025. People who died within ten
  years of separating are not in the data, which matters little before 50.
- **Age is approximate in SIPP.** SIPP gives event years and current age, not birth dates, so age at separation is
  accurate to about ±1 year; a few people fall into the neighbouring age band.
- **Small cells at older ages.** About 150–360 people per sex and age band. The intervals are shown; the women's
  drop between 30–34 and 35–39 (56% to 30%) is sharper than in the 1990 CPS data and is probably partly noise.
- **Correlation, not a treatment effect.** "Divorce young and you'll remarry" compares different people. Those who
  divorce at 25 differ from those who divorce at 45 (children, income, health, how long they were married), and
  the chart does not tell any one person what waiting would cost them. It describes who remarries, not what a
  given person would do.
- **Comparison line.** The 1990 CPS asked marriage dates of women only, so the historical line is for women.
  SIPP has no replicate weights in the local extract; intervals are household bootstrap with the final weights.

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

### `chart.py`

```python
"""Chart: share remarried within 10 years of separating from a first spouse, by age at separation and sex.

Reads data/remarriage_by_age.csv from remarriage_by_age.py (see that docstring for the full method:
SIPP 2025 marital histories, separations 1990-2024, weighted Kaplan-Meier, household bootstrap 95% CIs;
CPS June 1990 women, separations 1970-1989, as the historical comparison line).
Writes the unmarked PNG to Substack Notes/Unwatermarked graphs/Divorce/ and the watermarked copy to
Substack Notes/Divorce/.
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
RAW = NOTES / "Unwatermarked graphs/Divorce/remarriage_by_age_at_divorce.png"
WM = NOTES / "Divorce/remarriage_by_age_at_divorce_wm.png"
RAW.parent.mkdir(parents=True, exist_ok=True)
WM.parent.mkdir(parents=True, exist_ok=True)

BANDS = ["Under 25", "25-29", "30-34", "35-39", "40-44", "45-49", "50-59"]
LABELS = ["Under 25", "25–29", "30–34", "35–39", "40–44", "45–49", "50–59"]

pal = pb.apply()
res = pd.read_csv(ROOT / "data/remarriage_by_age.csv")
res = res[(res.horizon == 10) & res.band.isin(BANDS)]


def series(source, period, sex):
    s = res[(res.source == source) & (res.period == period) & (res.sex == sex)].set_index("band").reindex(BANDS)
    return s


men = series("SIPP 2025", "Separated 1990-2024", "Men")
women = series("SIPP 2025", "Separated 1990-2024", "Women")
cps = series("CPS June 1990", "Separated 1970-1989", "Women")

fig, ax = plt.subplots(figsize=(10, 6.6), dpi=200)
fig.subplots_adjust(left=0.075, right=0.86, top=0.80, bottom=0.17)
x = range(len(BANDS))

ax.plot(x, cps.pct, color=pb.GRAYS[0], lw=1.6, ls=(0, (4, 3)), zorder=2)
for s, col in ((men, pb.NAVY), (women, pb.RED)):
    ax.fill_between(x, s.lo, s.hi, color=col, alpha=0.10, lw=0, zorder=1)
    ax.plot(x, s.pct, color=col, lw=2.6, marker="o", ms=7, zorder=3)

# value labels: men above, women below where they diverge
for i in x:
    m, w = men.pct.iloc[i], women.pct.iloc[i]
    up, dn = (m, w) if m >= w else (w, m)
    gap = up - dn
    ax.annotate(f"{m:.0f}%", (i, m), xytext=(0, 9 if m >= w else -17), textcoords="offset points",
                ha="center", fontsize=10.5, fontweight="bold", color=pal["INK"])
    if gap >= 4:
        ax.annotate(f"{w:.0f}%", (i, w), xytext=(0, -17 if m >= w else 9), textcoords="offset points",
                    ha="center", fontsize=10.5, fontweight="bold", color=pal["INK"])
    else:
        ax.annotate(f"{w:.0f}%", (i, w), xytext=(0, -17), textcoords="offset points",
                    ha="center", fontsize=10.5, fontweight="bold", color=pal["INK"])

# direct series labels at the right end
last = len(BANDS) - 1
ax.text(last + 0.18, men.pct.iloc[-1] + 1, "Men", color=pal["INK"], fontsize=12, fontweight="bold", va="center")
ax.text(last + 0.18, women.pct.iloc[-1] - 1, "Women", color=pal["INK"], fontsize=12, fontweight="bold", va="center")
ax.text(last + 0.18, cps.pct.iloc[-1] + 5.5, "Women,\nseparated\n1970–89", color=pal["INK2"], fontsize=9.5,
        va="center", linespacing=1.1)

ax.set_xticks(list(x), LABELS, fontsize=11)
ax.set_xlim(-0.35, last + 0.35)
ax.set_ylim(0, 85)
ax.set_yticks(range(0, 81, 20), [f"{v}%" for v in range(0, 81, 20)], fontsize=10.5)
ax.set_xlabel("Age when the first marriage broke up (separation)", fontsize=11, labelpad=8)

fig.text(0.075, 0.935, "Split up young and you’ll probably remarry. After 35, most women don’t",
         fontsize=17, fontweight="bold", color=pal["INK"])
fig.text(0.075, 0.878, "Share of Americans remarried within 10 years of separating from their first spouse, "
         "by age at separation.\nSeparations 1990–2024. Shading: 95% interval.",
         fontsize=11.5, color=pal["INK2"], va="top", linespacing=1.35)
fig.text(0.075, 0.045,
         "Source: Census SIPP 2025 marital histories (n = 3,774 first marriages ended by divorce; weighted Kaplan–Meier, "
         "people not yet remarried are censored at interview).\n"
         "Dashed: CPS June 1990 supplement, women separated 1970–89 (men not asked). "
         "Cohabitation not counted. Age at separation ±1 year in SIPP.",
         fontsize=8.6, color=pal["MUTED"], linespacing=1.4)

fig.savefig(RAW)
print("wrote", RAW)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(RAW), str(WM)], check=True)
print("wrote", WM)
```
