# Colds per year among US parents by number and age of children (NHIS 2005-2018), with household virus detection (Utah BIG-LoVE) and daycare sick days (Finland)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-28.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/kids-colds/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `nhis_to_parquet.py`

```text
National Health Interview Survey (NHIS) 2005-2018, fixed-width public-use files to parquet.

Reads raw/{samadult,personsx,samchild}_YYYY.zip using CDC's own Stata infix layouts (layout/*.do), and links every
sample adult to their own children (biological, step, adopted, foster, as coded by NHIS mother/father pointers in the
person file) under 18 living in the same family.

Writes us_public_data/nhis/adults_2005_2018.parquet (one row per sample adult) and children_2005_2018.parquet.
Source: https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Datasets/NHIS/YYYY/
```

### `kids_illness_analysis.py`

```text
Do parents catch more colds as they have more kids? NHIS 2005-2018, US adults aged 25-49.

DATA. National Health Interview Survey sample adults, 2005-2018 (built by notebooks/nhis_to_parquet.py). Each adult is
linked to their own children (biological, step, adopted, foster) under 18 living in the same family, through the mother and
father pointers in the person file. Parents have at least one; "childless" means no child under 18 of anyone's in the
household. Adults living only with children who are not their own are left out. n = 172,412.

OUTCOMES. "Did you have a head cold or chest cold that started during those TWO WEEKS?" and the same question for "a stomach
or intestinal illness with vomiting or diarrhea". Because the question counts new illnesses in a two-week window and
interviews run all year, the weighted share saying yes x 26 is new colds per person per year (at most one per window).
Bed days: days in the past 12 months that illness or injury kept the person in bed more than half of the day.

ESTIMATES. Weighted by the sample-adult weight; 95% intervals from sampling-unit (PSU) totals. Adjusted rate ratios are
survey-weighted Poisson regressions with PSU-clustered errors, controlling for age, age squared, sex, education, living with
a partner, smoking, year and quarter. Robustness: kids_illness_robustness.py. Independent check in a second survey (NHANES
2011-2018, colds that started in the past 30 days): nhanes_check.py.
```

### `kids_illness_robustness.py`

```text
Robustness checks for kids_illness_analysis.py: does "having a young child matters, the number of kids does not" survive
other age bands, other comparison groups, each sex, each period, and school-term vs summer? Writes nhis_robustness.csv.
```

### `nhanes_check.py`

```text
Independent check in NHANES 2011-2018 (the cycles that count children in the household): head/chest cold, and stomach illness, that started in the past 30 days (HSQ500, HSQ510).
```

### `kids_illness_chart.py`

```text
Chart: more kids means more viruses in the house, but not more colds per parent.

Run after nhis_to_parquet.py and kids_illness_analysis.py:
  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/kids_illness/kids_illness_chart.py

A. Byington et al. 2015 (Utah BIG-LoVE), Figure 1B: share of weeks in a year in which a nasal swab from ANYONE in the
   household was positive for a respiratory virus, by number of children. 26 households, 108 people, weekly swabs.
B. NHIS 2005-2018: new head or chest colds per year for adults 25-49, by number of own children under 18 at home.
C. The same adults, by the age of their youngest child at home.
D. Schuez-Havupalo et al. 2017 (Finland, STEPS birth cohort): children's days per month with respiratory symptoms in the
   month before starting care, two months after starting, and on average over the follow-up in care (9 months). Family
   daycare is a trained carer's home with at most five children. Home care is the average for children looked after by
   parents or relatives, over the whole matching age range.
```

## Results

### `nhis_n_kids_6plus.csv`

| k6 | n | cold_pct | cold_yr | cold_lo | cold_hi | gi_pct | gi_yr | gi_lo | gi_hi | bed | lost |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 80078 | 11.680 | 3.037 | 2.950 | 3.123 | 5.263 | 1.369 | 1.311 | 1.426 | 4.644 | 3.938 |
| 1 | 33137 | 12.065 | 3.137 | 3.017 | 3.257 | 4.439 | 1.154 | 1.077 | 1.231 | 3.696 | 3.779 |
| 2 | 36392 | 12.509 | 3.252 | 3.140 | 3.365 | 4.374 | 1.137 | 1.066 | 1.209 | 2.886 | 3.293 |
| 3 | 15996 | 12.351 | 3.211 | 3.041 | 3.381 | 4.190 | 1.089 | 0.988 | 1.191 | 3.256 | 3.601 |
| 4 | 5001 | 11.505 | 2.991 | 2.686 | 3.297 | 4.825 | 1.254 | 1.066 | 1.443 | 2.695 | 3.059 |
| 5 | 1249 | 13.135 | 3.415 | 2.808 | 4.022 | 4.946 | 1.286 | 0.889 | 1.683 | 3.052 | 4.417 |
| 6 | 559 | 12.658 | 3.291 | 2.470 | 4.112 | 5.470 | 1.422 | 0.792 | 2.053 | 3.002 | 3.092 |

