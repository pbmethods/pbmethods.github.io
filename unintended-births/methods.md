# How many US births are unintended? Two surveys, 2000-2023

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-10.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/unintended-births/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `nsfg_io.py`

```text
Readers for NSFG female pregnancy files (fixed-width .dat + Stata .dct).
```

### `nsfg_series.py`

```text
Share of recent US births that were unintended, NSFG female pregnancy files 2002-2023.

Unit: live births (OUTCOME==1) reported by women 15-44/49, weighted by the cycle's final weight.
Window: births ending in calendar years [interview year - 3, interview year] (~3.5 years), using
calendar year because the 2015+ public files give only the year of DATEND.
Intendedness: WANTRESP recode (1 later/overdue, 2 right time, 3 too soon/mistimed, 4 didn't care,
5 unwanted, 6 don't know). Unintended = mistimed + unwanted, over all births (NCHS convention).
Each pregnancy counts once (twins count once).
95% CIs: Taylor linearization of a weighted ratio with the cycle's strata (SEST/VEST) and PSUs
(SECU/VECL), with-replacement PSU approximation.
Validation: 2002 and 2006-10 match NCHS published births-intendedness (Mosher, Jones & Abma 2012,
NHSR 55: 35% and 37% unintended).
```

### `prams_series.py`

```text
PRAMS all-sites aggregate pregnancy intention among recent live births, 2016-2022.

Source: CDC PRAMS Selected MCH Indicators 2016-2022 workbook (sites aggregated row; not nationally
representative, ~31-43 jurisdictions weighted by births). Phase 8 question: feelings just before pregnancy:
wanted later (mistimed), wanted then/sooner (intended), didn't want then or ever (unwanted), unsure.
Unintended = mistimed + unwanted; 'unsure' is a separate category in the denominator.
```

### `unintended_births_chart.py`

```text
Chart: share of US births that were unintended, 2000-2023, from two independent surveys.

Data
- NSFG (National Survey of Family Growth, NCHS), female pregnancy files 2002, 2006-10, 2011-13,
  2013-15, 2015-17, 2017-19, 2022-23. Live births in the ~3.5 calendar years before interview,
  weighted; built by nsfg_series.py (nsfg_unintended_by_cycle.csv). Each point sits at the weighted
  mean birth year of its window; whiskers are 95% CIs from the survey design (strata/PSU).
- PRAMS (Pregnancy Risk Assessment Monitoring System, CDC), "sites aggregated" estimates from the
  Selected MCH Indicators 2016-2022 workbook; built by prams_series.py (prams_intention_by_year.csv).
  Mothers surveyed 2-6 months after a live birth in 31-43 participating states (not national).

Definition (both surveys): unintended = mistimed ("too soon" / "wanted it later") + unwanted
("didn't want then or ever"). Denominator is all births, so 'didn't care', 'don't know' and PRAMS's
'unsure' (about 15% of births) count as not unintended. The dotted line adds PRAMS 'unsure' to show
the "not clearly planned" upper bound.

Checks: NSFG 2002 (35%) and 2006-10 (37%) reproduce NCHS published figures (Mosher, Jones & Abma
2012, NHSR 55). PRAMS 2019->2022 decline holds in a fixed 17-state panel (22.6% -> 19.7%) and 25 of
29 states with both years fell.
```

## Results

### `nsfg_unintended_by_cycle.csv`

| cycle | n | mid_birth_year | later | right | mistimed | indiff | unwanted | dk | unintended | lo | hi |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 2002 | 2005 | 2000.500 | 9.200 | 54.500 | 20.800 | 0.800 | 14.500 | 0.200 | 35.200 | 32.400 | 38.100 |
| 2006-10 | 3187 | 2006.100 | 9.300 | 52.300 | 24.300 | 0.600 | 13.100 | 0.400 | 37.500 | 34.100 | 40.800 |
| 2011-13 | 1407 | 2010.400 | 8.500 | 57.600 | 20.500 | 1.600 | 11.700 | 0.100 | 32.200 | 28.200 | 36.300 |
| 2013-15 | 1417 | 2012.400 | 11.100 | 54.700 | 17.800 | 0.500 | 15.800 | 0.000 | 33.600 | 30.200 | 37.100 |
| 2015-17 | 1238 | 2014.500 | 8.900 | 57.400 | 21.000 | 0.700 | 12.000 | 0.000 | 33.000 | 28.800 | 37.200 |
| 2017-19 | 1211 | 2016.400 | 10.000 | 57.100 | 18.500 | 1.100 | 13.100 | 0.200 | 31.600 | 27.700 | 35.600 |
| 2022-23 | 1048 | 2020.800 | 9.400 | 64.500 | 13.500 | 0.600 | 11.900 | 0.100 | 25.400 | 21.000 | 29.700 |

