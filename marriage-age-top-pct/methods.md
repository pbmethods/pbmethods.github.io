# Age at first marriage across the income and wealth distribution (ACS 2012-2024, SIPP 2018-2025)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-06.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/marriage-age-top-pct/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `sipp_marriage_wealth_extract.py`

```text
Extract a slim person-year SIPP file for age-at-first-marriage vs income/wealth.

Reads every SIPP public-use file (pu2018..pu2025, reference years 2017..2024) and keeps one row per
person per file: December (MONTHCODE 12) values of demographics, marital history (EXMAR, TMAR1_YR; called TYRFIRSTMARR in the 2018-2020 files),
person and household net worth, plus annual earnings and total personal income (sum of the 12
monthly values). Output: us_public_data/sipp/sipp_marr_wealth.parquet
```

### `marriage_age_by_pct_chart.py`

```text
Age at first marriage and never-married share across the full income and wealth distribution.

Method
------
Income panels (A, C): ACS 1-year PUMS 2012-2024 (no 2020 1-year file), people aged 40-54 at the
survey. Each person is ranked by personal income (PINCP) as a weighted percentile (PWGTP) within
survey year x sex x single year of age, so cohort trends in marriage timing and life-cycle income
growth don't enter the comparison. Ties (mostly zero income) are broken at random, so the lowest
bins mix people with no income. Age at first marriage = year of most recent marriage (MARHYP) minus
birth year (survey year - AGEP), for people married exactly once (MARHT = 1): the ACS records no
first-marriage year for people married 2+ times. Never married = MAR 5.

Wealth panels (B, D): SIPP public-use files 2018-2025 (reference years 2017-2024), people aged 40-59
in December, one observation per person (latest file). Ranked by household net worth (THNETWORTH)
as a weighted percentile (WPFINWGT) within reference year x sex x 5-year age band. Age at first
marriage = year of first marriage (TMAR1_YR; TYRFIRSTMARR in the 2018-2020 files) minus birth year,
for everyone ever married, including the remarried. Never married = EMS 6. The slim SIPP file comes
from sipp_marriage_wealth_extract.py.

Bins: 5-point percentile bins up to P90, then P90-95, P95-97, P97-99 and the top 1%, plotted at
equal spacing. Points are weighted means; bands are +/- 1.96 x weighted standard error (effective-n
approximation). Men and women are ranked and shown separately.

Assumptions and limits: income and wealth are measured in midlife, after marriage, so marriage can
move people across percentiles (children lowering women's earnings, the male marriage premium,
pooled household wealth). SIPP under-covers the very wealthy (its top-1% household floor is ~$4M).
Age at first marriage is recorded in whole years.
```

## Results

### `marriage_age_by_pct_bins.csv`

