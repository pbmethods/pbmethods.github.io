# College grads' fertility and marriage timing by politics (GSS 2010-2024, ACS 2019-2024)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-07.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/ba-ideology-fertility/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `ba_ideology_chart.py`

```text
College graduates' fertility and marriage timing split by politics.

Method
------
A. Children ever born, by ideology. GSS cumulative file (gss7224_r2.dta), survey years 2010-2024,
   respondents aged 40-59 with a bachelor's degree or higher (DEGREE >= 3). CHILDS = children ever
   born (top-coded at 8). Ideology from POLVIEWS: liberal 1-3, moderate 4, conservative 5-7;
   "very liberal" = 1-2 and "very conservative" = 6-7 (the extremes overlap the three main groups).
   Weighted by WTSSPS (WTSSALL where missing).
B. Age at first marriage, by where college graduates live. ACS 1-year PUMS 2019 and 2021-2024,
   ages 40-54 (born about 1965-1984), BA or higher (SCHL >= 21), married exactly once (MARHT 1),
   so the year of the most recent marriage (MARHYP) is the first marriage. Age at first marriage =
   MARHYP - (survey year - AGEP). Place by 2020 presidential margin: deep blue = Biden +15 or more
   (CA CT DE HI IL MD MA NJ NY OR RI VT WA), DC separately, deep red = Trump +20 or more (AL AR ID KY
   ND OK SD TN UT WV WY). Weighted by PWGTP. Place stands in for ideology: the ACS asks no politics.
C. Children by age at first birth and ideology. Same GSS sample as A, parents only, binned by age at
   first birth (AGEKDBRN): under 25, 25-29, 30-34, 35+.
Error bars: 95% intervals, weighted mean +/- 1.96 x SE (effective-n approximation).
Replacement fertility drawn at 2.1.
```

## Results

### `ba_ideology_results.csv`

| panel | group | sub | value | ci | n | share30 |
|---|---|---|---|---|---|---|
| A | Very liberal |  | 1.461 | 0.123 | 593 |  |
| A | Liberal |  | 1.559 | 0.098 | 953 |  |
| A | Moderate |  | 1.901 | 0.128 | 782 |  |
| A | Conservative |  | 2.152 | 0.116 | 893 |  |
| A | Very conservative |  | 2.277 | 0.161 | 517 |  |
| C | Liberal | Under 25 | 2.771 | 0.330 | 109 |  |
| C | Liberal | 25–29 | 2.254 | 0.150 | 171 |  |
| C | Liberal | 30–34 | 1.989 | 0.112 | 207 |  |
| C | Liberal | 35+ | 1.708 | 0.136 | 169 |  |
| C | Moderate | Under 25 | 2.740 | 0.257 | 172 |  |
| C | Moderate | 25–29 | 2.379 | 0.163 | 176 |  |
| C | Moderate | 30–34 | 2.185 | 0.203 | 151 |  |
| C | Moderate | 35+ | 1.896 | 0.346 | 103 |  |
| C | Conservative | Under 25 | 2.941 | 0.296 | 161 |  |
| C | Conservative | 25–29 | 2.629 | 0.175 | 253 |  |
| C | Conservative | 30–34 | 2.441 | 0.165 | 201 |  |
| C | Conservative | 35+ | 1.623 | 0.183 | 102 |  |
| B | Washington, DC |  | 32.232 | 0.288 | 2613 | 64.829 |
| B | Deep-blue states |  | 29.249 | 0.024 | 348450 | 41.831 |
| B | Other states |  | 28.033 | 0.022 | 447989 | 32.932 |
| B | Deep-red states |  | 26.686 | 0.057 | 67264 | 25.505 |

## Notes and caveats

# Caveats: college grads' fertility and marriage timing by politics

- **Place stands in for politics in panel B.** The ACS asks no political questions, so panel B compares where college graduates live, not how they vote. DC is the extreme case, and people who marry late may move to, or stay in, big liberal cities.
- **Married-once only in panel B.** The ACS records only the most recent marriage year, so first-marriage age is known only for people married once. Ages 40–54 leave little room for first marriages still to come.
- **Self-placed ideology.** GSS ideology is self-placement on a 7-point scale and is measured at 40–59, after family formation. Having children may move people's politics as well as the reverse.
- **Men's fertility is undercounted.** Men under-report children in surveys. The ideology gap is similar for men and women in the GSS.
- **GSS age at first marriage stops in 2006.** That's why panel C uses age at first birth. Among older GSS cohorts of college graduates (1974–2006), those married before 25 averaged about 2.5–2.6 children and those married at 30+ about 1.7–1.8.
- **Sample sizes.** The GSS has about 900 college graduates per main ideology group. The binned cells in panel C hold 100–250 each.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `ba_ideology_chart.py`