### `prams_intention_by_year.csv`

| year | mistimed | mistimed_lo | mistimed_hi | N | unwanted | unwanted_lo | unwanted_hi | unsure | unsure_lo | unsure_hi | intended | intended_lo | intended_hi | unintended | unintended_excl_unsure |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2016 | 19.500 | 18.800 | 20.200 | 35398 | 6.300 | 5.800 | 6.700 | 15.100 | 14.500 | 15.700 | 59.200 | 58.400 | 60.000 | 25.800 | 30.400 |
| 2017 | 19.500 | 18.900 | 20.100 | 37901 | 6.100 | 5.700 | 6.500 | 15.500 | 15.000 | 16.100 | 58.900 | 58.100 | 59.600 | 25.600 | 30.300 |
| 2018 | 19.400 | 18.800 | 20.000 | 43897 | 6.500 | 6.100 | 6.900 | 15.600 | 15.100 | 16.100 | 58.500 | 57.800 | 59.200 | 25.900 | 30.700 |
| 2019 | 19.300 | 18.700 | 19.900 | 44548 | 6.500 | 6.200 | 6.900 | 15.700 | 15.100 | 16.200 | 58.500 | 57.700 | 59.300 | 25.800 | 30.600 |
| 2020 | 17.700 | 17.200 | 18.400 | 40960 | 6.300 | 6.000 | 6.700 | 15.500 | 15.000 | 16.100 | 60.400 | 59.600 | 61.100 | 24.000 | 28.400 |
| 2021 | 16.300 | 15.700 | 16.900 | 35845 | 5.400 | 5.000 | 5.800 | 15.800 | 15.200 | 16.400 | 62.500 | 61.700 | 63.300 | 21.700 | 25.800 |
| 2022 | 15.800 | 15.200 | 16.500 | 30880 | 5.400 | 5.000 | 5.800 | 15.500 | 14.800 | 16.100 | 63.300 | 62.500 | 64.200 | 21.200 | 25.100 |

## Notes and caveats

# Caveats: unintended births, 2000-2023

- **"Unintended" is not "unplanned."** Both surveys ask how the mother felt about the timing just before
  conception. Unintended = too soon (mistimed) + not wanted at all. Births she was 'unsure' about (PRAMS,
  ~15%) or 'didn't care' about (NSFG, ~1%) are not counted. Counting PRAMS 'unsure' too gives ~37% in 2022:
  that is the "not clearly planned" upper bound, not the unintended rate.
- **Retrospective reports.** NSFG asks years later; PRAMS a few months after the birth. Mothers tend to
  re-rate a child as intended once born, so both likely understate intent-at-conception problems.
- **Mostly mistimed, not unwanted.** About half to two-thirds of unintended births were "too soon"
  (often by under two years), not unwanted.
- **PRAMS is not national.** 31-43 participating states each year, and the set changes (2022 lacks several
  high-rate Southern states). The decline also holds in a fixed 17-state panel (22.6% to 19.7%, 2019-2022)
  and in 25 of 29 states with both years.
- **NSFG 2022-23 changed mode** (more self-administered web interviews). PRAMS, which did not change mode,
  shows a similar post-2019 decline, so the drop is unlikely to be only a mode artifact.
- **Why it fell (not tested here):** fewer teen and unmarried births, wider LARC use, and pandemic-era
  drops in conception. Dobbs (2022) would push the other way; its effect is too recent for these data.
- **NSFG windows overlap time** (each point covers ~3.5 birth years) and the 2022-23 point has n=1,048 births
  (95% CI 21-30%).
- Pregnancies count once (twins once). Fathers' reports (NSFG male file) were not used.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `nsfg_io.py`

