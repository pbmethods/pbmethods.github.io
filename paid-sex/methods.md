# Men who pay for sex: GSS 1991-2024 and Natsal 1990-2010

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-12.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/paid-sex/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `paid_sex_chart.py`

```text
Share of men who report paying for sex: US (GSS 1991-2024) and Britain (Natsal 1990-2010).

Data
----
US, General Social Survey (GSS) cumulative file 1972-2024, release 3a (`gss7224_r3a.dta`).
  * EVPAIDSX (1991-2022): "Thinking about the time since your 18th birthday, have you ever had sex
    with a person you paid or who paid you for sex?"
  * SEXPAID (2024): the same question under a new mnemonic ("Ever had sex with a person you paid or
    who paid you for sex"). Spliced onto EVPAIDSX as one series.
  * Men only (SEX == 1), adults 18+. "Yes" over "yes" + "no"; don't know, refused, no answer, skipped
    and not-asked are dropped. The item sits in the self-administered sexual-behaviour module, so most
    years ask it of a ballot subset (n of men per year 520-1,150).
  * Weight: WTSSPS (the GSS post-stratified weight available for every year). 95% intervals use a
    Kish effective sample size, which ignores the GSS cluster design and so is somewhat too narrow.
  * Two lines: all men 18+, and men 18-44 (the age band closest to Natsal's trend tables).

Britain, National Surveys of Sexual Attitudes and Lifestyles (Natsal).
  * Natsal-1 (1990-91), Natsal-2 (1999-2001), Natsal-3 (2010-12): men aged 16-44 who "paid for sex in
    the past 5 years", from Mercer et al. 2013, Lancet 382:1781-94, Table 4 (2.1%, 4.3%, 4.0%).
  * Check against the microdata: Natsal-3 EUL file (UKDA 7799, `paid5yrs`, weight `total_wt`) gives
    4.0% for men 16-44, matching the published figure. The script recomputes it and stops if it
    drifts by more than 0.2 points.
  * Natsal-4 (2022-24) results were published in the Lancet in 2026, but the trend paper's abstract
    reports no paying-for-sex figure and its microdata are not in this repo, so Britain stops at 2010.

The two countries' measures differ (ever since 18 vs past 5 years; 18+ vs 16-44), so they are drawn
in separate panels and should not be compared level to level, only by direction.

Outputs: paid_sex_series.csv next to this script; the chart to the Substack Notes folder (watermarked)
and its Unwatermarked graphs/ subfolder.
```

## Results

### `paid_sex_series.csv`

| year | pct | lo | hi | n | source | group | measure |
|---|---|---|---|---|---|---|---|
| 1991 | 17.360 | 13.650 | 21.070 | 522.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 1993 | 17.510 | 14.130 | 20.900 | 617.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 1994 | 15.460 | 13.130 | 17.780 | 1149.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 1996 | 16.980 | 14.540 | 19.430 | 1133.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 1998 | 13.670 | 11.260 | 16.080 | 1023.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 2000 | 15.140 | 12.670 | 17.600 | 1008.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 2002 | 12.810 | 10.430 | 15.200 | 993.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 2004 | 12.890 | 10.470 | 15.310 | 1000.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 2006 | 14.540 | 11.960 | 17.130 | 1021.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 2008 | 16.010 | 12.990 | 19.030 | 799.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 2010 | 11.860 | 9.050 | 14.670 | 794.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 2012 | 9.360 | 6.790 | 11.930 | 766.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 2014 | 9.650 | 7.590 | 11.710 | 1029.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 2016 | 11.060 | 8.400 | 13.710 | 789.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 2018 | 8.500 | 5.690 | 11.300 | 635.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 2021 | 9.680 | 7.440 | 11.920 | 1009.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 2022 | 8.500 | 5.100 | 11.900 | 692.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 2024 | 8.830 | 6.250 | 11.410 | 910.000 | GSS (US) | men 18+ | ever paid or was paid for sex since 18 |
| 1991 | 13.280 | 8.940 | 17.630 | 320.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 1993 | 14.820 | 10.630 | 19.000 | 361.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 1994 | 11.680 | 8.910 | 14.440 | 648.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 1996 | 13.000 | 10.120 | 15.870 | 663.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 1998 | 12.070 | 9.070 | 15.070 | 598.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 2000 | 10.580 | 7.780 | 13.380 | 576.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 2002 | 8.210 | 5.580 | 10.840 | 545.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 2004 | 7.500 | 4.800 | 10.200 | 526.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 2006 | 7.240 | 4.420 | 10.060 | 480.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 2008 | 13.210 | 9.120 | 17.300 | 374.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 2010 | 8.340 | 4.850 | 11.830 | 360.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 2012 | 3.290 | 1.070 | 5.510 | 376.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 2014 | 5.620 | 3.200 | 8.040 | 455.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 2016 | 8.430 | 5.150 | 11.710 | 378.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 2018 | 7.080 | 3.260 | 10.890 | 292.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 2021 | 5.660 | 2.580 | 8.740 | 343.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 2022 | 4.540 | 0.330 | 8.750 | 293.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 2024 | 6.530 | 2.990 | 10.070 | 370.000 | GSS (US) | men 18-44 | ever paid or was paid for sex since 18 |
| 1990 | 2.100 |  |  |  | Natsal (Britain) | men 16-44 | paid for sex in past 5 years |
| 2000 | 4.300 |  |  |  | Natsal (Britain) | men 16-44 | paid for sex in past 5 years |
| 2010 | 4.000 |  |  |  | Natsal (Britain) | men 16-44 | paid for sex in past 5 years |