### `nhis_youngest.csv`

| yb | n | cold_pct | cold_yr | cold_lo | cold_hi | gi_pct | gi_yr | gi_lo | gi_hi | bed | lost |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 none | 80078 | 11.680 | 3.037 | 2.950 | 3.123 | 5.263 | 1.369 | 1.311 | 1.426 | 4.644 | 3.938 |
| 1 under 2 | 17037 | 14.271 | 3.710 | 3.538 | 3.883 | 4.297 | 1.117 | 1.017 | 1.217 | 2.188 | 3.022 |
| 2 2-4 | 21222 | 13.703 | 3.563 | 3.401 | 3.725 | 4.520 | 1.175 | 1.078 | 1.272 | 2.377 | 3.176 |
| 3 5-11 | 35506 | 11.363 | 2.954 | 2.844 | 3.064 | 4.281 | 1.113 | 1.043 | 1.183 | 3.591 | 3.559 |
| 4 12-17 | 18569 | 10.510 | 2.733 | 2.587 | 2.878 | 4.592 | 1.194 | 1.099 | 1.289 | 4.523 | 4.273 |

### `nhis_adjusted_rr.csv`

| outcome | model | spec | term | RR | lo | hi |
|---|---|---|---|---|---|---|
| cold | kids | raw | C(kids)[T.1] | 1.030 | 0.990 | 1.080 |
| cold | kids | raw | C(kids)[T.3] | 1.060 | 1.000 | 1.120 |
| cold | kids | raw | C(kids)[T.5] | 1.110 | 0.960 | 1.290 |
| cold | kids | adj | C(kids)[T.2] | 1.090 | 1.040 | 1.140 |
| cold | kids | adj | C(kids)[T.4] | 0.990 | 0.890 | 1.110 |
| cold | youngest | raw | C(yb)[T.1 under 2] | 1.220 | 1.160 | 1.290 |
| cold | youngest | raw | C(yb)[T.3 5-11] | 0.970 | 0.930 | 1.020 |
| cold | youngest | adj | C(yb)[T.1 under 2] | 1.240 | 1.170 | 1.320 |
| cold | youngest | adj | C(yb)[T.3 5-11] | 0.990 | 0.950 | 1.040 |
| cold | both | raw | C(yb)[T.1 under 2] | 1.250 | 1.180 | 1.330 |
| cold | both | raw | C(yb)[T.3 5-11] | 1.000 | 0.950 | 1.050 |
| cold | both | raw | I((kids - 1) * (kids > 0)) | 0.980 | 0.960 | 1.000 |
| cold | both | adj | C(yb)[T.2 2-4] | 1.210 | 1.140 | 1.280 |
| cold | both | adj | C(yb)[T.4 12-17] | 0.930 | 0.880 | 0.990 |
| gi | kids | raw | C(kids)[T.1] | 0.840 | 0.780 | 0.910 |
| gi | kids | raw | C(kids)[T.3] | 0.800 | 0.720 | 0.880 |
| gi | kids | raw | C(kids)[T.5] | 0.970 | 0.750 | 1.250 |
| gi | kids | adj | C(kids)[T.2] | 0.840 | 0.780 | 0.910 |
| gi | kids | adj | C(kids)[T.4] | 0.910 | 0.780 | 1.070 |
| gi | youngest | raw | C(yb)[T.1 under 2] | 0.820 | 0.740 | 0.900 |
| gi | youngest | raw | C(yb)[T.3 5-11] | 0.810 | 0.760 | 0.870 |
| gi | youngest | adj | C(yb)[T.1 under 2] | 0.880 | 0.790 | 0.970 |
| gi | youngest | adj | C(yb)[T.3 5-11] | 0.800 | 0.740 | 0.860 |
| gi | both | raw | C(yb)[T.1 under 2] | 0.800 | 0.720 | 0.890 |
| gi | both | raw | C(yb)[T.3 5-11] | 0.800 | 0.740 | 0.870 |
| gi | both | raw | I((kids - 1) * (kids > 0)) | 1.020 | 0.970 | 1.060 |
| gi | both | adj | C(yb)[T.2 2-4] | 0.870 | 0.790 | 0.970 |
| gi | both | adj | C(yb)[T.4 12-17] | 0.810 | 0.730 | 0.880 |
| bed | kids | raw | C(kids)[T.1] | 0.800 | 0.730 | 0.870 |
| bed | kids | raw | C(kids)[T.3] | 0.700 | 0.620 | 0.800 |
| bed | kids | raw | C(kids)[T.5] | 0.650 | 0.520 | 0.830 |
| bed | kids | adj | C(kids)[T.2] | 0.700 | 0.640 | 0.760 |
| bed | kids | adj | C(kids)[T.4] | 0.610 | 0.510 | 0.720 |
| bed | youngest | raw | C(yb)[T.1 under 2] | 0.470 | 0.430 | 0.520 |
| bed | youngest | raw | C(yb)[T.3 5-11] | 0.770 | 0.710 | 0.840 |
| bed | youngest | adj | C(yb)[T.1 under 2] | 0.670 | 0.600 | 0.750 |
| bed | youngest | adj | C(yb)[T.3 5-11] | 0.770 | 0.700 | 0.840 |
| bed | both | raw | C(yb)[T.1 under 2] | 0.480 | 0.430 | 0.540 |
| bed | both | raw | C(yb)[T.3 5-11] | 0.780 | 0.710 | 0.870 |
| bed | both | raw | I((kids - 1) * (kids > 0)) | 0.990 | 0.940 | 1.040 |
| bed | both | adj | C(yb)[T.2 2-4] | 0.650 | 0.560 | 0.750 |
| bed | both | adj | C(yb)[T.4 12-17] | 0.810 | 0.730 | 0.910 |