```python
"""College graduates' fertility and marriage timing split by politics.

Method
------
A. Children ever born, by ideology. GSS cumulative file (gss7224_r2.dta), survey years 2010-2024,
   respondents aged 40-59 with a bachelor's degree or higher (DEGREE >= 3). CHILDS = children ever
   born (top-coded at 8). Ideology from POLVIEWS: liberal 1-3, moderate 4, conservative 5-7;
   "very liberal" = 1-2 and "very conservative" = 6-7 (the extremes overlap the three main groups).
   Weighted by WTSSPS (WTSSALL where missing).
B. Age at first marriage, by where college graduates live. ACS 1-year PUMS 2019 and 2021-2024,
   ages 40-54 (born about 1965-1984), BA or higher (SCHL >= 21), married exactly once (MARHT 1),
   so the year of the most recent marriage (MARHYP) is the first marriage. Age at first marriage =
   MARHYP - (survey year - AGEP). Place by 2020 presidential margin: deep blue = Biden +15 or more
   (CA CT DE HI IL MD MA NJ NY OR RI VT WA), DC separately, deep red = Trump +20 or more (AL AR ID KY
   ND OK SD TN UT WV WY). Weighted by PWGTP. Place stands in for ideology: the ACS asks no politics.
C. Children by age at first birth and ideology. Same GSS sample as A, parents only, binned by age at
   first birth (AGEKDBRN): under 25, 25-29, 30-34, 35+.
Error bars: 95% intervals, weighted mean +/- 1.96 x SE (effective-n approximation).
Replacement fertility drawn at 2.1.
"""
import subprocess, sys
from pathlib import Path
import numpy as np, pandas as pd
import matplotlib.pyplot as plt

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

HERE = Path(__file__).resolve().parent
DATA = HERE.parent / "us_public_data"
CACHE = HERE / "ba_ideology_results.csv"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
SUBDIR = "Marriage"
BLUE_P, RED_P, GRAY_P = "#1f6fe5", "#d7261e", "#8a8984"  # US political coding


def ws(v, w):
    v, w = np.asarray(v, float), np.asarray(w, float)
    m = np.average(v, weights=w); neff = w.sum() ** 2 / (w ** 2).sum()
    return m, 1.96 * np.sqrt(np.average((v - m) ** 2, weights=w) / neff), len(v)


def compute():
    rows = []
    cols = ["year", "agekdbrn", "degree", "polviews", "childs", "age", "wtssps", "wtssall"]
    g = pd.read_stata(DATA / "gss7224_r2.dta", columns=cols, convert_categoricals=False)
    g["w"] = g.wtssps.fillna(g.wtssall)
    g = g[(g.w > 0) & (g.year >= 2010) & g.age.between(40, 59) & (g.degree >= 3) & g.childs.notna()]
    groups = {"Very liberal": [1, 2], "Liberal": [1, 2, 3], "Moderate": [4], "Conservative": [5, 6, 7],
              "Very conservative": [6, 7]}
    for k, v in groups.items():
        q = g[g.polviews.isin(v)]
        m, ci, n = ws(q.childs, q.w)
        rows.append(dict(panel="A", group=k, sub="", value=m, ci=ci, n=n))
    par = g[(g.childs > 0) & g.agekdbrn.between(12, 59)].copy()
    par["afb"] = pd.cut(par.agekdbrn, [0, 24, 29, 34, 60], labels=["Under 25", "25–29", "30–34", "35+"])
    for k in ["Liberal", "Moderate", "Conservative"]:
        for b, q in par[par.polviews.isin(groups[k])].groupby("afb", observed=True):
            m, ci, n = ws(q.childs, q.w)
            rows.append(dict(panel="C", group=k, sub=b, value=m, ci=ci, n=n))

    import pyarrow.dataset as ds
    FIPS = dict(AL=1, AR=5, CA=6, CT=9, DE=10, HI=15, ID=16, IL=17, KY=21, MD=24, MA=25, NJ=34, NY=36,
                ND=38, OK=40, OR=41, RI=44, SD=46, TN=47, UT=49, VT=50, WA=53, WV=54, WY=56)
    blue = {FIPS[s] for s in "CA CT DE HI IL MD MA NJ NY OR RI VT WA".split()}
    red = {FIPS[s] for s in "AL AR ID KY ND OK SD TN UT WV WY".split()}
    fr = []
    for y in [2019, 2021, 2022, 2023, 2024]:
        dd = ds.dataset(DATA / "acs_full/persons" / f"year={y}")
        st = "STATE" if "STATE" in dd.schema.names else "ST"
        t = dd.to_table(columns=["AGEP", "MARHT", "MARHYP", "SCHL", st, "PWGTP"],
                        filter=(ds.field("AGEP") >= 40) & (ds.field("AGEP") <= 54)).to_pandas()
        fr.append(t.rename(columns={st: "STATE"}).assign(year=y))
    a = pd.concat(fr, ignore_index=True)
    for c in ["MARHT", "SCHL", "STATE"]:
        a[c] = pd.to_numeric(a[c], errors="coerce")
    a = a[(a.SCHL >= 21) & (a.MARHT == 1) & (a.MARHYP > 1900)]
    a["afm"] = a.MARHYP - (a.year - a.AGEP)
    a = a[a.afm.between(14, 54)]
    a["place"] = np.select([a.STATE == 11, a.STATE.isin(blue), a.STATE.isin(red)],
                           ["Washington, DC", "Deep-blue states", "Deep-red states"], "Other states")
    for k in ["Washington, DC", "Deep-blue states", "Other states", "Deep-red states"]:
        q = a[a.place == k]
        m, ci, n = ws(q.afm, q.PWGTP)
        rows.append(dict(panel="B", group=k, sub="", value=m, ci=ci, n=n,
                         share30=100 * np.average(q.afm >= 30, weights=q.PWGTP)))
    res = pd.DataFrame(rows)
    res.to_csv(CACHE, index=False)
    return res


def main():
    res = compute() if ("--recompute" in sys.argv or not CACHE.exists()) else pd.read_csv(CACHE)
    pal = pb.apply()
    INK, INK2, MUTED, GRID = pal["INK"], pal["INK2"], pal["MUTED"], pal["GRID"]
    fig, axes = plt.subplots(1, 3, figsize=(15, 6.9), gridspec_kw=dict(width_ratios=[1.05, 1, 1.05]))
    fig.subplots_adjust(left=0.05, right=0.975, top=0.73, bottom=0.2, wspace=0.28)

    # A: children by ideology
    ax = axes[0]
    A = res[res.panel == "A"].set_index("group")
    order = ["Very liberal", "Liberal", "Moderate", "Conservative", "Very conservative"]
    cols = ["#8fb5f0", BLUE_P, GRAY_P, RED_P, "#9e1b15"]
    y = A.loc[order, "value"].values
    ax.bar(range(5), y, color=cols, width=0.68, yerr=A.loc[order, "ci"], ecolor=INK2,
           error_kw=dict(lw=1, capsize=3))
    for i, v in enumerate(y):
        ax.text(i, 0.12, f"{v:.2f}", ha="center", va="bottom", color="white", fontsize=11, fontweight="bold")
    ax.axhline(2.1, color=INK, lw=1, ls=(0, (4, 3)))
    ax.text(-0.45, 2.16, "Replacement, 2.1", fontsize=9, color=INK2)
    ax.set_xticks(range(5)); ax.set_xticklabels(["Very\nliberal", "Liberal", "Moderate", "Conser-\nvative",
                                                  "Very\nconservative"], fontsize=9.5)
    ax.set_ylim(0, 2.75)
    ax.set_title("A   Children per college grad, ages 40–59", loc="left", fontsize=11.5, fontweight="bold",
                 color=INK, pad=10)

    # B: age at first marriage by place
    ax = axes[1]
    B = res[res.panel == "B"].set_index("group")
    border = ["Washington, DC", "Deep-blue states", "Other states", "Deep-red states"]
    bcols = [BLUE_P, "#8fb5f0", GRAY_P, RED_P]
    yb = B.loc[border, "value"].values
    ax.barh(range(4)[::-1], yb, color=bcols, height=0.62, xerr=B.loc[border, "ci"], ecolor=INK2,
            error_kw=dict(lw=1, capsize=3))
    for i, (k, v) in enumerate(zip(border, yb)):
        ax.text(v + 0.35, 3 - i, f"{v:.1f}", va="center", fontsize=11, fontweight="bold", color=INK)
        ax.text(20.3, 3 - i - 0.42, f"{B.loc[k, 'share30']:.0f}% married at 30+", va="center",
                fontsize=8.6, color=MUTED)
    ax.set_yticks(range(4)[::-1]); ax.set_yticklabels(border, fontsize=9.8)
    ax.set_xlim(20, 34.5)
    ax.axvline(30, color=INK, lw=1, ls=(0, (4, 3)))
    ax.xaxis.grid(True, color=GRID, lw=0.8); ax.yaxis.grid(False)
    ax.set_xlabel("Mean age at first marriage", fontsize=9.5, color=INK2)
    ax.set_title("B   College grads' age at first marriage, by place", loc="left", fontsize=11.5,
                 fontweight="bold", color=INK, pad=10)

    # C: children by age at first birth x ideology
    ax = axes[2]
    C = res[res.panel == "C"]
    bins = ["Under 25", "25–29", "30–34", "35+"]
    off = {"Liberal": -0.06, "Moderate": 0, "Conservative": 0.06}
    for k, c in [("Moderate", GRAY_P), ("Liberal", BLUE_P), ("Conservative", RED_P)]:
        d = C[C.group == k].set_index("sub").loc[bins]
        xs = np.arange(4) + off[k]
        ax.errorbar(xs, d.value, yerr=d.ci, color=c, lw=2.2 if k != "Moderate" else 1.4, marker="o", ms=5,
                    capsize=0, elinewidth=1)
        ax.text(3.18, d.value.iloc[-1] + {"Liberal": 0.07, "Moderate": 0.2, "Conservative": -0.1}[k], k,
                fontsize=10, fontweight="bold", color=INK, va="center")
    ax.axhline(2.1, color=INK, lw=1, ls=(0, (4, 3)))
    ax.text(-0.25, 2.03, "Replacement, 2.1", fontsize=9, color=INK2, va="top")
    ax.set_xticks(range(4)); ax.set_xticklabels(bins, fontsize=9.5)
    ax.set_xlim(-0.3, 3.95); ax.set_ylim(1.3, 3.25)
    ax.set_xlabel("Age at first birth", fontsize=9.5, color=INK2)
    ax.set_title("C   Children per college-grad parent, by start age", loc="left", fontsize=11.5,
                 fontweight="bold", color=INK, pad=10)

    fig.text(0.04, 0.93, "Conservative college grads marry young and have replacement fertility; liberal ones don't",
             fontsize=17.5, fontweight="bold", color=INK)
    fig.text(0.04, 0.895,
             "Among Americans with a bachelor's degree, conservatives average 2.15 children and liberals 1.56. College grads in DC "
             "first marry at 32 on average,\nin deep-red states at under 27. Starting later explains part of the gap, but not all: "
             "at every age of first birth, conservative parents have more children.",
             fontsize=11, color=INK2, va="top")
    foot = ("Sources: A and C, General Social Survey 2010–2024, BA or higher, ages 40–59, children ever born; ideology is "
            "self-placement (liberal 1–3, moderate 4, conservative 5–7 on a 7-point scale;\n'very' = the two end points). "
            "B, ACS 1-year PUMS 2019 and 2021–2024, BA or higher, ages 40–54, married once (the ACS gives no first-marriage "
            "year for the remarried); deep blue = Biden +15 or more in 2020,\ndeep red = Trump +20 or more. Place stands "
            "in for politics, and people who marry late may move to cities like DC. Error bars: 95% CIs.")
    fig.text(0.04, 0.035, foot, fontsize=7.8, color=MUTED, linespacing=1.55)

    out = NOTES / "Unwatermarked graphs" / SUBDIR / "ba_ideology_marriage_fertility.png"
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