## Notes and caveats

# Caveats: men paying for sex, GSS and Natsal

- **The GSS question is two-way.** It asks whether the respondent has had sex with someone "you paid or who
  paid you". For men this is mostly paying, but the series is not purely "visited a prostitute".
- **"Ever since 18" is a stock, not a flow.** The US decline mixes less paying now with cohort turnover: men
  who came of age before the 1970s, when paying was more common, have been aging out of the sample. The
  18–44 line falls too (about 14% in 1991–93 to about 6% in 2021–24), so the drop is not only older cohorts dying off.
- **Mode changes.** GSS 2021 was web-only and 2022/2024 mixed web and face-to-face. The item was already
  self-completed before 2021, which limits but does not rule out a mode effect. Nothing jumps at 2021.
- **2024 item renamed** (SEXPAID instead of EVPAIDSX) with the same wording; treated as one series.
- **Intervals** use a Kish effective sample size and ignore clustering, so they are somewhat too narrow.
- **Natsal is a different measure** (past five years, ages 16–44, Britain), so compare its direction with
  the GSS, not its level. Natsal-4 (2022–24) is published but does not report this measure in the trend
  paper's abstract, and its microdata are not in hand; Britain therefore stops at 2010–12.
- Social desirability and stigma bias reports of paying for sex downward in both surveys, probably by an
  amount that changes over time.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `paid_sex_chart.py`