_Every 2th row of 84 shown; full file: [nhis_adjusted_rr.csv](nhis_adjusted_rr.csv)._

### `nhis_robustness.csv`

| sample | n | u5 | older | extra |
|---|---|---|---|---|
| main, 25-49 | 172317 | 1.22 (1.16-1.28) | 0.98 (0.94-1.02) | 0.99 (0.97-1.01) |
| ages 20-54 | 233375 | 1.16 (1.11-1.21) | 0.96 (0.92-1.00) | 1.00 (0.98-1.02) |
| ages 25-39 | 104490 | 1.21 (1.15-1.29) | 1.03 (0.97-1.09) | 0.99 (0.96-1.01) |
| ages 40-49 | 67827 | 1.32 (1.19-1.47) | 0.95 (0.89-1.02) | 1.00 (0.96-1.04) |
| partnered only | 99856 | 1.24 (1.16-1.31) | 0.96 (0.91-1.01) | 0.99 (0.96-1.01) |
| BA or more | 58338 | 1.40 (1.29-1.53) | 1.01 (0.93-1.10) | 1.01 (0.97-1.04) |
| fathers vs childless men | 77861 | 1.23 (1.13-1.33) | 0.98 (0.90-1.05) | 0.98 (0.95-1.02) |
| mothers vs childless women | 94456 | 1.19 (1.11-1.27) | 0.97 (0.91-1.02) | 0.99 (0.96-1.02) |
| 2005-2011 | 84020 | 1.21 (1.13-1.30) | 0.94 (0.89-1.00) | 0.99 (0.96-1.02) |
| 2012-2018 | 88297 | 1.23 (1.14-1.32) | 1.02 (0.96-1.09) | 0.99 (0.95-1.02) |
| Oct-Mar | 83950 | 1.18 (1.11-1.26) | 0.97 (0.92-1.02) | 1.00 (0.97-1.02) |
| Jul-Sep | 42742 | 1.44 (1.25-1.65) | 1.05 (0.93-1.19) | 0.97 (0.91-1.03) |

## Notes and caveats

# Caveats