| source | sex | bin | label | n | n_afm | afm | afm_ci | never | never_ci |
|---|---|---|---|---|---|---|---|---|---|
| income_acs | Men | 0 | 0 | 205974 | 90780 | 29.052 | 0.065 | 40.031 | 0.287 |
| income_acs | Men | 2 | 10 | 177691 | 78774 | 28.823 | 0.068 | 40.118 | 0.307 |
| income_acs | Men | 4 | 20 | 165267 | 92017 | 28.765 | 0.062 | 27.148 | 0.282 |
| income_acs | Men | 6 | 30 | 166639 | 99498 | 28.726 | 0.058 | 22.049 | 0.261 |
| income_acs | Men | 8 | 40 | 173236 | 108349 | 28.470 | 0.055 | 18.034 | 0.238 |
| income_acs | Men | 10 | 50 | 178528 | 115622 | 28.208 | 0.051 | 15.241 | 0.218 |
| income_acs | Men | 12 | 60 | 180882 | 121783 | 28.121 | 0.047 | 12.699 | 0.199 |
| income_acs | Men | 14 | 70 | 181646 | 126511 | 28.085 | 0.044 | 10.950 | 0.185 |
| income_acs | Men | 16 | 80 | 183149 | 133798 | 28.158 | 0.040 | 9.343 | 0.168 |
| income_acs | Men | 18 | 90–95 | 188057 | 146213 | 28.330 | 0.036 | 7.604 | 0.149 |
| income_acs | Men | 20 | 97–99 | 76870 | 61664 | 28.027 | 0.053 | 5.975 | 0.210 |
| income_acs | Women | 0 | 0 | 183885 | 130210 | 26.133 | 0.048 | 10.697 | 0.182 |
| income_acs | Women | 2 | 10 | 186902 | 129845 | 26.276 | 0.047 | 11.761 | 0.189 |
| income_acs | Women | 4 | 20 | 184061 | 107475 | 26.125 | 0.054 | 21.166 | 0.245 |
| income_acs | Women | 6 | 30 | 181387 | 109520 | 26.165 | 0.054 | 19.177 | 0.237 |
| income_acs | Women | 8 | 40 | 179657 | 112360 | 26.133 | 0.053 | 17.077 | 0.227 |
| income_acs | Women | 10 | 50 | 181903 | 113418 | 26.139 | 0.052 | 16.007 | 0.220 |
| income_acs | Women | 12 | 60 | 184299 | 116818 | 26.251 | 0.050 | 14.977 | 0.212 |
| income_acs | Women | 14 | 70 | 188030 | 122074 | 26.482 | 0.046 | 14.346 | 0.204 |
| income_acs | Women | 16 | 80 | 189112 | 125560 | 26.917 | 0.044 | 13.765 | 0.198 |
| income_acs | Women | 18 | 90–95 | 191459 | 130863 | 27.531 | 0.042 | 13.361 | 0.191 |
| income_acs | Women | 20 | 97–99 | 79662 | 57081 | 28.206 | 0.061 | 12.492 | 0.284 |
| wealth_sipp | Men | 0 | 0 | 1085 | 889 | 28.224 | 0.661 | 20.130 | 2.935 |
| wealth_sipp | Men | 2 | 10 | 1056 | 688 | 27.522 | 0.704 | 37.205 | 3.657 |
| wealth_sipp | Men | 4 | 20 | 1101 | 845 | 28.311 | 0.656 | 24.379 | 3.127 |
| wealth_sipp | Men | 6 | 30 | 1135 | 906 | 27.709 | 0.578 | 21.010 | 2.900 |
| wealth_sipp | Men | 8 | 40 | 1134 | 933 | 28.133 | 0.563 | 17.815 | 2.687 |
| wealth_sipp | Men | 10 | 50 | 1133 | 950 | 27.758 | 0.519 | 17.596 | 2.636 |
| wealth_sipp | Men | 12 | 60 | 1099 | 935 | 28.086 | 0.527 | 15.045 | 2.528 |
| wealth_sipp | Men | 14 | 70 | 1084 | 945 | 28.421 | 0.505 | 14.426 | 2.469 |
| wealth_sipp | Men | 16 | 80 | 1094 | 961 | 28.450 | 0.461 | 13.371 | 2.326 |
| wealth_sipp | Men | 18 | 90–95 | 1106 | 991 | 28.936 | 0.447 | 11.175 | 2.123 |
| wealth_sipp | Men | 20 | 97–99 | 449 | 395 | 28.799 | 0.739 | 12.080 | 3.446 |
| wealth_sipp | Women | 0 | 0 | 1161 | 954 | 25.361 | 0.596 | 20.066 | 2.921 |
| wealth_sipp | Women | 2 | 10 | 1164 | 771 | 26.420 | 0.696 | 34.062 | 3.300 |
| wealth_sipp | Women | 4 | 20 | 1177 | 911 | 26.289 | 0.621 | 23.468 | 2.948 |
| wealth_sipp | Women | 6 | 30 | 1272 | 1051 | 25.368 | 0.570 | 20.124 | 2.701 |
| wealth_sipp | Women | 8 | 40 | 1236 | 1044 | 26.047 | 0.552 | 16.871 | 2.528 |
| wealth_sipp | Women | 10 | 50 | 1233 | 1078 | 26.146 | 0.501 | 12.611 | 2.196 |
| wealth_sipp | Women | 12 | 60 | 1214 | 1067 | 26.295 | 0.505 | 12.755 | 2.240 |
| wealth_sipp | Women | 14 | 70 | 1211 | 1062 | 26.472 | 0.480 | 12.340 | 2.156 |
| wealth_sipp | Women | 16 | 80 | 1184 | 1089 | 26.854 | 0.463 | 6.990 | 1.660 |
| wealth_sipp | Women | 18 | 90–95 | 1167 | 1092 | 27.159 | 0.449 | 5.993 | 1.556 |
| wealth_sipp | Women | 20 | 97–99 | 484 | 453 | 27.402 | 0.680 | 5.925 | 2.400 |

