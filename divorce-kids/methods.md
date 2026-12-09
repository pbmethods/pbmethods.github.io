# How many divorces involve children? Divorces with a child of the marriage, by age at first marriage (SIPP 2025)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-09.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/divorce-kids/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `divorce_kids_by_marriage_age_data.py`

```text
Of first marriages that ended in divorce, the share that had a child together, by age at first marriage (SIPP 2025).

Run:  uv run --with polars,pandas,pyarrow python notebooks/divorce/divorce_kids_by_marriage_age_data.py
Input: SIPP 2025 public-use file (notebooks/us_public_data/sipp/raw/pu2025.csv). Marital history comes from
  sipp/sipp2025_marhist.parquet (as in divorce_by_marriage_age_data.py); fertility history (TCEB, children ever
  born or fathered, and TCBYR_1..20, each biological child's birth year) is pulled from the raw file on first run
  into sipp/sipp2025_fert.parquet.
Writes notebooks/divorce/divorce_kids_by_marriage_age.csv.

Sample: the same as the divorce-by-age-at-marriage chart. Everyone whose first marriage began 1980-2014, one record
per person (December 2024), weighted by WPFINWGT, age at marriage = wedding year - (2024 - age), +/-1 year, ages
18-45 with under-18 pooled into 18. "Divorced" = the first marriage ended in divorce (EWIDIV1 = 2) and the couple
separated within 10 years of the wedding (TSEP1_YR - TMAR1_YR <= 10). Robustness: all divorces of those marriages,
whenever they separated.

Outcomes, among the divorced:
  - kid_marriage: the respondent had a biological child born from the wedding year through the separation year.
    SIPP does not name each child's other parent, so this treats a birth during the marriage as a child of the
    marriage. Births in the wedding year are included (some were conceived, or born, just before the wedding).
  - kid_strict: the same, from the year after the wedding through the separation year.
  - kid_before_sep: any biological child born by the separation year, including children born before the wedding.
  Men report children fathered, which is known to be under-reported for children who don't live with them; the
  table is also split by sex, and women's answers are the better measure.
For comparison, kid_marriage is also given for first marriages of the same cohorts that did not end within 10 years,
over their first 10 years (wedding year through wedding year + 10).
Over all first marriages in the sample: div10 (divorced within 10 years) and div10_kid (divorced within 10 years
after having a child during the marriage), i.e. divorces with a child per first marriage.
Interval: normal approximation with Kish's effective sample size.
```

### `divorce_kids_by_marriage_age_chart.py`

```text
How many US first-marriage divorces involve a child of the marriage, by age at the wedding (SIPP 2025).

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/divorce/divorce_kids_by_marriage_age_chart.py
Data: notebooks/divorce/divorce_kids_by_marriage_age.csv, built by divorce_kids_by_marriage_age_data.py from the US
  Census Bureau's Survey of Income and Program Participation 2025 (reference year 2024, panels 2022-2025):
  retrospective marital histories plus each respondent's biological children's birth years. See that script's
  docstring for the full method; in short:
  - Sample: men and women whose first marriage began 1980-2014 (9,725 people), weighted by the SIPP person weight;
    the same sample as the divorce_by_marriage_age chart.
  - Divorced = the first marriage ended in divorce and the couple separated within 10 years of the wedding year.
  - "With a child" = the respondent had a biological child born from the wedding year through the separation year.
    SIPP does not name each child's other parent, so a birth during the marriage is taken to be the couple's child.
    Children born before the wedding year are not counted.
  - Panel A: among divorces within 10 years, the share with such a child.
  - Panel B: among all first marriages, the share that ended within 10 years in a divorce with such a child.
  - Age at marriage is +/-1 year (birth year from age in December 2024); under-18 weddings pooled with 18.
  - Whiskers are 95% intervals using Kish's effective sample size.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/:
  divorce_kids_by_marriage_age.png
```

## Results

### `divorce_kids_by_marriage_age.csv`

