# Who marries white Americans, by race and sex

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-16.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

![chart 3](chart3.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/white-spouse/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `white_spouse_by_race.py`

```text
Share of married Americans of each race/ethnicity whose spouse is non-Hispanic white, by sex.

Data: American Community Survey 1-year PUMS, 2022, 2023 and 2024 pooled (person files, local parquet
copy in notebooks/us_public_data/acs_full/persons/). ~2.0M opposite-sex married couples.

Couples: the ACS only records relationships to the householder, so a couple is a householder
(RELSHIPP 20) plus their opposite-sex spouse (RELSHIPP 21) in the same household (SERIALNO, year).
Married couples where neither partner is the householder (e.g. living with parents) are missed;
same-sex spouses (RELSHIPP 23) are excluded. Each spouse is counted once as "ego", so a white man
with an Asian wife counts toward "white men" and toward "Asian women".

Race/ethnicity: mutually exclusive groups. Hispanic of any race (HISP != 1) first; the rest by RAC1P:
non-Hispanic white (1), Black (2), AIAN (3-5), Asian (6), NHPI (7), some other race (8), two or more
races (9). "White spouse" means a non-Hispanic white spouse.

Measure: weighted share (person weight PWGTP of the ego) of married egos in each race x sex cell whose
spouse is non-Hispanic white.
  Panel A: all married couples.
  Panel B: newlyweds, egos who married in the 12 months before the survey (MARHM == 1).
  Panel C: all married couples, US-born egos only (NATIVITY == 1); immigrants often arrive
           already married to someone from their origin country, which drags the all-couples rate down.
AIAN, NHPI and "some other race" are computed and saved to the CSV but not charted (small groups;
NHPI/other newlywed cells of ~60-250 people). Pooling three years keeps the smallest charted cell above ~300 people.

Output: chart in the Substack Notes folder (watermarked copy via ~/_watermark/watermark.py 7) and
white_spouse_by_race.csv with shares and unweighted n for every cell.
```

### `white_spouse_pool.py`

```text
Intermarriage with white Americans against two baselines: pool size, and a sex-neutral benchmark.

Data: American Community Survey 1-year PUMS, 2022, 2023 and 2024 pooled (person files, local parquet copy
in notebooks/us_public_data/acs_full/persons/). Couples are householders (RELSHIPP 20) with an
opposite-sex spouse (RELSHIPP 21) in the same household, as in white_spouse_by_race.py, weighted by the
householder's person weight PWGTP. Standard errors use the householder's 80 successive-difference
replicate weights (PWGTP1-80): var = 4/80 * sum_r (est_r - est)^2, with replicate r of the pooled
estimate being the sum of each year's replicate r. Race/ethnicity groups are mutually exclusive:
Hispanic of any race first, then non-Hispanic white, Black, Asian, two or more races; American Indian,
Pacific Islander and "some other race" are kept in the pool but not charted.

Chart 1 (white_spouse_vs_pool): who white people marry, against the size of each group.
  Actual: share of white husbands whose wife is in group X (and of white wives' husbands).
  Random-pairing expectation: what that share would be if each white husband had picked a wife at
  random from the married women in his own state: sum over states of (white husbands in state) x
  (share of married women in state who are X), divided by all white husbands. The pool is married
  people, so it reflects the group's size and where it lives (Asian and Hispanic Americans live in
  states with fewer white people). Actual / expected is the "multiple of random".

Chart 2 (white_spouse_sex_gap): is a group's intermarriage with white people sex-symmetric?
  A single group-level endogamy score (the log-linear odds ratio (XX * WW) / (XW * WX), about 100 for
  Hispanics, 600 for Asians, 1,700 for Black Americans) describes how strongly a group marries in, but it
  is one number for both sexes. If that tendency were the same for X men and X women, the number of
  (X wife, white husband) couples would match the number of (X husband, white wife) couples, scaled by how
  many X women there are per X man. So the measure is
      R = N(X wife + white husband) / N(X husband + white wife)
  and the sex-neutral benchmark is the group's adult sex ratio (women per man, ages 25-54, all marital
  statuses, person-weighted). R far from the benchmark means the gap is about sex, not group size.
  Panel A: all couples. Panel B: couples where both spouses were born in the US (NATIVITY 1), which
  removes couples formed abroad and spouses who immigrated as spouses.

Outputs: two charts in the Substack Notes folder (watermarked via ~/_watermark/watermark.py 7) and
white_spouse_pool.csv (chart 1) and white_spouse_sex_gap.csv (chart 2, with 95% CIs, the benchmark and
the endogamy odds ratio).
```

## Results

### `white_spouse_by_race.csv`

| panel | race | sex | pct | n |
|---|---|---|---|---|
| All married couples | AIAN | Men | 44.483 | 10866 |
| All married couples | AIAN | Women | 44.207 | 11090 |
| All married couples | Asian | Men | 6.717 | 121907 |
| All married couples | Asian | Women | 17.582 | 145635 |
| All married couples | Black | Men | 9.921 | 104762 |
| All married couples | Black | Women | 5.347 | 93801 |
| All married couples | Hispanic | Men | 17.111 | 224559 |
| All married couples | Hispanic | Women | 19.849 | 235136 |
| All married couples | Multiracial | Men | 46.374 | 62711 |
| All married couples | Multiracial | Women | 48.935 | 65244 |
| All married couples | NHPI | Men | 24.158 | 2203 |
| All married couples | NHPI | Women | 22.385 | 2087 |
| All married couples | Other | Men | 9.552 | 8307 |
| All married couples | Other | Women | 11.659 | 8322 |
| All married couples | White | Men | 90.419 | 1479279 |
| All married couples | White | Women | 92.106 | 1453279 |
| Newlyweds (married in the past year) | AIAN | Men | 47.601 | 304 |
| Newlyweds (married in the past year) | AIAN | Women | 37.911 | 309 |
| Newlyweds (married in the past year) | Asian | Men | 14.078 | 2581 |
| Newlyweds (married in the past year) | Asian | Women | 27.223 | 3328 |
| Newlyweds (married in the past year) | Black | Men | 16.713 | 2994 |
| Newlyweds (married in the past year) | Black | Women | 11.771 | 2534 |
| Newlyweds (married in the past year) | Hispanic | Men | 22.202 | 7906 |
| Newlyweds (married in the past year) | Hispanic | Women | 26.171 | 8381 |
| Newlyweds (married in the past year) | Multiracial | Men | 50.120 | 2136 |
| Newlyweds (married in the past year) | Multiracial | Women | 52.321 | 2215 |
| Newlyweds (married in the past year) | NHPI | Men | 40.599 | 64 |
| Newlyweds (married in the past year) | NHPI | Women | 22.769 | 64 |
| Newlyweds (married in the past year) | Other | Men | 19.390 | 254 |
| Newlyweds (married in the past year) | Other | Women | 20.313 | 250 |
| Newlyweds (married in the past year) | White | Men | 83.681 | 34445 |
| Newlyweds (married in the past year) | White | Women | 86.069 | 33603 |
| US-born, all married couples | AIAN | Men | 44.928 | 10691 |
| US-born, all married couples | AIAN | Women | 44.637 | 10871 |
| US-born, all married couples | Asian | Men | 19.229 | 19795 |
| US-born, all married couples | Asian | Women | 29.500 | 22821 |
| US-born, all married couples | Black | Men | 10.922 | 86409 |
| US-born, all married couples | Black | Women | 5.400 | 77224 |
| US-born, all married couples | Hispanic | Men | 29.512 | 108452 |
| US-born, all married couples | Hispanic | Women | 30.773 | 118336 |
| US-born, all married couples | Multiracial | Men | 50.735 | 55143 |
| US-born, all married couples | Multiracial | Women | 52.809 | 56885 |
| US-born, all married couples | NHPI | Men | 30.540 | 1537 |
| US-born, all married couples | NHPI | Women | 28.354 | 1425 |
| US-born, all married couples | Other | Men | 9.367 | 6385 |
| US-born, all married couples | Other | Women | 8.587 | 6014 |
| US-born, all married couples | White | Men | 90.486 | 1411092 |
| US-born, all married couples | White | Women | 92.131 | 1386937 |

_Every 1th row of 48 shown; full file: [white_spouse_by_race.csv](white_spouse_by_race.csv)._

### `white_spouse_pool.csv`

| panel | group | actual | expected | multiple |
|---|---|---|---|---|
| White men's wives | Asian | 2.004 | 6.752 | 0.297 |
| White men's wives | Hispanic | 4.224 | 12.938 | 0.326 |
| White men's wives | Black | 0.469 | 6.424 | 0.073 |
| White men's wives | Multiracial | 2.374 | 3.151 | 0.753 |
| White women's husbands | Asian | 0.664 | 5.609 | 0.118 |
| White women's husbands | Hispanic | 3.667 | 12.333 | 0.297 |
| White women's husbands | Black | 1.001 | 7.146 | 0.140 |
| White women's husbands | Multiracial | 2.180 | 2.984 | 0.731 |

### `white_spouse_sex_gap.csv`

| panel | group | ratio | lo | hi | n_xwife_whus | n_xhus_wwife | sex_ratio_25_54 | endogamy_OR |
|---|---|---|---|---|---|---|---|---|
| All married couples | Asian | 3.070 | 2.989 | 3.151 | 27680 | 8706 | 1.090 | 601.543 |
| All married couples | Hispanic | 1.172 | 1.154 | 1.189 | 53442 | 44417 | 0.945 | 100.863 |
| All married couples | Black | 0.477 | 0.458 | 0.495 | 5169 | 10649 | 1.070 | 1728.102 |
| All married couples | Multiracial | 1.108 | 1.086 | 1.130 | 34824 | 31511 | 1.029 | 27.702 |
| Both spouses US-born | Asian | 1.747 | 1.668 | 1.827 | 6590 | 3714 | 1.090 | 385.438 |
| Both spouses US-born | Hispanic | 1.106 | 1.087 | 1.125 | 38184 | 33657 | 0.945 | 48.248 |
| Both spouses US-born | Black | 0.437 | 0.418 | 0.456 | 3890 | 8831 | 1.070 | 1932.895 |
| Both spouses US-born | Multiracial | 1.083 | 1.061 | 1.105 | 31272 | 28838 | 1.029 | 22.998 |

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `white_spouse_by_race.py`

```python
"""Share of married Americans of each race/ethnicity whose spouse is non-Hispanic white, by sex.

Data: American Community Survey 1-year PUMS, 2022, 2023 and 2024 pooled (person files, local parquet
copy in notebooks/us_public_data/acs_full/persons/). ~2.0M opposite-sex married couples.

Couples: the ACS only records relationships to the householder, so a couple is a householder
(RELSHIPP 20) plus their opposite-sex spouse (RELSHIPP 21) in the same household (SERIALNO, year).
Married couples where neither partner is the householder (e.g. living with parents) are missed;
same-sex spouses (RELSHIPP 23) are excluded. Each spouse is counted once as "ego", so a white man
with an Asian wife counts toward "white men" and toward "Asian women".

Race/ethnicity: mutually exclusive groups. Hispanic of any race (HISP != 1) first; the rest by RAC1P:
non-Hispanic white (1), Black (2), AIAN (3-5), Asian (6), NHPI (7), some other race (8), two or more
races (9). "White spouse" means a non-Hispanic white spouse.

Measure: weighted share (person weight PWGTP of the ego) of married egos in each race x sex cell whose
spouse is non-Hispanic white.
  Panel A: all married couples.
  Panel B: newlyweds, egos who married in the 12 months before the survey (MARHM == 1).
  Panel C: all married couples, US-born egos only (NATIVITY == 1); immigrants often arrive
           already married to someone from their origin country, which drags the all-couples rate down.
AIAN, NHPI and "some other race" are computed and saved to the CSV but not charted (small groups;
NHPI/other newlywed cells of ~60-250 people). Pooling three years keeps the smallest charted cell above ~300 people.

Output: chart in the Substack Notes folder (watermarked copy via ~/_watermark/watermark.py 7) and
white_spouse_by_race.csv with shares and unweighted n for every cell.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd
import pyarrow.dataset as ds

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).parent
D = HERE.parent / "us_public_data/acs_full/persons"
OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
NAME = "white_spouse_by_race"
YEARS = (2022, 2023, 2024)
RACE = {1: "White", 2: "Black", 3: "AIAN", 4: "AIAN", 5: "AIAN", 6: "Asian", 7: "NHPI",
        8: "Other", 9: "Multiracial"}


def load():
    cols = ["SERIALNO", "RELSHIPP", "SEX", "HISP", "RAC1P", "PWGTP", "MARHM", "NATIVITY"]
    parts = []
    for y in YEARS:
        t = ds.dataset(D / f"year={y}").to_table(
            columns=cols, filter=ds.field("RELSHIPP").isin(["20", "21"])).to_pandas()
        t["year"] = y
        parts.append(t)
    d = pd.concat(parts)
    for c in cols[1:]:
        d[c] = pd.to_numeric(d[c])
    d["race"] = d.RAC1P.map(RACE)
    d.loc[d.HISP != 1, "race"] = "Hispanic"
    h = d[d.RELSHIPP == 20].set_index(["year", "SERIALNO"])
    s = d[d.RELSHIPP == 21].set_index(["year", "SERIALNO"])
    c = h.join(s, lsuffix="_h", rsuffix="_s", how="inner")
    c = c[c.SEX_h != c.SEX_s]
    egos = [pd.DataFrame({"race": c[f"race_{a}"], "sex": c[f"SEX_{a}"].map({1: "Men", 2: "Women"}),
                          "white_sp": c[f"race_{b}"] == "White", "w": c[f"PWGTP_{a}"],
                          "new": c[f"MARHM_{a}"] == 1, "usborn": c[f"NATIVITY_{a}"] == 1})
            for a, b in (("h", "s"), ("s", "h"))]
    return pd.concat(egos), len(c)


def shares(p):
    p = p.assign(ww=p.w * p.white_sp)
    t = p.groupby(["race", "sex"]).agg(n=("w", "size"), w=("w", "sum"), ww=("ww", "sum"))
    t["pct"] = 100 * t.ww / t.w
    return t[["pct", "n"]]


def main():
    p, ncouples = load()
    panels = {"All married couples": p, "Newlyweds (married in the past year)": p[p.new],
              "US-born, all married couples": p[p.usborn]}
    res = pd.concat({k: shares(v) for k, v in panels.items()}, names=["panel"]).reset_index()
    res.to_csv(HERE / f"{NAME}.csv", index=False)
    print(f"{ncouples:,} couples")
    print(res.pivot_table(index="race", columns=["panel", "sex"], values="pct").round(1).to_string())

    pb.apply()
    order = ["Multiracial", "Hispanic", "Asian", "Black"]
    labels = {"Multiracial": "Two or more races"}
    fig, axes = plt.subplots(1, 3, figsize=(13, 5.4), sharey=True)
    fig.subplots_adjust(left=0.13, right=0.98, top=0.76, bottom=0.14, wspace=0.12)
    bh = 0.38
    for i, (ax, (title, _)) in enumerate(zip(axes, panels.items())):
        r = res[res.panel == title].set_index(["race", "sex"]).pct
        for j, race in enumerate(order):
            for k, (sex, col) in enumerate((("Women", pb.NAVY), ("Men", pb.GRAYS[0]))):
                v = r[(race, sex)]
                y = j - bh / 2 + k * bh
                ax.barh(y, v, height=bh * 0.92, color=col)
                ax.text(v + 1, y, f"{v:.0f}%", va="center", fontsize=10, fontweight=700, color=pb.INK)
        ax.set_title(f"{'ABC'[i]}  {title}", loc="left", fontsize=12, fontweight=700)
        ax.set_xlim(0, 62)
        ax.set_xticks([0, 20, 40, 60])
        ax.xaxis.set_major_formatter(lambda x, _: f"{x:.0f}%")
        ax.grid(axis="x", color=pb.GRID, lw=0.6)
        ax.grid(axis="y", visible=False)
        ax.tick_params(axis="y", length=0)
        ax.set_yticks(range(len(order)), [labels.get(o, o) for o in order])
        ax.invert_yaxis()
    # direct legend in panel A
    r0 = res[res.panel == "All married couples"].set_index(["race", "sex"]).pct
    axes[0].text(r0[("Multiracial", "Women")] + 8, -bh / 2, "Women", va="center", fontsize=10,
                 color=pb.NAVY, fontweight=700)
    axes[0].text(r0[("Multiracial", "Men")] + 8, bh / 2, "Men", va="center", fontsize=10,
                 color=pb.GRAYS[1], fontweight=700)

    fig.text(0.13, 0.925, "Asian women are far likelier than Asian men to have a white spouse; "
             "among Black Americans it flips", fontsize=15.5, fontweight=700, ha="left")
    fig.text(0.13, 0.865, "Share of married people in each group whose spouse is non-Hispanic white, "
             "by sex", fontsize=11.5, color=pb.INK2, ha="left")
    fig.text(0.13, 0.03, "Source: American Community Survey PUMS 2022–2024 pooled, "
             f"{ncouples / 1e6:.1f}M opposite-sex householder–spouse couples, person-weighted. "
             "Groups are mutually exclusive; Hispanic of any race.\nNewlyweds = married in the 12 months "
             "before the survey. American Indian, Pacific Islander and 'some other race' omitted (in the CSV).",
             fontsize=8.5, color=pb.MUTED, ha="left")
    png = OUT / "Unwatermarked graphs" / f"{NAME}.png"
    fig.savefig(png, dpi=200, facecolor=pb.SURFACE)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(png),
                    str(OUT / f"{NAME}_wm.png")], check=True)


if __name__ == "__main__":
    main()
```

### `white_spouse_pool.py`

```python
"""Intermarriage with white Americans against two baselines: pool size, and a sex-neutral benchmark.

Data: American Community Survey 1-year PUMS, 2022, 2023 and 2024 pooled (person files, local parquet copy
in notebooks/us_public_data/acs_full/persons/). Couples are householders (RELSHIPP 20) with an
opposite-sex spouse (RELSHIPP 21) in the same household, as in white_spouse_by_race.py, weighted by the
householder's person weight PWGTP. Standard errors use the householder's 80 successive-difference
replicate weights (PWGTP1-80): var = 4/80 * sum_r (est_r - est)^2, with replicate r of the pooled
estimate being the sum of each year's replicate r. Race/ethnicity groups are mutually exclusive:
Hispanic of any race first, then non-Hispanic white, Black, Asian, two or more races; American Indian,
Pacific Islander and "some other race" are kept in the pool but not charted.

Chart 1 (white_spouse_vs_pool): who white people marry, against the size of each group.
  Actual: share of white husbands whose wife is in group X (and of white wives' husbands).
  Random-pairing expectation: what that share would be if each white husband had picked a wife at
  random from the married women in his own state: sum over states of (white husbands in state) x
  (share of married women in state who are X), divided by all white husbands. The pool is married
  people, so it reflects the group's size and where it lives (Asian and Hispanic Americans live in
  states with fewer white people). Actual / expected is the "multiple of random".

Chart 2 (white_spouse_sex_gap): is a group's intermarriage with white people sex-symmetric?
  A single group-level endogamy score (the log-linear odds ratio (XX * WW) / (XW * WX), about 100 for
  Hispanics, 600 for Asians, 1,700 for Black Americans) describes how strongly a group marries in, but it
  is one number for both sexes. If that tendency were the same for X men and X women, the number of
  (X wife, white husband) couples would match the number of (X husband, white wife) couples, scaled by how
  many X women there are per X man. So the measure is
      R = N(X wife + white husband) / N(X husband + white wife)
  and the sex-neutral benchmark is the group's adult sex ratio (women per man, ages 25-54, all marital
  statuses, person-weighted). R far from the benchmark means the gap is about sex, not group size.
  Panel A: all couples. Panel B: couples where both spouses were born in the US (NATIVITY 1), which
  removes couples formed abroad and spouses who immigrated as spouses.

Outputs: two charts in the Substack Notes folder (watermarked via ~/_watermark/watermark.py 7) and
white_spouse_pool.csv (chart 1) and white_spouse_sex_gap.csv (chart 2, with 95% CIs, the benchmark and
the endogamy odds ratio).
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import pyarrow.dataset as ds

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).parent
D = HERE.parent / "us_public_data/acs_full/persons"
OUT = Path.home() / "Desktop/Recent Projects/Substack Notes"
YEARS = (2022, 2023, 2024)
RACE = {1: "White", 2: "Black", 3: "AIAN", 4: "AIAN", 5: "AIAN", 6: "Asian", 7: "NHPI",
        8: "Other", 9: "Multiracial"}
GROUPS = ["Asian", "Hispanic", "Black", "Multiracial"]
LABEL = {"Multiracial": "Two or more races"}
REPS = [f"PWGTP{i}" for i in range(1, 81)]
W = ["PWGTP"] + REPS


def race(df):
    r = pd.to_numeric(df.RAC1P).map(RACE)
    r[pd.to_numeric(df.HISP) != 1] = "Hispanic"
    return r


def load():
    """Couple table summed by (state, husband race, wife race, both US-born), plus adult sex ratios."""
    tabs, sexr = [], []
    for y in YEARS:
        dset = ds.dataset(D / f"year={y}")
        st = "ST" if "ST" in dset.schema.names else "STATE"
        cols = ["SERIALNO", "RELSHIPP", "SEX", "HISP", "RAC1P", "NATIVITY", "AGEP", st] + W
        t = dset.to_table(columns=cols, filter=ds.field("RELSHIPP").isin(["20", "21"])).to_pandas()
        t["race"] = race(t)
        t["sex"] = pd.to_numeric(t.SEX)
        t["ub"] = t.NATIVITY == "1"
        h = t[t.RELSHIPP == "20"].set_index("SERIALNO")
        s = t[t.RELSHIPP == "21"].set_index("SERIALNO")[["sex", "race", "ub"]]
        c = h.join(s, rsuffix="_s", how="inner")
        c = c[c.sex != c.sex_s]
        hm = c.sex == 1
        c["hus"] = np.where(hm, c.race, c.race_s)
        c["wife"] = np.where(hm, c.race_s, c.race)
        c["both_ub"] = c.ub & c.ub_s
        c["n"] = 1
        tabs.append(c.groupby([st, "hus", "wife", "both_ub"])[W + ["n"]].sum()
                    .rename_axis(["st", "hus", "wife", "both_ub"]))
        # adult sex ratio by group, all marital statuses
        a = dset.to_table(columns=["SEX", "HISP", "RAC1P", "AGEP"] + W,
                          filter=(ds.field("AGEP") >= 25) & (ds.field("AGEP") <= 54)).to_pandas()
        a["race"] = race(a)
        sexr.append(a.groupby(["race", "SEX"])[W].sum())
        print(y, f"{len(c):,} couples")
    tab = pd.concat(tabs).groupby(level=[0, 1, 2, 3]).sum()
    sexr = pd.concat(sexr).groupby(level=[0, 1]).sum()
    return tab, sexr


def se(est, reps):
    return np.sqrt(4 / 80 * ((np.asarray(reps) - est) ** 2).sum())


def pool_vs_random(tab):
    """For white husbands (wives of) and white wives (husbands of): actual vs state-random share of X."""
    t = tab.groupby(level=["st", "hus", "wife"]).PWGTP.sum()
    rows = []
    for side, ego, other in (("White men's wives", "hus", "wife"), ("White women's husbands", "wife", "hus")):
        m = t.unstack(other, fill_value=0)                    # index (st, ego race), cols partner race
        white = m.xs("White", level=1)                       # rows: state, cols: partner race
        pool = m.groupby(level="st").sum()                   # all married partners by state
        pool_share = pool.div(pool.sum(1), axis=0)
        nwhite = white.sum(1)
        for x in GROUPS:
            actual = white[x].sum() / nwhite.sum()
            expected = (nwhite * pool_share[x]).sum() / nwhite.sum()
            rows.append(dict(panel=side, group=x, actual=100 * actual, expected=100 * expected,
                             multiple=actual / expected))
    return pd.DataFrame(rows)


def sex_gap(tab, sexr):
    rows = []
    sr = sexr.PWGTP.unstack()
    for panel, sub in (("All married couples", tab),
                       ("Both spouses US-born", tab.xs(True, level="both_ub", drop_level=False))):
        g = sub.groupby(level=["hus", "wife"]).sum()
        for x in GROUPS:
            a, b = g.loc[("White", x)], g.loc[(x, "White")]     # (hus, wife)
            r = a.PWGTP / b.PWGTP
            rr = a[REPS].values / b[REPS].values
            s = se(r, rr)
            ratio = sr.loc[x, "2"] / sr.loc[x, "1"]
            OR = (g.loc[(x, x)].PWGTP * g.loc[("White", "White")].PWGTP) / (a.PWGTP * b.PWGTP)
            rows.append(dict(panel=panel, group=x, ratio=r, lo=r - 1.96 * s, hi=r + 1.96 * s,
                             n_xwife_whus=int(a.n), n_xhus_wwife=int(b.n),
                             sex_ratio_25_54=ratio, endogamy_OR=OR))
    return pd.DataFrame(rows)


def save(fig, name):
    png = OUT / "Unwatermarked graphs" / f"{name}.png"
    fig.savefig(png, dpi=200, facecolor=pb.SURFACE)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(png),
                    str(OUT / f"{name}_wm.png")], check=True)


def chart_pool(res, ncouples):
    fig, axes = plt.subplots(1, 2, figsize=(12, 5.2), sharey=True)
    fig.subplots_adjust(left=0.13, right=0.97, top=0.75, bottom=0.15, wspace=0.12)
    bh = 0.38
    for i, (ax, panel) in enumerate(zip(axes, res.panel.unique())):
        r = res[res.panel == panel].set_index("group")
        for j, x in enumerate(GROUPS):
            for k, (col, c) in enumerate((("actual", pb.NAVY), ("expected", pb.MUTE))):
                v = r.loc[x, col]
                y = j - bh / 2 + k * bh
                ax.barh(y, v, height=bh * 0.92, color=c)
                ax.text(v + 0.3, y, f"{v:.1f}%", va="center", fontsize=10,
                        fontweight=700 if k == 0 else 400, color=pb.INK if k == 0 else pb.INK2)
            ax.text(16.5, j, f"{r.loc[x, 'multiple']:.2f}×", va="center", ha="right", fontsize=11,
                    fontweight=700, color=pb.INK)
        ax.set_title(f"{'AB'[i]}  {panel}", loc="left", fontsize=12, fontweight=700)
        ax.set_xlim(0, 16.5)
        ax.set_xticks([0, 5, 10, 15])
        ax.xaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
        ax.grid(axis="x", color=pb.GRID, lw=0.6)
        ax.grid(axis="y", visible=False)
        ax.tick_params(axis="y", length=0)
        ax.set_yticks(range(len(GROUPS)), [LABEL.get(g, g) for g in GROUPS])
        ax.set_ylim(len(GROUPS) - 0.5, -0.75)
        ax.text(16.5, -0.62, "actual ÷ random", ha="right", fontsize=9, color=pb.MUTED)
    r0 = res[res.panel == res.panel.iloc[0]].set_index("group")
    axes[0].text(r0.loc["Asian", "actual"] + 2.3, -bh / 2, "Actual", va="center", fontsize=10,
                 color=pb.NAVY, fontweight=700)
    axes[0].text(r0.loc["Asian", "expected"] + 1.6, bh / 2, "Random within state",
                 va="center", fontsize=10, color=pb.INK2)
    fig.text(0.13, 0.925, "For their numbers, white men marry Asian women as often as Hispanic women; "
             "Asian men rarely", fontsize=15, fontweight=700, ha="left")
    fig.text(0.13, 0.865, "Share of white Americans' spouses who belong to each group, against what "
             "random pairing within their state would give", fontsize=11.5, color=pb.INK2, ha="left")
    fig.text(0.13, 0.03, "Source: American Community Survey PUMS 2022–2024 pooled, "
             f"{ncouples / 1e6:.1f}M opposite-sex householder–spouse couples. Random = each white spouse "
             "picks a partner at random from married people\nof the opposite sex in their state. "
             "Groups are mutually exclusive; Hispanic of any race; white = non-Hispanic white.",
             fontsize=8.5, color=pb.MUTED, ha="left")
    save(fig, "white_spouse_vs_pool")


def chart_gap(res):
    fig, axes = plt.subplots(1, 2, figsize=(12, 5.0), sharey=True)
    fig.subplots_adjust(left=0.13, right=0.97, top=0.73, bottom=0.2, wspace=0.10)
    for i, (ax, panel) in enumerate(zip(axes, res.panel.unique())):
        r = res[res.panel == panel].set_index("group")
        for j, x in enumerate(GROUPS):
            c = pb.RED if x == "Asian" else pb.NAVY
            v, lo, hi = r.loc[x, ["ratio", "lo", "hi"]]
            ax.plot([lo, hi], [j, j], color=c, lw=2.2, solid_capstyle="butt")
            ax.plot(v, j, "o", color=c, ms=9)
            ax.plot(r.loc[x, "sex_ratio_25_54"], j, "|", color=pb.INK2, ms=16, mew=2)
            lab = f"{v:.1f} : 1" if v >= 1 else f"1 : {1 / v:.1f}"
            ax.text(v, j - 0.28, lab, ha="center", fontsize=10.5, fontweight=700, color=pb.INK)
        ax.set_xscale("log")
        ax.set_xlim(0.25, 5)
        ax.set_xticks([0.25, 0.5, 1, 2, 4], ["1 : 4", "1 : 2", "1 : 1", "2 : 1", "4 : 1"])
        ax.minorticks_off()
        ax.axvline(1, color=pb.INK2, lw=0.8)
        ax.set_title(f"{'AB'[i]}  {panel}", loc="left", fontsize=12, fontweight=700)
        ax.grid(axis="x", color=pb.GRID, lw=0.6)
        ax.grid(axis="y", visible=False)
        ax.tick_params(axis="y", length=0)
        ax.set_yticks(range(len(GROUPS)), [LABEL.get(g, g) for g in GROUPS])
        ax.set_ylim(len(GROUPS) - 0.5, -0.8)
    axes[0].annotate("Sex-neutral benchmark\n(group's women per man, 25–54)",
                     xy=(res.iloc[0].sex_ratio_25_54, 0.12), xytext=(0.27, 0.62), fontsize=8.5,
                     color=pb.INK2, arrowprops=dict(arrowstyle="-", color=pb.MUTED, lw=0.7))
    fig.text(0.13, 0.925, "Asian–white couples run 3 to 1 Asian wife; still 1.75 to 1 when both "
             "spouses are US-born", fontsize=15, fontweight=700, ha="left")
    fig.text(0.13, 0.865, "Couples with a wife from the group and a white husband, per couple with a "
             "husband from the group and a white wife (log scale, 95% CI)", fontsize=11.5,
             color=pb.INK2, ha="left")
    fig.text(0.13, 0.025, "Source: American Community Survey PUMS 2022–2024 pooled, householder–spouse "
             "couples, householder weights; 95% CIs from the 80 replicate weights.\nBenchmark (gray tick): "
             "if the group's women and men married white people at the same rate, the ratio would equal "
             "the group's adult sex ratio.\nRight of the tick, the group's women marry white people more "
             "than its men do; left of it, its men do.",
             fontsize=8.5, color=pb.MUTED, ha="left")
    save(fig, "white_spouse_sex_gap")


def main():
    tab, sexr = load()
    ncouples = int(tab.n.sum())
    pool = pool_vs_random(tab)
    gap = sex_gap(tab, sexr)
    pool.to_csv(HERE / "white_spouse_pool.csv", index=False)
    gap.to_csv(HERE / "white_spouse_sex_gap.csv", index=False)
    pd.set_option("display.width", 200)
    print(pool.round(2).to_string(index=False))
    print(gap.round(2).to_string(index=False))
    pb.apply()
    chart_pool(pool, ncouples)
    chart_gap(gap)


if __name__ == "__main__":
    main()
```