```python
"""Readers for NSFG female pregnancy files (fixed-width .dat + Stata .dct)."""
import re
import pandas as pd

D = "~/src/revimg/notebooks/us_public_data"

def read_dct(dct, dat, want):
    specs = []
    pat = re.compile(r"_column\((\d+)\)\s+\w+\s+(\w+)\s+%(\d+)")
    for line in open(dct, encoding="latin1"):
        m = pat.search(line)
        if m:
            start, name, w = int(m[1]), m[2].upper(), int(m[3])
            if name in want:
                specs.append((name, start - 1, start - 1 + w))
    names = [s[0] for s in specs]
    df = pd.read_fwf(dat, colspecs=[(a, b) for _, a, b in specs], names=names, header=None)
    return df

CYCLES = {
    "2002": ("nsfg_fempreg/2002FemPreg.dct", "nsfg_fempreg/2002FemPreg.dat", "FINALWGT"),
    "2006-10": ("nsfg_fempreg/2006_2010_FemPregSetup.dct", "nsfg_fempreg/2006_2010_FemPreg.dat", "WGTQ1Q16"),
    "2011-13": ("nsfg_fempreg/2011_2013_FemPregSetup.dct", "nsfg_fempreg/2011_2013_FemPregData.dat", "WGT2011_2013"),
    "2013-15": ("nsfg_fempreg/2013_2015_FemPregSetup.dct", "nsfg_fempreg/2013_2015_FemPregData.dat", "WGT2013_2015"),
    "2015-17": ("nsfg_fempreg/2015_2017_FemPregSetup.dct", "nsfg_fempreg/2015_2017_FemPregData.dat", "WGT2015_2017"),
    "2017-19": ("2017_2019_FemPregSetup.dct", "2017_2019_FemPregData.dat", "WGT2017_2019"),
}
```

### `nsfg_series.py`

```python
"""Share of recent US births that were unintended, NSFG female pregnancy files 2002-2023.

Unit: live births (OUTCOME==1) reported by women 15-44/49, weighted by the cycle's final weight.
Window: births ending in calendar years [interview year - 3, interview year] (~3.5 years), using
calendar year because the 2015+ public files give only the year of DATEND.
Intendedness: WANTRESP recode (1 later/overdue, 2 right time, 3 too soon/mistimed, 4 didn't care,
5 unwanted, 6 don't know). Unintended = mistimed + unwanted, over all births (NCHS convention).
Each pregnancy counts once (twins count once).
95% CIs: Taylor linearization of a weighted ratio with the cycle's strata (SEST/VEST) and PSUs
(SECU/VECL), with-replacement PSU approximation.
Validation: 2002 and 2006-10 match NCHS published births-intendedness (Mosher, Jones & Abma 2012,
NHSR 55: 35% and 37% unintended).
"""
import sys, pandas as pd, numpy as np
sys.path.insert(0, "~/src/revimg/notebooks/unintended_births")
from nsfg_io import read_dct, CYCLES, D

def cm_year(cm): return 1900 + (cm - 1) // 12

def ratio_ci(y, w, st, psu):
    """Weighted mean of y with linearized SE (strata, PSU)."""
    r = np.sum(w * y) / np.sum(w)
    z = w * (y - r) / np.sum(w)
    d = pd.DataFrame({"st": st, "psu": psu, "z": z}).groupby(["st", "psu"]).z.sum().reset_index()
    var = 0
    for _, g in d.groupby("st"):
        n = len(g)
        if n > 1: var += n / (n - 1) * np.sum((g.z - g.z.mean()) ** 2)
    se = np.sqrt(var)
    return 100 * r, 100 * (r - 1.96 * se), 100 * (r + 1.96 * se)

pooled = []
for cyc, (dct, dat, w) in CYCLES.items():
    want = {"CASEID","OUTCOME","DATEND","CMINTVW","WANTRESP",w,"SECU","SECU_P","SEST"}
    df = read_dct(f"{D}/{dct}", f"{D}/{dat}", want).rename(columns={w: "W", "SECU_P": "SECU"})
    df["byear"] = np.where(df.DATEND >= 1950, df.DATEND, cm_year(df.DATEND))  # year in 2015+ files, CM before
    df["iyear"] = cm_year(df.CMINTVW); df["cycle"] = cyc
    pooled.append(df[["cycle","OUTCOME","byear","iyear","WANTRESP","W","SEST","SECU"]])

p = pd.read_sas(f"{D}/nsfg/NSFG-2022-2023-FemPregPUFData.sas7bdat", format="sas7bdat", encoding="latin1")
p = p.rename(columns={"wantresp":"WANTRESP","WGT2022_2023":"W","VEST":"SEST","VECL":"SECU"})
p["byear"] = p.DATEND; p["iyear"] = cm_year(p.CMINTVW); p["cycle"] = "2022-23"
pooled.append(p[["cycle","OUTCOME","byear","iyear","WANTRESP","W","SEST","SECU"]])
allp = pd.concat(pooled)

b = allp[(allp.OUTCOME == 1) & (allp.byear <= allp.iyear) & (allp.byear >= allp.iyear - 3)]
lab = {1:"later",2:"right",3:"mistimed",4:"indiff",5:"unwanted",6:"dk"}
rows = []
for cyc, g in b.groupby("cycle", sort=False):
    r = {"cycle": cyc, "n": len(g), "mid_birth_year": round(np.average(g.byear, weights=g.W), 1)}
    for k, name in lab.items():
        r[name] = round(100 * g.W[g.WANTRESP == k].sum() / g.W.sum(), 1)
    est, lo, hi = ratio_ci(g.WANTRESP.isin([3, 5]).astype(float).values, g.W.values, g.SEST.values, g.SECU.values)
    r.update(unintended=round(est, 1), lo=round(lo, 1), hi=round(hi, 1))
    rows.append(r)
out = pd.DataFrame(rows)
print(out.to_string(index=False))
out.to_csv("~/src/revimg/notebooks/unintended_births/nsfg_unintended_by_cycle.csv", index=False)
```