| group | sex | outcome | age_band | share | lo | hi | n |
|---|---|---|---|---|---|---|---|
| divorced within 10y | all | kid_marriage | 20 or younger | 0.488 | 0.439 | 0.536 | 600 |
| divorced within 10y | all | kid_marriage | 31-34 | 0.352 | 0.275 | 0.429 | 204 |
| divorced within 10y | all | kid_strict | 25-26 | 0.407 | 0.340 | 0.475 | 303 |
| divorced within 10y | all | kid_before_sep | 20 or younger | 0.547 | 0.498 | 0.595 | 600 |
| divorced within 10y | all | kid_before_sep | 31-34 | 0.556 | 0.476 | 0.637 | 204 |
| divorced within 10y | women | kid_marriage | 25-26 | 0.433 | 0.328 | 0.538 | 121 |
| divorced within 10y | women | kid_strict | 20 or younger | 0.438 | 0.379 | 0.498 | 402 |
| divorced within 10y | women | kid_strict | 31-34 | 0.305 | 0.189 | 0.420 | 89 |
| divorced within 10y | women | kid_before_sep | 25-26 | 0.596 | 0.492 | 0.700 | 121 |
| divorced within 10y | men | kid_marriage | 20 or younger | 0.482 | 0.400 | 0.565 | 198 |
| divorced within 10y | men | kid_marriage | 31-34 | 0.354 | 0.254 | 0.453 | 115 |
| divorced within 10y | men | kid_strict | 25-26 | 0.430 | 0.341 | 0.519 | 182 |
| divorced within 10y | men | kid_before_sep | 20 or younger | 0.496 | 0.414 | 0.579 | 198 |
| divorced within 10y | men | kid_before_sep | 31-34 | 0.492 | 0.388 | 0.597 | 115 |
| divorced ever | all | kid_marriage | 25-26 | 0.601 | 0.547 | 0.654 | 480 |
| divorced ever | all | kid_strict | 20 or younger | 0.521 | 0.478 | 0.564 | 771 |
| divorced ever | all | kid_strict | 31-34 | 0.395 | 0.331 | 0.459 | 311 |
| divorced ever | all | kid_before_sep | 25-26 | 0.706 | 0.655 | 0.756 | 480 |
| divorced ever | women | kid_marriage | 20 or younger | 0.574 | 0.522 | 0.627 | 514 |
| divorced ever | women | kid_marriage | 31-34 | 0.411 | 0.313 | 0.509 | 139 |
| divorced ever | women | kid_strict | 25-26 | 0.549 | 0.467 | 0.632 | 214 |
| divorced ever | women | kid_before_sep | 20 or younger | 0.642 | 0.591 | 0.693 | 514 |
| divorced ever | women | kid_before_sep | 31-34 | 0.665 | 0.571 | 0.759 | 139 |
| divorced ever | men | kid_marriage | 25-26 | 0.605 | 0.534 | 0.676 | 266 |
| divorced ever | men | kid_strict | 20 or younger | 0.503 | 0.431 | 0.576 | 257 |
| divorced ever | men | kid_strict | 31-34 | 0.413 | 0.328 | 0.499 | 172 |
| divorced ever | men | kid_before_sep | 25-26 | 0.701 | 0.634 | 0.768 | 266 |
| not divorced within 10y | all | kid_marriage | 20 or younger | 0.844 | 0.811 | 0.876 | 679 |
| not divorced within 10y | all | kid_marriage | 31-34 | 0.667 | 0.631 | 0.702 | 922 |
| not divorced within 10y | women | kid_marriage | 25-26 | 0.868 | 0.834 | 0.901 | 573 |
| not divorced within 10y | men | kid_marriage | 20 or younger | 0.809 | 0.744 | 0.874 | 187 |
| not divorced within 10y | men | kid_marriage | 31-34 | 0.726 | 0.680 | 0.772 | 482 |
| all first marriages | all | div10 | 25-26 | 0.207 | 0.182 | 0.233 | 1404 |
| all first marriages | all | div10_kid | 20 or younger | 0.242 | 0.214 | 0.270 | 1279 |
| all first marriages | all | div10_kid | 31-34 | 0.061 | 0.045 | 0.078 | 1126 |
| all first marriages | women | div10 | 25-26 | 0.171 | 0.138 | 0.205 | 694 |
| all first marriages | women | div10_kid | 20 or younger | 0.230 | 0.197 | 0.264 | 894 |
| all first marriages | women | div10_kid | 31-34 | 0.061 | 0.036 | 0.085 | 529 |
| all first marriages | men | div10 | 25-26 | 0.241 | 0.203 | 0.279 | 710 |
| all first marriages | men | div10_kid | 20 or younger | 0.269 | 0.216 | 0.321 | 385 |
| all first marriages | men | div10_kid | 31-34 | 0.061 | 0.039 | 0.084 | 597 |