_Every 2th row of 88 shown; full file: [marriage_age_by_pct_bins.csv](marriage_age_by_pct_bins.csv)._

## Notes and caveats

# Caveats: age at first marriage by income and wealth percentile

- **Timing of measurement.** Income and wealth are measured at ages 40–59, years after most first marriages. Marriage moves people between percentiles: early marriage and children lower many women's earnings, married men earn more than unmarried men, and couples pool household wealth. The chart describes who ends up at each percentile; it doesn't show that income or wealth causes later marriage.
- **ACS covers only the married-once.** The ACS records the year of the most recent marriage, so the first-marriage year is known only for people married exactly once. The SIPP panels include everyone ever married and show the same pattern.
- **Top wealth.** SIPP under-covers the very wealthy and top-codes asset values. Its top 1% by household net worth starts at about $4M, well below the Survey of Consumer Finances' top 1%.
- **Bottom income bins.** Many people have zero personal income. Ties are broken at random, so the lowest income bins mix people with no income.
- **Whole years.** Ages at marriage are recorded in whole years, and years are self-reported recall.
- **Sample size.** In SIPP each top-percentile bin holds about 220–250 people per sex. The ACS top-1% bins hold about 40,000 per sex.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `sipp_marriage_wealth_extract.py`

```python
"""Extract a slim person-year SIPP file for age-at-first-marriage vs income/wealth.

Reads every SIPP public-use file (pu2018..pu2025, reference years 2017..2024) and keeps one row per
person per file: December (MONTHCODE 12) values of demographics, marital history (EXMAR, TMAR1_YR; called TYRFIRSTMARR in the 2018-2020 files),
person and household net worth, plus annual earnings and total personal income (sum of the 12
monthly values). Output: us_public_data/sipp/sipp_marr_wealth.parquet
"""
import subprocess, io, sys
from pathlib import Path
import pyarrow as pa, pyarrow.csv as pc, pyarrow.compute as pcc
import pandas as pd

D = Path(__file__).parent / "us_public_data" / "sipp"
COLS = ["SSUID", "PNUM", "SPANEL", "SWAVE", "MONTHCODE", "TAGE", "TDOB_BYEAR", "ESEX", "WPFINWGT",
        "EMS", "EXMAR", "TMAR1_YR", "EEDUC", "TPEARN", "TPTOTINC", "TNETWORTH", "THNETWORTH"]
out = []
for y in range(2018, 2026):
    z = D / f"pu{y}_csv.zip"
    if z.exists():
        src = subprocess.Popen(["unzip", "-p", str(z)], stdout=subprocess.PIPE).stdout
    else:
        src = open(D / "raw" / f"pu{y}.csv", "rb")
    cols = COLS if y >= 2021 else [c if c != "TMAR1_YR" else "TYRFIRSTMARR" for c in COLS]
    reader = pc.open_csv(src, parse_options=pc.ParseOptions(delimiter="|"),
                         read_options=pc.ReadOptions(block_size=64 << 20),
                         convert_options=pc.ConvertOptions(include_columns=cols,
                             column_types={"SSUID": pa.string()}))
    parts = []
    for b in reader:
        parts.append(pa.Table.from_batches([b]).to_pandas())
    df = pd.concat(parts, ignore_index=True)
    df = df.rename(columns={"TYRFIRSTMARR": "TMAR1_YR"})
    df["TPEARN"] = df["TPEARN"].fillna(0); df["TPTOTINC"] = df["TPTOTINC"].fillna(0)
    ann = df.groupby(["SSUID", "PNUM"])[["TPEARN", "TPTOTINC"]].sum().rename(
        columns={"TPEARN": "earn_ann", "TPTOTINC": "inc_ann"})
    nmonths = df.groupby(["SSUID", "PNUM"]).size().rename("nmonths")
    dec = df[df.MONTHCODE == 12].set_index(["SSUID", "PNUM"])
    dec = dec.join(ann).join(nmonths).reset_index()
    dec["file_year"] = y
    dec["ref_year"] = y - 1
    print(y, len(df), len(dec), flush=True)
    out.append(dec.drop(columns=["TPEARN", "TPTOTINC", "MONTHCODE"]))
res = pd.concat(out, ignore_index=True)
res.to_parquet(D / "sipp_marr_wealth.parquet", index=False)
print(res.shape)
```