### `prams_series.py`

```python
"""PRAMS all-sites aggregate pregnancy intention among recent live births, 2016-2022.

Source: CDC PRAMS Selected MCH Indicators 2016-2022 workbook (sites aggregated row; not nationally
representative, ~31-43 jurisdictions weighted by births). Phase 8 question: feelings just before pregnancy:
wanted later (mistimed), wanted then/sooner (intended), didn't want then or ever (unwanted), unsure.
Unintended = mistimed + unwanted; 'unsure' is a separate category in the denominator.
"""
import pandas as pd
F = "~/src/revimg/notebooks/us_public_data/prams/PRAMS-MCH-Indicators-2016-2022-508.xlsx"
x = pd.read_excel(F, sheet_name=None, header=None)
rows = []
for yr in map(str, range(2016, 2023)):
    v = x[yr]
    hi = v.iloc[3].astype(str).str.strip()
    agg = v[v.iloc[:, 0].astype(str).str.startswith("Sites aggregated")].iloc[0]
    r = {"year": int(yr)}
    for key, lab in [("Mistimed","mistimed"),("Unwanted pregnancy","unwanted"),("Unsure whether","unsure"),("Intended pregnancy","intended")]:
        j = [i for i, h in enumerate(hi) if h.startswith(key)][0]
        r[lab] = float(agg.iloc[j+2]); r[lab+"_lo"] = float(agg.iloc[j+3]); r[lab+"_hi"] = float(agg.iloc[j+4])
        r["N"] = int(agg.iloc[j])
    rows.append(r)
out = pd.DataFrame(rows)
out["unintended"] = out.mistimed + out.unwanted
out["unintended_excl_unsure"] = (out.unintended / (100 - out.unsure) * 100).round(1)
out.to_csv("prams_intention_by_year.csv", index=False)
print(out.to_string(index=False))
```

### `unintended_births_chart.py`