_Every 6th row of 243 shown; full file: [divorce_kids_by_marriage_age.csv](divorce_kids_by_marriage_age.csv)._

## Notes and caveats

# Caveats: divorces with children, by age at first marriage

- **Child of the marriage is inferred.** SIPP records each respondent's biological children's birth years, not the other
  parent. A child born between the wedding year and the separation year is treated as the couple's. Births from an
  affair or a separation that wasn't recorded would be miscounted, but these should be rare.
- **Children born before the wedding are left out.** This matters most for the youngest brides and grooms. Counting
  any child born by the separation adds 6–10 points in most age bands.
- **Men under-report children they fathered**, especially children who don't live with them. Women's answers alone give
  much the same picture (49% at 20 or younger, 21% at 35–45), but the cells for ages 25–30 have fewer than 100 divorces
  each and are noisy.
- **Wedding-year births are counted.** A stricter version that starts the year after the wedding lowers each band by
  about 3–8 points (in the CSV as `kid_strict`).
- **Only the first 10 years are covered.** Over all divorces of these marriages, whenever they happened, the shares are
  about 10 points higher (57% at 20 or younger, 34% at 35–45).
- **Retrospective recall.** The histories come from people alive and living in the US in 2022–2025, and separation
  years are recalled.
- **Age at marriage is ±1 year**, because birth year is derived from age in December 2024.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `divorce_kids_by_marriage_age_data.py`