### `marriage_age_by_pct_chart.py`

```python
"""Age at first marriage and never-married share across the full income and wealth distribution.

Method
------
Income panels (A, C): ACS 1-year PUMS 2012-2024 (no 2020 1-year file), people aged 40-54 at the
survey. Each person is ranked by personal income (PINCP) as a weighted percentile (PWGTP) within
survey year x sex x single year of age, so cohort trends in marriage timing and life-cycle income
growth don't enter the comparison. Ties (mostly zero income) are broken at random, so the lowest
bins mix people with no income. Age at first marriage = year of most recent marriage (MARHYP) minus
birth year (survey year - AGEP), for people married exactly once (MARHT = 1): the ACS records no
first-marriage year for people married 2+ times. Never married = MAR 5.

Wealth panels (B, D): SIPP public-use files 2018-2025 (reference years 2017-2024), people aged 40-59
in December, one observation per person (latest file). Ranked by household net worth (THNETWORTH)
as a weighted percentile (WPFINWGT) within reference year x sex x 5-year age band. Age at first
marriage = year of first marriage (TMAR1_YR; TYRFIRSTMARR in the 2018-2020 files) minus birth year,
for everyone ever married, including the remarried. Never married = EMS 6. The slim SIPP file comes
from sipp_marriage_wealth_extract.py.

Bins: 5-point percentile bins up to P90, then P90-95, P95-97, P97-99 and the top 1%, plotted at
equal spacing. Points are weighted means; bands are +/- 1.96 x weighted standard error (effective-n
approximation). Men and women are ranked and shown separately.

Assumptions and limits: income and wealth are measured in midlife, after marriage, so marriage can
move people across percentiles (children lowering women's earnings, the male marriage premium,
pooled household wealth). SIPP under-covers the very wealthy (its top-1% household floor is ~$4M).
Age at first marriage is recorded in whole years.
"""
import subprocess, sys
from pathlib import Path
import numpy as np, pandas as pd
import matplotlib.pyplot as plt

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

HERE = Path(__file__).parent
DATA = HERE / "us_public_data"
CACHE = HERE / "marriage_age_by_pct_bins.csv"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
SUBDIR = "Marriage"
EDGES = [*range(0, 95, 5), 95, 97, 99, 100.0001]
LABELS = [f"{a}" for a in range(0, 90, 5)] + ["90–95", "95–97", "97–99", "Top 1%"]
rng = np.random.default_rng(0)


def wpct(x, w):
    x = x + rng.uniform(0, 1, len(x))
    o = np.argsort(x); c = np.cumsum(w[o]); r = np.empty(len(x))
    r[o] = 100 * (c - w[o] / 2) / c[-1]
    return r


def rank(df, val, wt, keys):
    out = pd.Series(np.nan, index=df.index)
    for _, g in df.groupby(keys):
        out[g.index] = wpct(g[val].values.astype(float), g[wt].values.astype(float))
    return out


def wstats(v, w):
    m = np.average(v, weights=w)
    neff = w.sum() ** 2 / (w ** 2).sum()
    sd = np.sqrt(np.average((v - m) ** 2, weights=w))
    return m, 1.96 * sd / np.sqrt(neff)


def bin_stats(df, src, pct, wt, sexcol):
    rows = []
    df = df.assign(bin=pd.cut(df[pct], EDGES, right=False, labels=False))
    for (sex, b), q in df.groupby([sexcol, "bin"]):
        m = q[q.afm.notna()]
        afm, afm_ci = wstats(m.afm.values, m[wt].values)
        nv, nv_ci = wstats(q.never.values.astype(float), q[wt].values)
        rows.append(dict(source=src, sex="Men" if sex == 1 else "Women", bin=int(b), label=LABELS[int(b)],
                         n=len(q), n_afm=len(m), afm=afm, afm_ci=afm_ci,
                         never=100 * nv, never_ci=100 * nv_ci))
    return rows


def compute():
    import pyarrow.dataset as ds
    fr = []
    for y in [*range(2012, 2020), *range(2021, 2025)]:
        t = ds.dataset(DATA / "acs_full/persons" / f"year={y}").to_table(
            columns=["AGEP", "SEX", "MAR", "MARHT", "MARHYP", "PINCP", "PWGTP"],
            filter=(ds.field("AGEP") >= 40) & (ds.field("AGEP") <= 54)).to_pandas()
        for c in ["SEX", "MAR", "MARHT"]:
            t[c] = pd.to_numeric(t[c], errors="coerce")
        t["year"] = y
        fr.append(t)
    a = pd.concat(fr, ignore_index=True)
    a["pct"] = rank(a, "PINCP", "PWGTP", ["year", "SEX", "AGEP"])
    a["never"] = a.MAR == 5
    a["afm"] = np.where((a.MARHT == 1) & (a.MARHYP > 1900), a.MARHYP - (a.year - a.AGEP), np.nan)
    a.loc[(a.afm < 14) | (a.afm > 54), "afm"] = np.nan

    s = pd.read_parquet(DATA / "sipp/sipp_marr_wealth.parquet")
    s = s[(s.TAGE >= 40) & (s.TAGE <= 59) & (s.WPFINWGT > 0)]
    s = s.sort_values("file_year").drop_duplicates(["SSUID", "PNUM"], keep="last").copy()
    s["ageband"] = s.TAGE // 5
    s["pct"] = rank(s, "THNETWORTH", "WPFINWGT", ["ref_year", "ESEX", "ageband"])
    s["never"] = s.EMS == 6
    s["afm"] = s.TMAR1_YR - s.TDOB_BYEAR
    s.loc[(s.afm < 14) | (s.afm > 59) | s.TMAR1_YR.isna(), "afm"] = np.nan

    res = pd.DataFrame(bin_stats(a, "income_acs", "pct", "PWGTP", "SEX")
                       + bin_stats(s, "wealth_sipp", "pct", "WPFINWGT", "ESEX"))
    res.to_csv(CACHE, index=False)
    return res


def main():
    res = compute() if ("--recompute" in sys.argv or not CACHE.exists()) else pd.read_csv(CACHE)
    pal = pb.apply()
    INK, INK2, MUTED, GRID = pal["INK"], pal["INK2"], pal["MUTED"], pal["GRID"]
    col = {"Men": pb.NAVY, "Women": pb.RED}
    fig, axes = plt.subplots(2, 2, figsize=(13, 9.6), sharex=True)
    fig.subplots_adjust(left=0.065, right=0.93, top=0.80, bottom=0.15, hspace=0.32, wspace=0.16)
    x = np.arange(len(LABELS))
    panels = [("income_acs", "afm", "A   By personal income: age at first marriage", axes[0, 0]),
              ("wealth_sipp", "afm", "B   By household net worth: age at first marriage", axes[0, 1]),
              ("income_acs", "never", "C   By personal income: never married at 40–54 (%)", axes[1, 0]),
              ("wealth_sipp", "never", "D   By household net worth: never married at 40–59 (%)", axes[1, 1])]
    for src, var, title, ax in panels:
        ax.axvspan(17.5, 21.5, color="#f0efec", zorder=0, lw=0)
        ends = {}
        for sex in ["Men", "Women"]:
            d = res[(res.source == src) & (res.sex == sex)].sort_values("bin")
            ax.fill_between(d.bin, d[var] - d[var + "_ci"], d[var] + d[var + "_ci"], color=col[sex],
                            alpha=0.13, lw=0)
            ax.plot(d.bin, d[var], color=col[sex], marker="o", ms=3.6, lw=2)
            ends[sex] = d[var].iloc[-1]
        span = (7 if var == "afm" else 45 if src == "wealth_sipp" else 50) * 0.075
        if abs(ends["Men"] - ends["Women"]) < span:  # nudge overlapping end labels apart
            mid = (ends["Men"] + ends["Women"]) / 2
            hi, lo = ("Men", "Women") if ends["Men"] >= ends["Women"] else ("Women", "Men")
            ends[hi], ends[lo] = mid + span / 2, mid - span / 2
        for sex, yv in ends.items():
            ax.text(21.7, yv, sex, color=INK, fontsize=10.5, fontweight="bold", va="center")
        ax.set_title(title, loc="left", fontsize=11.5, fontweight="bold", color=INK, pad=10)
        ax.set_xlim(-0.6, 21.6)
        ax.yaxis.grid(True, color=GRID, linewidth=0.8)
        if var == "afm":
            ax.set_ylim(24, 31)
        else:
            ax.set_ylim(0, 50 if src == "income_acs" else 45)
        ax.tick_params(labelsize=9.5)
        ax.text(19.5, ax.get_ylim()[0] + 0.97 * (ax.get_ylim()[1] - ax.get_ylim()[0]), "top 10%",
                ha="center", va="top", fontsize=8.6, color=MUTED)
    for ax in axes[1]:
        ax.set_xticks(x)
        ax.set_xticklabels([l if (i % 2 == 0 or i >= 18) else "" for i, l in enumerate(LABELS)],
                           rotation=0, fontsize=8.6)
        ax.set_xlabel("Percentile within sex and age (5-point bins; top decile split finer)",
                      fontsize=9.5, color=INK2)
    # spread the crowded top-decile labels
    for ax in axes[1]:
        for lab in ax.get_xticklabels()[18:]:
            lab.set_rotation(35); lab.set_ha("right")

    def gap(src, sex):
        d = res[(res.source == src) & (res.sex == sex)].set_index("bin")
        return d.loc[21, "afm"] - d.loc[[9, 10], "afm"].mean()

    fig.text(0.04, 0.935, "The rich marry a little later, mostly if they're women. Mainly, they marry more",
             fontsize=17.5, fontweight="bold", color=INK)
    fig.text(0.04, 0.905,
             f"Mean age at first marriage among the ever-married, and share never married, by income and wealth "
             f"percentile. Top-1% vs median: men\n+{gap('income_acs','Men'):.1f} yr by income, "
             f"+{gap('wealth_sipp','Men'):.1f} by wealth; women +{gap('income_acs','Women'):.1f} by income, "
             f"+{gap('wealth_sipp','Women'):.1f} by wealth. The rise happens by the top decile and flattens after.",
             fontsize=11, color=INK2, va="top")
    foot = ("Sources: income, ACS 1-year PUMS 2012–2024 (no 2020), ages 40–54, ranked by personal income within year × sex × "
            "age; age at first marriage for people married once\n(the ACS has no first-marriage year for the remarried). "
            "Wealth, SIPP 2018–2025 files, ages 40–59, ranked by household net worth within year × sex × 5-year age band; "
            "all ever-married.\nBands: 95% CIs. Income and wealth are measured in midlife, after marriage, so marriage itself "
            "moves people between percentiles. SIPP under-covers the very rich (top-1% floor ≈ $4M).")
    fig.text(0.04, 0.035, foot, fontsize=7.8, color=MUTED, linespacing=1.55)

    out = NOTES / "Unwatermarked graphs" / SUBDIR / "marriage_age_by_income_wealth_pct.png"
    out.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(out, dpi=200, facecolor=pal["SURFACE"])
    plt.close(fig)
    wm = NOTES / SUBDIR / (out.stem + "_wm.png")
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)],
                   check=True)
    print(out, wm, sep="\n")


if __name__ == "__main__":
    main()
```