```python
"""Chart: share of US births that were unintended, 2000-2023, from two independent surveys.

Data
- NSFG (National Survey of Family Growth, NCHS), female pregnancy files 2002, 2006-10, 2011-13,
  2013-15, 2015-17, 2017-19, 2022-23. Live births in the ~3.5 calendar years before interview,
  weighted; built by nsfg_series.py (nsfg_unintended_by_cycle.csv). Each point sits at the weighted
  mean birth year of its window; whiskers are 95% CIs from the survey design (strata/PSU).
- PRAMS (Pregnancy Risk Assessment Monitoring System, CDC), "sites aggregated" estimates from the
  Selected MCH Indicators 2016-2022 workbook; built by prams_series.py (prams_intention_by_year.csv).
  Mothers surveyed 2-6 months after a live birth in 31-43 participating states (not national).

Definition (both surveys): unintended = mistimed ("too soon" / "wanted it later") + unwanted
("didn't want then or ever"). Denominator is all births, so 'didn't care', 'don't know' and PRAMS's
'unsure' (about 15% of births) count as not unintended. The dotted line adds PRAMS 'unsure' to show
the "not clearly planned" upper bound.

Checks: NSFG 2002 (35%) and 2006-10 (37%) reproduce NCHS published figures (Mosher, Jones & Abma
2012, NHSR 55). PRAMS 2019->2022 decline holds in a fixed 17-state panel (22.6% -> 19.7%) and 25 of
29 states with both years fell.
"""
import sys, subprocess
from pathlib import Path
import pandas as pd
import matplotlib.pyplot as plt
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

HERE = Path(__file__).resolve().parent
OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
RAW = OUT / "Unwatermarked graphs" / "unintended_births.png"
WM = OUT / "unintended_births_wm.png"

pb.apply()
n = pd.read_csv(HERE / "nsfg_unintended_by_cycle.csv")
p = pd.read_csv(HERE / "prams_intention_by_year.csv")

fig, ax = plt.subplots(figsize=(8, 5.6), dpi=200)
fig.subplots_adjust(left=0.09, right=0.80, top=0.80, bottom=0.14)

ax.axhline(100 / 3, color=pb.MUTED, lw=0.9, ls=(0, (4, 3)), zorder=1)
ax.text(2000.0, 100 / 3 + 0.6, "1 in 3", color=pb.INK2, fontsize=9, va="bottom")

# PRAMS unintended + CI band, and the 'counting unsure' upper bound
ax.fill_between(p.year, p.mistimed_lo + p.unwanted_lo, p.mistimed_hi + p.unwanted_hi, color=pb.GRAYS[0], alpha=0.18, lw=0)
ax.plot(p.year, p.unintended, color=pb.GRAYS[1], lw=2, marker="o", ms=3.5, zorder=3)
ax.plot(p.year, p.unintended + p.unsure, color=pb.GRAYS[0], lw=1.3, ls=(0, (1, 2)), zorder=2)

# NSFG points with design-based 95% CIs
for i, r in n.iterrows():
    last = i == len(n) - 1
    c = pb.RED if last else pb.NAVY
    ax.errorbar(r.mid_birth_year, r.unintended, yerr=[[r.unintended - r.lo], [r.hi - r.unintended]],
                fmt="o", color=c, ms=7, capsize=0, elinewidth=1.6, zorder=4)
ax.plot(n.mid_birth_year, n.unintended, color=pb.NAVY, lw=1, alpha=0.5, zorder=3)

# direct labels
lx = 2023.6
ax.text(lx, n.unintended.iloc[-1], f"NSFG\n{n.unintended.iloc[-1]:.0f}%", color=pb.INK, fontsize=10, fontweight=700, va="center")
ax.text(lx, p.unintended.iloc[-1] - 1.2, f"PRAMS\n{p.unintended.iloc[-1]:.0f}%", color=pb.INK2, fontsize=10, fontweight=700, va="center")
ax.text(lx, (p.unintended + p.unsure).iloc[-1], f"PRAMS incl.\n'unsure' {(p.unintended + p.unsure).iloc[-1]:.0f}%", color=pb.INK2, fontsize=9, va="center")
ax.text(n.mid_birth_year.iloc[1], n.hi.iloc[1] + 1.0, "37%", color=pb.INK, fontsize=10, fontweight=700, ha="center")

ax.set_xlim(1999.5, 2023.3); ax.set_ylim(0, 45)
ax.set_yticks(range(0, 46, 10)); ax.set_yticklabels([f"{v}%" for v in range(0, 46, 10)])
ax.set_xticks(range(2000, 2024, 4))
ax.set_xlabel("Year of birth", color=pb.INK2)
ax.grid(axis="y", color=pb.GRID, lw=0.6); ax.grid(axis="x", visible=False)
for s in ax.spines.values(): s.set_visible(False)
ax.tick_params(length=0)

fig.text(0.09, 0.945, "About 1 in 4 US births is now unintended, down from 1 in 3", fontsize=14.5, fontweight=700, color=pb.INK)
fig.text(0.09, 0.895, "Share of births the mother says came too soon or weren't wanted at all, in two\n"
         "independent surveys. 'Unsure' and 'didn't care' births count as not unintended.",
         fontsize=10, color=pb.INK2, va="top")
fig.text(0.09, 0.035, "NSFG: births in the ~3.5 years before each survey wave (2002 to 2022-23), plotted at the window's mean year; bars are\n"
         "95% CIs. PRAMS: mothers 2-6 months postpartum in 31-43 states (not national), 2016-2022. Sources: NCHS NSFG; CDC PRAMS.",
         fontsize=7.5, color=pb.MUTED, va="bottom")

RAW.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(RAW, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(RAW), str(WM)], check=True)
print(WM)
```