```python
"""Of first marriages that ended in divorce, the share that had a child together, by age at first marriage (SIPP 2025).

Run:  uv run --with polars,pandas,pyarrow python notebooks/divorce/divorce_kids_by_marriage_age_data.py
Input: SIPP 2025 public-use file (notebooks/us_public_data/sipp/raw/pu2025.csv). Marital history comes from
  sipp/sipp2025_marhist.parquet (as in divorce_by_marriage_age_data.py); fertility history (TCEB, children ever
  born or fathered, and TCBYR_1..20, each biological child's birth year) is pulled from the raw file on first run
  into sipp/sipp2025_fert.parquet.
Writes notebooks/divorce/divorce_kids_by_marriage_age.csv.

Sample: the same as the divorce-by-age-at-marriage chart. Everyone whose first marriage began 1980-2014, one record
per person (December 2024), weighted by WPFINWGT, age at marriage = wedding year - (2024 - age), +/-1 year, ages
18-45 with under-18 pooled into 18. "Divorced" = the first marriage ended in divorce (EWIDIV1 = 2) and the couple
separated within 10 years of the wedding (TSEP1_YR - TMAR1_YR <= 10). Robustness: all divorces of those marriages,
whenever they separated.

Outcomes, among the divorced:
  - kid_marriage: the respondent had a biological child born from the wedding year through the separation year.
    SIPP does not name each child's other parent, so this treats a birth during the marriage as a child of the
    marriage. Births in the wedding year are included (some were conceived, or born, just before the wedding).
  - kid_strict: the same, from the year after the wedding through the separation year.
  - kid_before_sep: any biological child born by the separation year, including children born before the wedding.
  Men report children fathered, which is known to be under-reported for children who don't live with them; the
  table is also split by sex, and women's answers are the better measure.
For comparison, kid_marriage is also given for first marriages of the same cohorts that did not end within 10 years,
over their first 10 years (wedding year through wedding year + 10).
Over all first marriages in the sample: div10 (divorced within 10 years) and div10_kid (divorced within 10 years
after having a child during the marriage), i.e. divorces with a child per first marriage.
Interval: normal approximation with Kish's effective sample size.
"""
from pathlib import Path

import numpy as np
import pandas as pd
import polars as pl

HERE = Path(__file__).resolve().parent
SIPP = HERE.parent / "us_public_data" / "sipp"
MARHIST = SIPP / "sipp2025_marhist.parquet"
FERT = SIPP / "sipp2025_fert.parquet"
OUT = HERE / "divorce_kids_by_marriage_age.csv"
REF_YEAR = 2024
FIRST_MAR, LAST_MAR = 1980, 2014
HORIZON = 10
AGE_LO, AGE_HI = 18, 45
KIDS = [f"TCBYR_{i}" for i in range(1, 21)]
BINS = [("20 or younger", 18, 20), ("21-22", 21, 22), ("23-24", 23, 24), ("25-26", 25, 26), ("27-28", 27, 28),
        ("29-30", 29, 30), ("31-34", 31, 34), ("35-45", 35, 45)]


def extract_fert():
    cols = ["SSUID", "PNUM", "SPANEL", "MONTHCODE", "TCEB"] + KIDS
    df = (pl.scan_csv(SIPP / "raw" / "pu2025.csv", separator="|", infer_schema=False).select(cols)
          .filter(pl.col("MONTHCODE") == "12").collect())
    df = df.with_columns([pl.col(c).cast(pl.Int64, strict=False) for c in cols if c != "SSUID"]).drop("MONTHCODE")
    df.write_parquet(FERT)


def share(g, col):
    w = g.WPFINWGT.to_numpy()
    y = g[col].to_numpy().astype(float)
    p = (w * y).sum() / w.sum()
    neff = w.sum() ** 2 / (w ** 2).sum()
    se = np.sqrt(p * (1 - p) / neff)
    return dict(share=p, lo=max(p - 1.96 * se, 0), hi=min(p + 1.96 * se, 1), n=len(g))


def born_between(d, lo, hi):
    yrs = d[KIDS].to_numpy(float)
    return (np.nan_to_num((yrs >= lo.to_numpy()[:, None]) & (yrs <= hi.to_numpy()[:, None]))).any(axis=1)


def main():
    if not FERT.exists():
        extract_fert()
    d = pd.read_parquet(MARHIST).merge(pd.read_parquet(FERT), on=["SSUID", "PNUM", "SPANEL"], how="left")
    d = d[d.TMAR1_YR.between(FIRST_MAR, LAST_MAR)].copy()
    d["mar_age"] = (d.TMAR1_YR - (REF_YEAR - d.TAGE)).clip(lower=AGE_LO)
    d = d[d.mar_age <= AGE_HI]
    print("TCEB missing:", d.TCEB.isna().sum(), "| TCEB>20:", (d.TCEB > 20).sum())
    d[KIDS] = d[KIDS].where(d[KIDS] > 1900)
    sep = d.TSEP1_YR.where(d.TSEP1_YR > 1900)
    divorced = (d.EWIDIV1 == 2) & sep.notna()
    d["div10"] = divorced & ((sep - d.TMAR1_YR) <= HORIZON)
    end = sep.where(divorced, d.TMAR1_YR + HORIZON)
    d["kid_marriage"] = born_between(d, d.TMAR1_YR, end)
    d["kid_strict"] = born_between(d, d.TMAR1_YR + 1, end)
    d["kid_before_sep"] = born_between(d, pd.Series(0, index=d.index), end)
    d["intact10"] = ~divorced | ((sep - d.TMAR1_YR) > HORIZON)
    d["sex"] = d.ESEX.map({1: "men", 2: "women"})
    d["div10_kid"] = d.div10 & d.kid_marriage
    groups = {"divorced within 10y": d[d.div10], "divorced ever": d[divorced],
              "not divorced within 10y": d[d.intact10]}
    rows = []
    for gname, g in groups.items():
        for sname, gs in [("all", g), ("women", g[g.sex == "women"]), ("men", g[g.sex == "men"])]:
            for col in ["kid_marriage", "kid_strict", "kid_before_sep"]:
                if gname.startswith("not") and col != "kid_marriage":
                    continue
                for lab, a0, a1 in BINS + [("all ages", AGE_LO, AGE_HI)]:
                    rows.append(dict(group=gname, sex=sname, outcome=col, age_band=lab,
                                     **share(gs[gs.mar_age.between(a0, a1)], col)))
    for sname, gs in [("all", d), ("women", d[d.sex == "women"]), ("men", d[d.sex == "men"])]:
        for col in ["div10", "div10_kid"]:
            for lab, a0, a1 in BINS + [("all ages", AGE_LO, AGE_HI)]:
                rows.append(dict(group="all first marriages", sex=sname, outcome=col, age_band=lab,
                                 **share(gs[gs.mar_age.between(a0, a1)], col)))
    out = pd.DataFrame(rows)
    out.to_csv(OUT, index=False, float_format="%.4f")
    pd.set_option("display.width", 220)
    for sname in ["all", "women", "men"]:
        t = out[out.sex == sname].assign(col=lambda x: x.group + " | " + x.outcome)
        print(f"\n== {sname}: share")
        print(t.pivot(index="age_band", columns="col", values="share").reindex([b[0] for b in BINS] + ["all ages"])
              .round(3).to_string())
    print("\nn (all, kid_marriage):")
    t = out[(out.sex == "all") & (out.outcome == "kid_marriage")]
    print(t.pivot(index="age_band", columns="group", values="n").reindex([b[0] for b in BINS] + ["all ages"]))


if __name__ == "__main__":
    main()
```