- **What the famous graphic measures.** Panel A is the share of weeks in which *anyone* in the household tested positive, not how often a parent is ill. It rises partly because bigger households have more people to swab. If each of 2 adults were positive in 16% of weeks and each of 6 kids in 25% (the study's own averages), and infections were independent, someone would be positive in 88% of weeks. The same arithmetic overshoots for 1 to 4 kids (48% to 78% expected, 35% to 58% observed), so it is an illustration, not a fitted model.
- **Tiny sample.** The Utah study had 26 households from one university community, spread over seven family sizes. It reports that the number of illness episodes was not associated with household size (P = .6), though having any children was (OR 2.29, 95% CI 1.11-5.87).
- **Self-report.** NHIS colds are recalled over two weeks. Parents of small children might under-notice or over-notice mild colds. Multiplying by 26 assumes at most one new cold per window.
- **Not causal.** Healthier people may be likelier to become parents or to have large families. Adjustment covers age, sex, education, partnership, smoking, year and season only.
- **Second survey.** In NHANES 2011-2018, 21.6% of adults 25-49 living with a child under 6 had a cold that started in the past 30 days, against 14.6% with no children at home and 15.5% with only older children. There too the number of children shows no steady rise. The young-child gap is larger than in NHIS (+48% unadjusted, against +19%).
- **Stomach bugs.** NHIS parents report fewer than childless adults; NHANES shows no clear difference. The surveys do not support a claim either way.
- **Six or more kids.** 559 NHIS parents; interval 2.5 to 4.1 colds a year.
- **Before COVID.** All data predate 2020.
- **Daycare (panel D)** is about children, not parents, and is observational. Neither survey records childcare type, so the effect of daycare on parents' own colds is not measured here. Average sick days did not differ significantly between family daycare and home care. No study found separates nannies from other home care, or compares homeschool, private and public school on infections.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `nhis_to_parquet.py`

```python
"""National Health Interview Survey (NHIS) 2005-2018, fixed-width public-use files to parquet.

Reads raw/{samadult,personsx,samchild}_YYYY.zip using CDC's own Stata infix layouts (layout/*.do), and links every
sample adult to their own children (biological, step, adopted, foster, as coded by NHIS mother/father pointers in the
person file) under 18 living in the same family.

Writes us_public_data/nhis/adults_2005_2018.parquet (one row per sample adult) and children_2005_2018.parquet.
Source: https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Datasets/NHIS/YYYY/
"""
import io, re, zipfile
from concurrent.futures import ProcessPoolExecutor
from pathlib import Path
import pandas as pd

D = Path(__file__).parent / "us_public_data" / "nhis"
YEARS = range(2005, 2019)


def layout(f, y):
    txt = (D / f"layout/{f}_{y}.do").read_text(errors="ignore")
    return {m[0].lower(): (int(m[1]) - 1, int(m[2])) for m in re.findall(r"(\w+)\s+(\d+)\s*-\s*(\d+)", txt)}


def read(f, y, want):
    """want: {output name: [candidate names]}"""
    lay = layout(f, y)
    cols = {o: next((c for c in cs if c in lay), None) for o, cs in want.items()}
    cols = {o: c for o, c in cols.items() if c}
    with zipfile.ZipFile(D / f"raw/{f}_{y}.zip") as z:
        name = next(n for n in z.namelist() if n.lower().endswith(".dat"))
        raw = io.BytesIO(z.read(name))
    names = sorted(cols, key=lambda o: lay[cols[o]])
    df = pd.read_fwf(raw, colspecs=[lay[cols[o]] for o in names], names=names, dtype=str, header=None)
    for c in df.columns:
        if c not in ("hhx", "fmx", "fpx", "mother", "father"):
            df[c] = pd.to_numeric(df[c], errors="coerce")
    df["year"] = y
    return df


KEY = {"hhx": ["hhx"], "fmx": ["fmx"], "fpx": ["fpx"]}
DES = {"strat": ["stratum", "strat_p", "pstrat"], "psu": ["psu", "psu_p", "ppsu"], "qtr": ["intv_qrt"],
       "mon": ["intv_mon"], "week": ["assignwk"]}


def one(y):
    k = ["hhx", "fmx", "fpx"]
    p = read("personsx", y, {**KEY, "age": ["age_p"], "sex": ["sex"], "educ": ["educ1"], "marital": ["r_maritl"],
                             "mother": ["fmother1", "fmother"], "father": ["ffather1", "ffather"]})
    kid = p[p.age < 18]
    long = pd.concat([kid[["hhx", "fmx", "age", w]].rename(columns={w: "fpx"}) for w in ("mother", "father")])
    long["fpx"] = long.fpx.str.zfill(2)
    long = long[~long.fpx.isin(["00", "96", "97", "98", "99"]) & long.fpx.notna()]
    g = long.groupby(k).age.agg(n_own="size", youngest="min", oldest="max", n_u5=lambda s: (s < 5).sum()).reset_index()
    fam = kid.groupby(["hhx", "fmx"]).size().rename("n_fam_kids").reset_index()
    hh = kid.groupby("hhx").size().rename("n_hh_kids").reset_index()
    a = read("samadult", y, {**KEY, **DES, "wt": ["wtfa_sa"], "cold": ["acold2w"], "gi": ["aintil2w"],
                             "bed": ["beddayr"], "lost": ["wkdayr"], "smoke": ["smkstat2"]})
    a["fpx"] = a.fpx.str.zfill(2); p["fpx"] = p.fpx.str.zfill(2)
    n = len(a)
    a = (a.merge(p[k + ["age", "sex", "educ", "marital"]], on=k, how="left", validate="1:1").merge(g, on=k, how="left")
          .merge(fam, on=["hhx", "fmx"], how="left").merge(hh, on="hhx", how="left"))
    assert len(a) == n and a.age.notna().all(), y
    c = read("samchild", y, {**KEY, **DES, "wt": ["wtfa_sc"], "cold": ["ccold2w"], "gi": ["cintil2w"]})
    c["fpx"] = c.fpx.str.zfill(2)
    c = c.merge(p[k + ["age", "sex"]], on=k, how="left", validate="1:1").merge(hh, on="hhx", how="left")
    return a, c


if __name__ == "__main__":
    with ProcessPoolExecutor(5) as ex:
        out = list(ex.map(one, YEARS))
    for i, nm in enumerate(["adults", "children"]):
        d = pd.concat([o[i] for o in out], ignore_index=True)
        for c in ("n_own", "n_u5", "n_fam_kids", "n_hh_kids"):
            if c in d: d[c] = d[c].fillna(0).astype(int)
        d.to_parquet(D / f"{nm}_2005_2018.parquet")
        print(nm, d.shape); print(d.groupby("year").agg(n=("wt", "size"), pop=("wt", "sum"), cold1=("cold", lambda s: (s == 1).mean()),
              gi1=("gi", lambda s: (s == 1).mean()), kids=("n_hh_kids", "mean")).round(3))
        print(d.cold.value_counts(dropna=False).to_dict(), d.gi.value_counts(dropna=False).to_dict())
    a = d if i == 0 else pd.concat([o[0] for o in out]); print(a.n_own.value_counts(dropna=False).sort_index()); print(a.isna().mean().round(3).to_dict())
```

### `kids_illness_analysis.py`

```python
"""Do parents catch more colds as they have more kids? NHIS 2005-2018, US adults aged 25-49.

DATA. National Health Interview Survey sample adults, 2005-2018 (built by notebooks/nhis_to_parquet.py). Each adult is
linked to their own children (biological, step, adopted, foster) under 18 living in the same family, through the mother and
father pointers in the person file. Parents have at least one; "childless" means no child under 18 of anyone's in the
household. Adults living only with children who are not their own are left out. n = 172,412.

OUTCOMES. "Did you have a head cold or chest cold that started during those TWO WEEKS?" and the same question for "a stomach
or intestinal illness with vomiting or diarrhea". Because the question counts new illnesses in a two-week window and
interviews run all year, the weighted share saying yes x 26 is new colds per person per year (at most one per window).
Bed days: days in the past 12 months that illness or injury kept the person in bed more than half of the day.

ESTIMATES. Weighted by the sample-adult weight; 95% intervals from sampling-unit (PSU) totals. Adjusted rate ratios are
survey-weighted Poisson regressions with PSU-clustered errors, controlling for age, age squared, sex, education, living with
a partner, smoking, year and quarter. Robustness: kids_illness_robustness.py. Independent check in a second survey (NHANES
2011-2018, colds that started in the past 30 days): nhanes_check.py.
"""
import warnings; warnings.filterwarnings("ignore")
from pathlib import Path
import numpy as np, pandas as pd, patsy
H = Path(__file__).parent
a = pd.read_parquet(H.parent / "us_public_data/nhis/adults_2005_2018.parquet")
for v in ("cold", "gi"): a[v] = a[v].map({1: 1.0, 2: 0.0})
for v in ("bed", "lost"): a[v] = a[v].where(a[v] <= 366)
a["fall_winter"] = a.qtr.isin([1, 4]).astype(int)
a["era"] = np.select([a.year < 2006, a.year < 2016], [0, 1], 2)            # sample redesigns
a["cl"] = a.era * 10**6 + a.strat * 1000 + a.psu
a["ed"] = pd.cut(a.educ.where(a.educ <= 21), [-1, 12, 14, 17, 18, 21], labels=["lths", "hs", "some", "ba", "grad"]).astype(object).fillna("missing")
a["partnered"] = a.marital.isin([1, 2, 3, 8]).astype(int)
a["smk"] = a.smoke.astype(int).astype(str)
s = a[a.age.between(25, 49) & ((a.n_own > 0) | (a.n_hh_kids == 0))].copy()
s["kids"] = s.n_own.clip(upper=5)
s["k6"] = s.n_own.clip(upper=6)
s["yb"] = np.select([s.n_own == 0, s.youngest < 2, s.youngest < 5, s.youngest < 12], ["0 none", "1 under 2", "2 2-4", "3 5-11"], "4 12-17")


def wm(g, v):
    """weighted mean with linearized cluster SE (PSU totals within stratum-less approximation)"""
    g = g[g[v].notna()]; m = np.average(g[v], weights=g.wt)
    u = (g.wt * (g[v] - m)).groupby(g.cl).sum() / g.wt.sum(); k = len(u)
    return m, np.sqrt(k / (k - 1) * (u**2).sum()), len(g)


def table(by, d=s):
    rows = []
    for k, g in d.groupby(by):
        r = dict(zip([by] if isinstance(by, str) else by, [k] if isinstance(by, str) or not isinstance(k, tuple) else k)); r["n"] = len(g)
        for v in ("cold", "gi"):
            m, se, _ = wm(g, v); r |= {v + "_pct": 100 * m, v + "_yr": 26 * m, v + "_lo": 26 * (m - 1.96 * se), v + "_hi": 26 * (m + 1.96 * se)}
        r["bed"] = wm(g, "bed")[0]; r["lost"] = wm(g, "lost")[0]; rows.append(r)
    return pd.DataFrame(rows).round(4)


def poisson(rhs, d, v):
    """survey-weighted Poisson by Newton steps, with PSU-clustered sandwich errors: yields (term, coef, se)"""
    X = patsy.dmatrix(rhs, d, return_type="dataframe"); assert len(X) == len(d)
    nm = list(X.columns); X = X.values; sd = np.abs(X).max(0); X = X / sd; y = d[v].values; w = (d.wt / d.wt.mean()).values
    b = np.zeros(X.shape[1]); b[0] = np.log(np.average(y, weights=w))
    for _ in range(50):
        mu = np.exp(X @ b); A = X.T @ (X * (w * mu)[:, None]); st = np.linalg.solve(A, X.T @ (w * (y - mu))); b += st
        if np.abs(st).max() < 1e-9: break
    u = pd.DataFrame(X * (w * (y - np.exp(X @ b)))[:, None]).groupby(d.cl.values).sum().values
    V = np.linalg.inv(A) @ (u.T @ u) @ np.linalg.inv(A)
    return list(zip(nm, b / sd, np.sqrt(np.diag(V)) / sd))


if __name__ == "__main__":
    pd.set_option("display.width", 220); pd.set_option("display.max_columns", 30)
    out = {}
    for nm, by, d in [("n_kids", "kids", s), ("n_kids_6plus", "k6", s), ("youngest", "yb", s), ("sex_kids", ["sex", "kids"], s),
                      ("sex_youngest", ["sex", "yb"], s), ("n_kids_under5", ["kids"], s[(s.n_own == 0) | (s.youngest < 5)]),
                      ("n_kids_no_under5", ["kids"], s[(s.n_own == 0) | (s.youngest >= 5)]), ("quarter", ["yb", "qtr"], s)]:
        t = table(by, d); out[nm] = t; print("\n##", nm); print(t.to_string(index=False)); t.to_csv(H / f"nhis_{nm}.csv", index=False)
    print("\n## adjusted rate ratios (weighted Poisson, PSU-clustered sandwich)"); rows = []
    ctl = " + age + I(age**2) + C(sex) + C(ed) + partnered + C(smk) + C(year) + C(qtr)"
    for v in ("cold", "gi", "bed"):
        d = s[s[v].notna()].reset_index(drop=True)
        for nm, f in [("kids", "C(kids)"), ("youngest", "C(yb)"), ("both", "C(yb) + I((kids-1)*(kids>0))")]:
            for lab, c in [("raw", ""), ("adj", ctl)]:
                for t, b, se in poisson(f"{f}{c}", d, v):
                    if "kids" in t or "yb" in t: rows.append((v, nm, lab, t, *np.exp([b, b - 1.96 * se, b + 1.96 * se])))
    r = pd.DataFrame(rows, columns=["outcome", "model", "spec", "term", "RR", "lo", "hi"]).round(2)
    print(r.to_string(index=False)); r.to_csv(H / "nhis_adjusted_rr.csv", index=False)
    c = pd.read_parquet(H.parent / "us_public_data/nhis/children_2005_2018.parquet"); c["cl"] = 0
    for v in ("cold", "gi"): c[v] = c[v].map({1: 1.0, 2: 0.0})
    c["ab"] = pd.cut(c.age, [-1, 1, 4, 11, 17]).astype(str)
    print("\n## children"); print(c.groupby("ab").apply(lambda g: pd.Series({v: 26 * np.average(g[v][g[v].notna()], weights=g.wt[g[v].notna()]) for v in ("cold", "gi")})).round(2))
```

### `kids_illness_robustness.py`

```python
"""Robustness checks for kids_illness_analysis.py: does "having a young child matters, the number of kids does not" survive
other age bands, other comparison groups, each sex, each period, and school-term vs summer? Writes nhis_robustness.csv."""
import numpy as np, pandas as pd
from kids_illness_analysis import a, s, wm, poisson, H
ctl = " + age + I(age**2) + C(sex) + C(ed) + partnered + C(smk) + C(year) + C(qtr)"
s["u5"] = ((s.n_own > 0) & (s.youngest < 5)).astype(int); s["older"] = ((s.n_own > 0) & (s.youngest >= 5)).astype(int)
s["extra"] = (s.n_own - 1).clip(lower=0)
wide = a[a.age.between(20, 54) & ((a.n_own > 0) | (a.n_hh_kids == 0))].copy()
wide["u5"] = ((wide.n_own > 0) & (wide.youngest < 5)).astype(int); wide["older"] = ((wide.n_own > 0) & (wide.youngest >= 5)).astype(int); wide["extra"] = (wide.n_own - 1).clip(lower=0)
rows = []
for nm, d in [("main, 25-49", s), ("ages 20-54", wide), ("ages 25-39", s[s.age < 40]), ("ages 40-49", s[s.age >= 40]), ("partnered only", s[s.partnered == 1]),
              ("BA or more", s[s.ed.isin(["ba", "grad"])]), ("fathers vs childless men", s[s.sex == 1]), ("mothers vs childless women", s[s.sex == 2]),
              ("2005-2011", s[s.year < 2012]), ("2012-2018", s[s.year >= 2012]), ("Oct-Mar", s[s.fall_winter == 1]), ("Jul-Sep", s[s.qtr == 3])]:
    d = d[d.cold.notna()].reset_index(drop=True); c = ctl
    if d.sex.nunique() == 1: c = c.replace(" + C(sex)", "")
    if d.partnered.nunique() == 1: c = c.replace(" + partnered", "")
    if d.qtr.nunique() == 1: c = c.replace(" + C(qtr)", "")
    r = {"sample": nm, "n": len(d)}
    for t, b, se in poisson("u5 + older + extra" + c, d, "cold"):
        if t in ("u5", "older", "extra"): r[t] = "%.2f (%.2f-%.2f)" % tuple(np.exp([b, b - 1.96 * se, b + 1.96 * se]))
    rows.append(r)
r = pd.DataFrame(rows); print(r.to_string(index=False)); r.to_csv(H / "nhis_robustness.csv", index=False)
for nm, g in [("childless", s[s.n_own == 0]), ("any under 5", s[s.u5 == 1]), ("only older", s[s.older == 1])]:
    m, se, n = wm(g, "cold"); print(nm, n, "colds/yr %.2f (%.2f-%.2f)" % (26 * m, 26 * (m - 1.96 * se), 26 * (m + 1.96 * se)))
```

### `nhanes_check.py`

```python
"""Independent check in NHANES 2011-2018 (the cycles that count children in the household): head/chest cold, and stomach illness, that started in the past 30 days (HSQ500, HSQ510)."""
import warnings; warnings.filterwarnings("ignore")
from pathlib import Path
import numpy as np, pandas as pd
D = Path(__file__).parent.parent / "us_public_data/nhanes/hsq"; fr = []
for y in range(1999, 2018, 2):
    d = pd.read_sas(D / f"DEMO_{y}.xpt").merge(pd.read_sas(D / f"HSQ_{y}.xpt"), on="SEQN"); d["y"] = y
    print(y, len(d), [c for c in ("HSQ500", "HSQ510", "DMDHHSZA", "DMDHHSZB", "DMDHHSIZ", "DMDFMSIZ") if c in d])
    fr.append(d[[c for c in ("y", "RIDAGEYR", "RIAGENDR", "HSQ500", "HSQ510", "DMDHHSZA", "DMDHHSZB", "DMDHHSIZ", "WTINT2YR", "SDMVSTRA", "SDMVPSU") if c in d]])
a = pd.concat(fr); a = a[a.RIDAGEYR.between(25, 49) & a.DMDHHSZA.notna()]
a["kids"] = (a.DMDHHSZA + a.DMDHHSZB).round(); a["cl"] = a.SDMVSTRA * 10 + a.SDMVPSU
a["grp"] = np.select([a.kids == 0, a.DMDHHSZA.round() > 0], ["0 none", "1 any under 6"], "2 only 6-17")
for by in ("kids", "grp"):
    for k, g in a.groupby(by):
        r = []
        for v in ("HSQ500", "HSQ510"):
            h = g[g[v].isin([1, 2])]; x = (h[v] == 1).astype(float); m = np.average(x, weights=h.WTINT2YR)
            u = (h.WTINT2YR * (x - m)).groupby(h.cl).sum() / h.WTINT2YR.sum(); r += [f"{v} {100*m:.1f}% +-{196*np.sqrt((u**2).sum()):.1f}"]
        print(by, k, len(g), r)
```

### `kids_illness_chart.py`

```python
"""Chart: more kids means more viruses in the house, but not more colds per parent.

Run after nhis_to_parquet.py and kids_illness_analysis.py:
  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/kids_illness/kids_illness_chart.py

A. Byington et al. 2015 (Utah BIG-LoVE), Figure 1B: share of weeks in a year in which a nasal swab from ANYONE in the
   household was positive for a respiratory virus, by number of children. 26 households, 108 people, weekly swabs.
B. NHIS 2005-2018: new head or chest colds per year for adults 25-49, by number of own children under 18 at home.
C. The same adults, by the age of their youngest child at home.
D. Schuez-Havupalo et al. 2017 (Finland, STEPS birth cohort): children's days per month with respiratory symptoms in the
   month before starting care, two months after starting, and on average over the follow-up in care (9 months). Family
   daycare is a trained carer's home with at most five children. Home care is the average for children looked after by
   parents or relatives, over the whole matching age range.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

H = Path(__file__).resolve().parent
OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
pb.apply()
k = pd.read_csv(H / "nhis_n_kids_6plus.csv")
y = pd.read_csv(H / "nhis_youngest.csv")
utah = [7, 35, 56, 55, 58, 65, 87]

fig = plt.figure(figsize=(13, 12), dpi=180)
fig.text(.04, .963, "More kids means more germs in the house, but not more colds for you", fontsize=22, fontweight=700, va="center")
fig.text(.04, .929, "Parents with a child under 5 catch about 0.6 more colds a year than childless adults. Having more kids doesn’t add to that.",
         fontsize=14, color=pb.INK2, va="center")


def head(x, yy, t, sub):
    fig.text(x, yy, t, fontsize=14, fontweight=700)
    fig.text(x, yy - .021, sub, fontsize=11.5, color=pb.INK2)


def clean(ax, top, labs):
    ax.set(ylim=(0, top), yticks=[], xticks=range(len(labs)), xlim=(-.55, len(labs) - .45))
    ax.set_xticklabels(labs, fontsize=12.5)
    ax.grid(False)


def colds(ax, d, labs, cols):
    ax.bar(range(len(d)), d.cold_yr, .68, color=cols)
    ax.vlines(range(len(d)), d.cold_lo, d.cold_hi, color=pb.INK, lw=1.3)
    for i, r in enumerate(d.itertuples()):
        ax.text(i, r.cold_hi + .1, f"{r.cold_yr:.1f}", ha="center", fontsize=13, fontweight=700)
    clean(ax, 4.8, labs)


n = ["None", "1", "2", "3", "4", "5"]
head(.04, .878, "A  A virus somewhere in the house", "share of weeks when anyone at home tested positive, by number of kids")
ax = fig.add_axes([.04, .55, .43, .285])
ax.bar(range(7), utah, .68, color=[pb.NAVY] + [pb.GRAYS[0]] * 6)
for i, v in enumerate(utah):
    ax.text(i, v + 1.5, f"{v}%", ha="center", fontsize=13, fontweight=700)
clean(ax, 98, n + ["6"])
ax.set_xlabel("Children at home", fontsize=11.5)

head(.53, .878, "B  A parent’s own colds", "new colds per adult per year, by number of kids")
ax = fig.add_axes([.53, .55, .43, .285])
colds(ax, k, n + ["6+"], [pb.NAVY] + [pb.GRAYS[0]] * 6)
ax.set_xlabel("Children at home", fontsize=11.5)

head(.04, .462, "C  It’s the age of the youngest that counts", "new colds per adult per year, by age of youngest child")
ax = fig.add_axes([.04, .125, .43, .285])
colds(ax, y, ["No kids", "Under 2", "2–4", "5–11", "12–17"], [pb.NAVY, pb.RED, pb.RED, pb.MUTE, pb.MUTE])

head(.53, .462, "D  For the kids, daycare is a spike, not a plateau", "days a month a toddler has cold symptoms, by type of care")
ax = fig.add_axes([.53, .125, .43, .285])
series = [("At home with family", pb.NAVY, [(1.73, 4.80)]),
          ("Carer’s home, up to 5 kids", pb.GRAYS[0], [(-.135, 3.53), (.865, 8.34), (2, 4.85)]),
          ("Daycare center", pb.GRAYS[2], [(.135, 3.79), (1.135, 10.57), (2.27, 5.54)])]
for lab, col, pts in series:
    ax.bar([p[0] for p in pts], [p[1] for p in pts], .25, color=col, label=lab)
    for x, v in pts:
        ax.text(x, v + .2, f"{v + 1e-9:.1f}", ha="center", fontsize=13, fontweight=700)
clean(ax, 14.2, ["Month before\nstarting", "Two months in", "Average, first\n9 months"])
ax.legend(frameon=False, fontsize=11.5, loc="upper left", handlelength=1, handleheight=1, borderaxespad=0)

fig.text(.04, .022,
         "A: Byington et al. 2015, Utah, weekly swabs for a year. Only 26 households in all, so each bar rests on a handful of families. More than half of positive person-weeks had no symptoms.\n"
         f"B, C: National Health Interview Survey 2005–2018, adults 25–49 (n = {k.n.sum():,}, of whom {k.n.iloc[-1]:,} have 6+ kids); own children under 18 at home. Share with a cold that started in the\n"
         "past two weeks, × 26. Lines are 95% intervals. The pattern holds after adjusting for age, sex, education, smoking and season. D: Schuez-Havupalo et al. 2017, Finland, 894 children.",
         fontsize=9.1, color=pb.MUTED, linespacing=1.5)

raw, wm = OUT / "Unwatermarked graphs/kids_parent_colds.png", OUT / "kids_parent_colds_wm.png"
fig.savefig(raw)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(wm)], check=True)
```