```python
"""Share of men who report paying for sex: US (GSS 1991-2024) and Britain (Natsal 1990-2010).

Data
----
US, General Social Survey (GSS) cumulative file 1972-2024, release 3a (`gss7224_r3a.dta`).
  * EVPAIDSX (1991-2022): "Thinking about the time since your 18th birthday, have you ever had sex
    with a person you paid or who paid you for sex?"
  * SEXPAID (2024): the same question under a new mnemonic ("Ever had sex with a person you paid or
    who paid you for sex"). Spliced onto EVPAIDSX as one series.
  * Men only (SEX == 1), adults 18+. "Yes" over "yes" + "no"; don't know, refused, no answer, skipped
    and not-asked are dropped. The item sits in the self-administered sexual-behaviour module, so most
    years ask it of a ballot subset (n of men per year 520-1,150).
  * Weight: WTSSPS (the GSS post-stratified weight available for every year). 95% intervals use a
    Kish effective sample size, which ignores the GSS cluster design and so is somewhat too narrow.
  * Two lines: all men 18+, and men 18-44 (the age band closest to Natsal's trend tables).

Britain, National Surveys of Sexual Attitudes and Lifestyles (Natsal).
  * Natsal-1 (1990-91), Natsal-2 (1999-2001), Natsal-3 (2010-12): men aged 16-44 who "paid for sex in
    the past 5 years", from Mercer et al. 2013, Lancet 382:1781-94, Table 4 (2.1%, 4.3%, 4.0%).
  * Check against the microdata: Natsal-3 EUL file (UKDA 7799, `paid5yrs`, weight `total_wt`) gives
    4.0% for men 16-44, matching the published figure. The script recomputes it and stops if it
    drifts by more than 0.2 points.
  * Natsal-4 (2022-24) results were published in the Lancet in 2026, but the trend paper's abstract
    reports no paying-for-sex figure and its microdata are not in this repo, so Britain stops at 2010.

The two countries' measures differ (ever since 18 vs past 5 years; 18+ vs 16-44), so they are drawn
in separate panels and should not be compared level to level, only by direction.

Outputs: paid_sex_series.csv next to this script; the chart to the Substack Notes folder (watermarked)
and its Unwatermarked graphs/ subfolder.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import pyreadstat

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
DATA = HERE.parent / "us_public_data"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
STEM = "paid_sex_men"

# ---------- GSS ----------
gss, _ = pyreadstat.read_dta(str(DATA / "GSS_stata" / "gss7224_r3a.dta"), encoding="latin1",
                             usecols=["year", "sex", "age", "evpaidsx", "sexpaid", "wtssps"])
gss["y"] = np.where(gss.year == 2024, gss.sexpaid, gss.evpaidsx)
men = gss[(gss.sex == 1) & gss.y.isin([1, 2]) & gss.wtssps.notna()].copy()
men["y"] = (men.y == 1).astype(float)


def wprop(g):
    w = g.wtssps.to_numpy()
    p = np.average(g.y, weights=w)
    neff = w.sum() ** 2 / (w ** 2).sum()
    se = np.sqrt(p * (1 - p) / neff)
    return pd.Series({"pct": 100 * p, "lo": 100 * (p - 1.96 * se), "hi": 100 * (p + 1.96 * se), "n": len(g)})


rows = []
for lab, sub in [("18+", men), ("18-44", men[men.age.between(18, 44)])]:
    r = sub.groupby("year")[["y", "wtssps"]].apply(wprop).reset_index()
    r["source"], r["group"], r["measure"] = "GSS (US)", f"men {lab}", "ever paid or was paid for sex since 18"
    rows.append(r)

# ---------- Natsal ----------
n3, _ = pyreadstat.read_dta(str(DATA / "NATSAL" / "UKDA-7799-stata" / "stata" / "stata11" /
                                 "eul_natsal_2010_for_archive.dta"), encoding="latin1",
                            usecols=["rsex", "dage", "paid5yrs", "total_wt"])
n3 = n3[(n3.rsex == 1) & (n3.dage <= 44) & n3.paid5yrs.isin([0, 1])]
n3_check = 100 * np.average(n3.paid5yrs, weights=n3.total_wt)
assert abs(n3_check - 4.0) < 0.2, f"Natsal-3 microdata {n3_check:.2f}% vs published 4.0%"
natsal = pd.DataFrame({"year": [1990, 2000, 2010], "pct": [2.1, 4.3, 4.0],
                       "lo": np.nan, "hi": np.nan, "n": np.nan,
                       "wave": ["Natsal-1\n1990-91", "Natsal-2\n1999-2001", "Natsal-3\n2010-12"]})
natsal["source"], natsal["group"], natsal["measure"] = "Natsal (Britain)", "men 16-44", "paid for sex in past 5 years"
out = pd.concat(rows + [natsal.drop(columns="wave")], ignore_index=True)
out.round(2).to_csv(HERE / "paid_sex_series.csv", index=False)

# ---------- chart ----------
pb.apply()
fig = plt.figure(figsize=(11, 6.6))
axA = fig.add_axes([0.06, 0.15, 0.56, 0.6])
axB = fig.add_axes([0.70, 0.15, 0.27, 0.6])

a, y = rows[0], rows[1]
axA.fill_between(a.year, a.lo, a.hi, color=pb.NAVY, alpha=0.12, lw=0)
axA.plot(a.year, a.pct, color=pb.NAVY, lw=2.4, marker="o", ms=4)
axA.plot(y.year, y.pct, color=pb.GRAYS[0], lw=1.8, marker="o", ms=3)
axA.text(a.year.iloc[-1] + 0.6, a.pct.iloc[-1], "All men 18+", va="center", fontsize=10, fontweight=700, color=pb.INK)
axA.text(y.year.iloc[-1] + 0.6, y.pct.iloc[-1] - 1.2, "Men 18–44", va="center", fontsize=10, color=pb.INK2)
for i in [0, len(a) - 1]:
    axA.text(a.year.iloc[i], a.pct.iloc[i] + 1.3, f"{a.pct.iloc[i]:.0f}%", ha="center", fontsize=10.5,
             fontweight=700, color=pb.INK)
axA.set_ylim(0, 25)
axA.set_xlim(1989.5, 2030)
axA.set_xticks([1991, 2000, 2010, 2024])
axA.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
axA.set_title("A  US: ever paid (or was paid) for sex\n     since age 18 (men)", loc="left", fontsize=11.5, fontweight=700, pad=10)

xs = np.arange(3)
axB.bar(xs, natsal.pct, color=pb.NAVY, width=0.6)
for xi, v in zip(xs, natsal.pct):
    axB.text(xi, v + 0.12, f"{v:.1f}%", ha="center", fontsize=10.5, fontweight=700, color=pb.INK)
axB.set_xticks(xs, natsal.wave, fontsize=9)
axB.set_ylim(0, 6)
axB.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
axB.set_title("B  Britain: paid for sex in past 5 years\n     (men 16–44)", loc="left", fontsize=11.5,
              fontweight=700, pad=10)

f, l = a.pct.iloc[:2].mean(), a.pct.iloc[-3:].mean()
fig.text(0.04, 0.93, f"About half as many American men report ever paying for sex as in the early 1990s",
         fontsize=16, fontweight=700, color=pb.INK)
fig.text(0.04, 0.89, f"Share of US men who report ever having paid for sex fell from {f:.0f}% (1991–93) to {l:.0f}% "
         "(2021–24). In Britain, paying in the past five years\ndoubled in the 1990s, then held steady to 2010.",
         fontsize=10.5, color=pb.INK2, va="top", linespacing=1.4)
fig.text(0.04, 0.025,
         "Sources: General Social Survey 1991–2024 (EVPAIDSX; SEXPAID in 2024), men, weighted (WTSSPS), shaded band = 95% CI for 18+; "
         "the question also counts being paid.\nNatsal-1–3 from Mercer et al. 2013, Lancet (Natsal-3 checked against "
         "microdata). No Natsal-4 (2022–24) figure available yet. Panels use different measures: compare direction, not level.",
         fontsize=8, color=pb.MUTED, va="bottom", linespacing=1.5)

uw = NOTES / "Unwatermarked graphs" / f"{STEM}.png"
uw.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(uw, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(uw),
                str(NOTES / f"{STEM}_wm.png")], check=True)
print(out.round(1).to_string())
```