### `divorce_kids_by_marriage_age_chart.py`

```python
"""How many US first-marriage divorces involve a child of the marriage, by age at the wedding (SIPP 2025).

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/divorce/divorce_kids_by_marriage_age_chart.py
Data: notebooks/divorce/divorce_kids_by_marriage_age.csv, built by divorce_kids_by_marriage_age_data.py from the US
  Census Bureau's Survey of Income and Program Participation 2025 (reference year 2024, panels 2022-2025):
  retrospective marital histories plus each respondent's biological children's birth years. See that script's
  docstring for the full method; in short:
  - Sample: men and women whose first marriage began 1980-2014 (9,725 people), weighted by the SIPP person weight;
    the same sample as the divorce_by_marriage_age chart.
  - Divorced = the first marriage ended in divorce and the couple separated within 10 years of the wedding year.
  - "With a child" = the respondent had a biological child born from the wedding year through the separation year.
    SIPP does not name each child's other parent, so a birth during the marriage is taken to be the couple's child.
    Children born before the wedding year are not counted.
  - Panel A: among divorces within 10 years, the share with such a child.
  - Panel B: among all first marriages, the share that ended within 10 years in a divorce with such a child.
  - Age at marriage is +/-1 year (birth year from age in December 2024); under-18 weddings pooled with 18.
  - Whiskers are 95% intervals using Kish's effective sample size.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/:
  divorce_kids_by_marriage_age.png
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
NAME = "divorce_kids_by_marriage_age"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED = pb.INK, pb.INK2, pb.MUTED
BANDS = ["20 or younger", "21-22", "23-24", "25-26", "27-28", "29-30", "31-34", "35-45"]
LABELS = ["20 or\nyounger", "21–22", "23–24", "25–26", "27–28", "29–30", "31–34", "35–45"]


def get(d, group, outcome):
    t = d[(d.sex == "all") & (d.group == group) & (d.outcome == outcome)].set_index("age_band")
    return t.reindex(BANDS), t.loc["all ages"]


def bars(ax, t, colors, ymax):
    x = np.arange(len(t))
    y = t.share.to_numpy() * 100
    ax.bar(x, y, width=0.72, color=colors, zorder=2)
    ax.errorbar(x, y, yerr=[y - t.lo * 100, t.hi * 100 - y], fmt="none", ecolor=MUTED, elinewidth=1, capsize=0,
                zorder=3)
    for xi, yi, hi in zip(x, y, t.hi * 100):
        ax.text(xi, hi + ymax * 0.015, f"{yi:.0f}%", ha="center", va="bottom", fontsize=10, fontweight="bold",
                color=INK)
    ax.set_xticks(x)
    ax.set_xticklabels(LABELS, fontsize=9.5)
    ax.set_xlim(-0.6, len(t) - 0.4)
    ax.set_ylim(0, ymax)
    ticks = range(0, ymax + 1, 10)
    ax.set_yticks(ticks)
    ax.set_yticklabels([f"{v}%" for v in ticks])
    ax.set_xlabel("Age at first marriage", color=INK2)
    ax.grid(axis="x", visible=False)
    return x, y


def main():
    d = pd.read_csv(HERE / "divorce_kids_by_marriage_age.csv")
    a_t, a_all = get(d, "divorced within 10y", "kid_marriage")
    b_t, b_all = get(d, "all first marriages", "div10_kid")
    n_div = int(a_all.n)
    young, ref = b_t.share.iloc[0] * 100, b_t.share.loc["27-28"] * 100

    fig = plt.figure(figsize=(13, 7.6))
    gs = fig.add_gridspec(1, 2, left=0.055, right=0.975, top=0.80, bottom=0.2, wspace=0.13)
    a, b = fig.add_subplot(gs[0]), fig.add_subplot(gs[1])

    fig.text(0.055, 0.945, f"Marry at 20 or younger, and 1 in 4 marriages ends in a divorce with kids within 10 years",
             fontsize=19, fontweight="bold", ha="left")
    fig.text(0.055, 0.88, f"About half of early divorces from marriages begun in the early-to-mid 20s involve a child "
             f"born during the marriage; after 30 it's about a third. Combined with higher\ndivorce rates, a divorce "
             f"with a child is {young / ref:.1f} times as common for weddings at 20 or younger ({young:.0f}%) as at "
             f"27–28 ({ref:.0f}%).", fontsize=11.5, color=INK2, ha="left", linespacing=1.4)

    bars(a, a_t, [pb.NAVY] * len(a_t), 70)
    a.set_title("A  Of first marriages divorced within 10 years: share with a child", loc="left", fontsize=12.5,
                fontweight="bold", pad=10)

    bars(b, b_t, [pb.RED] + [pb.GRAYS[0]] * (len(b_t) - 1), 30)
    b.set_title("B  Of all first marriages: divorced within 10 years, with a child", loc="left", fontsize=12.5,
                fontweight="bold", pad=10)

    foot = (
        "Source: US Census Bureau, Survey of Income and Program Participation 2025 (panels 2022–2025), retrospective marital "
        f"and fertility histories; men and women whose first marriage\nbegan 1980–2014 (n = 9,725; {n_div:,} divorced within "
        "10 years), weighted. Divorced = separated within 10 years of the wedding and later divorced. With a child = the "
        "respondent had a\nbiological child born between the wedding year and the separation year (SIPP doesn't name the "
        "other parent; children born before the wedding year not counted). Age at marriage ±1 year.\n"
        "Whiskers: 95% intervals."
    )
    fig.text(0.055, 0.025, foot, fontsize=8.3, color=MUTED, ha="left", va="bottom", linespacing=1.45)

    orig = NOTES / "Unwatermarked graphs" / f"{NAME}.png"
    wm = NOTES / f"{NAME}_wm.png"
    orig.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(orig, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(orig), str(wm)], check=True)
    print("wrote", orig, "and", wm)


if __name__ == "__main__":
    main()
```
