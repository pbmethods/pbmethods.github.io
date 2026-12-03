# Where each sex's own top 10%, 5%, 3% and 1% of income begins: CPS ASEC 2024, ACS 2024, PSID 2021

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-03.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/top-income-by-sex/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `top_income_by_sex.py`

```text
Where each sex's own top 10%, 5%, 3% and 1% of income begins, in three US surveys.

Question: the "top 1%" line usually quoted (around $500k) is one line for everyone. Men and women have very
different income distributions, so what income puts a man in the top 1% of men, and a woman in the top 1% of
women? Same for the top 10%, 5% and 3%.

Data (all in notebooks/us_public_data/)
  CPS ASEC 2024 (Census/BLS Annual Social and Economic Supplement, public-use person file pppub24.csv):
    income in calendar 2023, nominal 2023 dollars. Total personal income PTOTVAL; earnings PEARNVAL.
    Weight MARSUPWT.
  ACS 2024 1-year PUMS (acs_full/persons/year=2024): income in the past 12 months, put in 2024 dollars with
    ADJINC. Total personal income PINCP; earnings PERNP (wages plus self-employment). Weight PWGTP.
  PSID 2021 wave (psid_slim.parquet, from the PSID-SHELF long file): labor earnings of household reference
    persons and spouses/partners only (EARN_TOT_RD_RP / _SP, real 2024 dollars). Weight IW_CROSS.

Method
  Population: adults 18 and over with positive income of the measure in question (so the top 1% of women is
  the top 1% of women who had any income, not of all women). Each sex is ranked against its own sex only.
  Cutoffs are weighted percentiles (the 90th, 95th, 97th and 99th) by sex; "pooled" ranks both sexes together.
  Also reported: women's share of the pooled top 1%, weighted.

Known limits (see CAVEATS.md)
  ACS replaces each income component above a state cap ($398k-$907k for 2024 wages) with one stand-in value per
  state; about 1.6% of male wage earners sit at it, so the ACS men's 99th percentile falls inside top-coded
  values and is flagged. CPS answers bunch at round numbers. PSID covers heads and spouses only and has about
  50 people above each sex's 99th percentile.

Run:  uv run --with pandas,pyarrow python top_income_by_sex.py   (writes top_income_by_sex.csv here)
```

### `top_income_by_sex_chart.py`

```text
Chart: where each sex's own top 10%, 5%, 3% and 1% of income begins (CPS ASEC 2024, ACS 2024, PSID 2021).

Reads top_income_by_sex.csv, written by top_income_by_sex.py (see that script's docstring for data and method).

Panel A: CPS ASEC 2024, total personal income in calendar 2023 (nominal 2023 dollars), adults 18+ with positive
  income. Bars are the weighted 90th, 95th, 97th and 99th percentiles for men and for women, each ranked within
  their own sex.
Panel B: the 99th-percentile cutoff in every source and measure, for men, women and pooled, against the
  commonly quoted $500k "top 1%" line. ACS men are drawn hollow: the ACS top-codes income above state caps, and
  the men's 99th percentile sits inside the top-coded values, so it is likely overstated. CPS is in 2023
  dollars, ACS and PSID in 2024 dollars (about 3% apart).

Run:  uv run --with matplotlib,pillow,fonttools,pandas python top_income_by_sex_chart.py
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/Gender differences/ (original in
Unwatermarked graphs/Gender differences/).
```

## Results

### `top_income_by_sex.csv`

| source | measure | group | n | top 10% | top 5% | top 3% | top 1% | women_share_of_pooled_top1 |
|---|---|---|---|---|---|---|---|---|
| CPS ASEC 2024 | Total personal income | Men | 49191 | 154500.000 | 210514.000 | 266100.000 | 467491.000 | 0.261 |
| CPS ASEC 2024 | Total personal income | Women | 50860 | 110000.000 | 150025.000 | 184720.000 | 300000.000 | 0.261 |
| CPS ASEC 2024 | Total personal income | Pooled | 100051 | 133043.000 | 184200.000 | 229980.000 | 382100.000 | 0.261 |
| CPS ASEC 2024 | Earnings | Men | 37574 | 150000.000 | 200000.000 | 250000.000 | 450000.000 | 0.270 |
| CPS ASEC 2024 | Earnings | Women | 34301 | 111000.000 | 150000.000 | 182800.000 | 300000.000 | 0.270 |
| CPS ASEC 2024 | Earnings | Pooled | 71875 | 135000.000 | 180000.000 | 224000.000 | 400000.000 | 0.270 |
| ACS 2024 | Total personal income | Men | 1246324 | 152287.500 | 217263.500 | 294422.500 | 559808.850 | 0.236 |
| ACS 2024 | Total personal income | Women | 1270184 | 104570.750 | 146196.000 | 182745.000 | 307113.125 | 0.236 |
| ACS 2024 | Total personal income | Pooled | 2516508 | 130256.575 | 183760.250 | 235131.900 | 446710.000 | 0.236 |
| ACS 2024 | Earnings | Men | 900456 | 152287.500 | 215233.000 | 299498.750 | 578692.500 | 0.225 |
| ACS 2024 | Earnings | Women | 834970 | 111677.500 | 152287.500 | 182745.000 | 304575.000 | 0.225 |
| ACS 2024 | Earnings | Pooled | 1735426 | 134013.000 | 187821.250 | 241629.500 | 480213.250 | 0.225 |
| PSID 2021 | Earnings (heads and spouses) | Men | 4824 | 165221.970 | 219509.189 | 283237.663 | 531070.618 | 0.171 |
| PSID 2021 | Earnings (heads and spouses) | Women | 5178 | 112114.908 | 147519.616 | 176406.317 | 244292.484 | 0.171 |
| PSID 2021 | Earnings (heads and spouses) | Pooled | 10002 | 144451.208 | 180564.010 | 224229.816 | 377650.217 | 0.171 |

## Notes and caveats

# Caveats: where each sex's top 10/5/3/1% of income begins

- **Ranked within sex, among people with income.** "Top 1% of women" means the top 1% of women 18+ with positive
  income of that kind, not of all women. Counting everyone (zeros included) lowers every cutoff, and lowers
  women's more, because more women have no earnings.
- **Individuals, not households.** The familiar ~$500k–$650k "top 1%" figures are for tax units or households
  (IRS AGI, often a couple's combined income, including capital gains). Individual cutoffs are lower: about $380k
  of total income in CPS with both sexes ranked together.
- **ACS top-coding.** The ACS replaces income above a state cap ($398k–$907k for 2024 wages) with one stand-in
  value per state. About 1.6% of male wage earners (0.5% of women) sit at that value, so the men's 99th
  percentile in ACS lands inside it and is likely overstated. Use CPS for the men's top 1%; ACS is fine for women
  and for the 90th–97th percentiles.
- **CPS rounding.** Survey answers bunch at round numbers, which is why many CPS cutoffs are exactly $150k or $300k.
  The CPS also swaps high values among top-coded respondents to protect privacy; this keeps the distribution but
  adds noise at the very top.
- **PSID is thin at the top.** It covers household heads and spouses only (not other adults in the home) and has
  about 50 people above each sex's 99th percentile, so its top-1% cutoffs, especially women's $244k, are the least
  certain in the chart.
- **Survey income misses some top income.** Surveys under-report capital gains and business income at the top
  compared with tax records, so all cutoffs here lean low for the very top.
- **Different years and dollars.** CPS is calendar 2023 in nominal dollars; ACS (2024) and PSID (2021 earnings
  in real 2024 dollars) are in 2024 dollars, about 3% higher.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `top_income_by_sex.py`

```python
"""Where each sex's own top 10%, 5%, 3% and 1% of income begins, in three US surveys.

Question: the "top 1%" line usually quoted (around $500k) is one line for everyone. Men and women have very
different income distributions, so what income puts a man in the top 1% of men, and a woman in the top 1% of
women? Same for the top 10%, 5% and 3%.

Data (all in notebooks/us_public_data/)
  CPS ASEC 2024 (Census/BLS Annual Social and Economic Supplement, public-use person file pppub24.csv):
    income in calendar 2023, nominal 2023 dollars. Total personal income PTOTVAL; earnings PEARNVAL.
    Weight MARSUPWT.
  ACS 2024 1-year PUMS (acs_full/persons/year=2024): income in the past 12 months, put in 2024 dollars with
    ADJINC. Total personal income PINCP; earnings PERNP (wages plus self-employment). Weight PWGTP.
  PSID 2021 wave (psid_slim.parquet, from the PSID-SHELF long file): labor earnings of household reference
    persons and spouses/partners only (EARN_TOT_RD_RP / _SP, real 2024 dollars). Weight IW_CROSS.

Method
  Population: adults 18 and over with positive income of the measure in question (so the top 1% of women is
  the top 1% of women who had any income, not of all women). Each sex is ranked against its own sex only.
  Cutoffs are weighted percentiles (the 90th, 95th, 97th and 99th) by sex; "pooled" ranks both sexes together.
  Also reported: women's share of the pooled top 1%, weighted.

Known limits (see CAVEATS.md)
  ACS replaces each income component above a state cap ($398k-$907k for 2024 wages) with one stand-in value per
  state; about 1.6% of male wage earners sit at it, so the ACS men's 99th percentile falls inside top-coded
  values and is flagged. CPS answers bunch at round numbers. PSID covers heads and spouses only and has about
  50 people above each sex's 99th percentile.

Run:  uv run --with pandas,pyarrow python top_income_by_sex.py   (writes top_income_by_sex.csv here)
"""
import glob
from pathlib import Path

import numpy as np
import pandas as pd

HERE = Path(__file__).parent
D = HERE.parent / "us_public_data"
QS = {"top 10%": 0.90, "top 5%": 0.95, "top 3%": 0.97, "top 1%": 0.99}


def wq(x, w, q):
    o = np.argsort(x, kind="stable")
    x, w = np.asarray(x, float)[o], np.asarray(w, float)[o]
    return x[np.searchsorted(np.cumsum(w) / w.sum(), q)]


def cutoffs(src, measure, df, inc, wt, sex, male, female):
    d = df[(df.age >= 18) & (df[inc] > 0)]
    rows = []
    for lab, z in [("Men", d[d[sex] == male]), ("Women", d[d[sex] == female]), ("Pooled", d)]:
        r = dict(source=src, measure=measure, group=lab, n=len(z))
        r.update({k: wq(z[inc], z[wt], q) for k, q in QS.items()})
        rows.append(r)
    top = d[d[inc] >= rows[-1]["top 1%"]]
    for r in rows:
        r["women_share_of_pooled_top1"] = top.loc[top[sex] == female, wt].sum() / top[wt].sum()
    return rows


def main():
    rows = []
    c = pd.read_csv(D / "asecpub24csv" / "pppub24.csv", usecols=["A_AGE", "A_SEX", "MARSUPWT", "PTOTVAL", "PEARNVAL"])
    c = c[c.MARSUPWT > 0].rename(columns={"A_AGE": "age"})
    rows += cutoffs("CPS ASEC 2024", "Total personal income", c, "PTOTVAL", "MARSUPWT", "A_SEX", 1, 2)
    rows += cutoffs("CPS ASEC 2024", "Earnings", c, "PEARNVAL", "MARSUPWT", "A_SEX", 1, 2)

    cols = ["STATE", "ADJINC", "PWGTP", "AGEP", "SEX", "WAGP", "PERNP", "PINCP"]
    a = pd.concat(pd.read_parquet(f, columns=cols) for f in glob.glob(str(D / "acs_full/persons/year=2024/*.parquet")))
    a = a.dropna(subset=["PINCP"]).rename(columns={"AGEP": "age"})
    a["SEX"] = a.SEX.astype(int)
    w = a[(a.age >= 18) & (a.WAGP > 0)]
    at_cap = w.WAGP == w.groupby("STATE").WAGP.transform("max")
    for s, lab in [(1, "men"), (2, "women")]:
        print(f"ACS: {100 * w[at_cap & (w.SEX == s)].PWGTP.sum() / w[w.SEX == s].PWGTP.sum():.2f}% of {lab} "
              "wage earners at their state's wage top-code")
    for col in ["WAGP", "PERNP", "PINCP"]:
        a[col] = a[col] * a.ADJINC / 1e6
    rows += cutoffs("ACS 2024", "Total personal income", a, "PINCP", "PWGTP", "SEX", 1, 2)
    rows += cutoffs("ACS 2024", "Earnings", a, "PERNP", "PWGTP", "SEX", 1, 2)

    p = pd.read_parquet(D / "psid_slim.parquet", columns=["YEAR", "REL", "IW_CROSS", "DEMO_SEX", "DEMO_AGE_GEN",
                                                          "EARN_TOT_RD_RP", "EARN_TOT_RD_SP"])
    p = p[(p.YEAR == p.YEAR.max()) & p.REL.isin([1, 2]) & (p.IW_CROSS > 0)].copy()
    p["EARN"] = np.where(p.REL == 1, p.EARN_TOT_RD_RP, p.EARN_TOT_RD_SP)
    p = p.rename(columns={"DEMO_AGE_GEN": "age"})
    rows += cutoffs(f"PSID {int(p.YEAR.max())}", "Earnings (heads and spouses)", p, "EARN", "IW_CROSS", "DEMO_SEX", 1, 2)

    out = pd.DataFrame(rows)
    out.round(3).to_csv(HERE / "top_income_by_sex.csv", index=False)
    pd.set_option("display.width", 200)
    print(out.round(2).to_string(index=False))


if __name__ == "__main__":
    main()
```

### `top_income_by_sex_chart.py`

```python
"""Chart: where each sex's own top 10%, 5%, 3% and 1% of income begins (CPS ASEC 2024, ACS 2024, PSID 2021).

Reads top_income_by_sex.csv, written by top_income_by_sex.py (see that script's docstring for data and method).

Panel A: CPS ASEC 2024, total personal income in calendar 2023 (nominal 2023 dollars), adults 18+ with positive
  income. Bars are the weighted 90th, 95th, 97th and 99th percentiles for men and for women, each ranked within
  their own sex.
Panel B: the 99th-percentile cutoff in every source and measure, for men, women and pooled, against the
  commonly quoted $500k "top 1%" line. ACS men are drawn hollow: the ACS top-codes income above state caps, and
  the men's 99th percentile sits inside the top-coded values, so it is likely overstated. CPS is in 2023
  dollars, ACS and PSID in 2024 dollars (about 3% apart).

Run:  uv run --with matplotlib,pillow,fonttools,pandas python top_income_by_sex_chart.py
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/Gender differences/ (original in
Unwatermarked graphs/Gender differences/).
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

HERE = Path(__file__).parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
OUT_WM = NOTES / "Gender differences"
OUT_RAW = NOTES / "Unwatermarked graphs" / "Gender differences"

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
plt.rcParams["text.parse_math"] = False  # literal $ signs
TIERS = ["top 10%", "top 5%", "top 3%", "top 1%"]
MEN, WOMEN, POOL = pb.NAVY, pb.GRAYS[0], pb.INK


def k(v):
    return f"${v / 1000:,.0f}k"


def chart(d):
    fig, (a, b) = plt.subplots(1, 2, figsize=(12.5, 6.6), dpi=150, gridspec_kw=dict(width_ratios=[1.15, 1], wspace=0.42))

    # --- A: CPS tiers
    c = d[(d.source == "CPS ASEC 2024") & (d.measure == "Total personal income")].set_index("group")
    h = 0.34
    for i, t in enumerate(TIERS):
        y = len(TIERS) - 1 - i
        m, w = c.loc["Men", t], c.loc["Women", t]
        a.barh(y + h / 2 + 0.01, m, height=h, color=MEN)
        a.barh(y - h / 2 - 0.01, w, height=h, color=WOMEN)
        a.text(m + 8000, y + h / 2, k(m), va="center", fontsize=10, fontweight="bold", color=pb.INK)
        a.text(w + 8000, y - h / 2, k(w), va="center", fontsize=10, fontweight="bold", color=pb.INK)
        a.text(548000, y, f"women's line\n= {100 * w / m:.0f}% of men's", va="center", ha="left",
               fontsize=8.8, color=pb.INK2, linespacing=1.25)
        if i == 0:
            a.text(m * 0.5, y + h / 2, "Men", va="center", ha="center", fontsize=9.5, fontweight="bold", color="white")
            a.text(w * 0.5, y - h / 2, "Women", va="center", ha="center", fontsize=9.5, fontweight="bold", color="white")
    a.set_yticks(range(len(TIERS)), [f"Enters the\n{t}" for t in reversed(TIERS)], fontsize=10, color=pb.INK)
    a.set_xlim(0, 660000)
    a.set_ylim(-0.6, len(TIERS) - 0.25)
    a.set_xticks(range(0, 500001, 100000), [k(v) for v in range(0, 500001, 100000)], fontsize=9)
    a.grid(axis="y", visible=False)
    a.grid(axis="x", color=pb.GRID, lw=0.8)
    a.set_title("A  Where each sex's top group begins\n     CPS ASEC 2024, total personal income (2023)",
                loc="left", fontsize=11.5, fontweight="bold", color=pb.INK, pad=10, linespacing=1.4)

    # --- B: top 1% by source
    rows = [("CPS ASEC 2024", "Total personal income", "CPS, total income"),
            ("CPS ASEC 2024", "Earnings", "CPS, earnings"),
            ("ACS 2024", "Total personal income", "ACS, total income"),
            ("ACS 2024", "Earnings", "ACS, earnings"),
            ("PSID 2021", "Earnings (heads and spouses)", "PSID, earnings\n(heads & spouses)")]
    b.axvline(500000, color=pb.RED, lw=1.4, ls=(0, (4, 3)), zorder=1)
    b.text(494000, -0.62, 'the usual "$500k" top-1% line', color=pb.INK, fontsize=8.8, va="center", ha="right")
    for i, (src, meas, lab) in enumerate(rows):
        y = len(rows) - 1 - i
        s = d[(d.source == src) & (d.measure == meas)].set_index("group")["top 1%"]
        b.plot([s.Women, s.Men], [y, y], color=pb.GRID, lw=3, zorder=2, solid_capstyle="round")
        hollow = src.startswith("ACS")
        b.scatter(s.Men, y, s=95, zorder=4, color=pb.SURFACE if hollow else MEN, edgecolor=MEN, lw=2)
        b.scatter(s.Women, y, s=95, zorder=4, color=WOMEN, edgecolor=pb.SURFACE, lw=1.5)
        b.plot([s.Pooled, s.Pooled], [y - 0.2, y + 0.2], color=POOL, lw=1.6, zorder=3)
        box = dict(facecolor=pb.SURFACE, edgecolor="none", pad=1.2)
        b.text(s.Women, y - 0.24, k(s.Women), ha="center", va="top", fontsize=8.8, color=pb.INK, bbox=box, zorder=5)
        b.text(s.Men, y - 0.24, k(s.Men) + ("*" if hollow else ""), ha="center", va="top", fontsize=8.8,
               color=pb.INK, fontweight="bold", bbox=box, zorder=5)
    yt = len(rows) - 1
    b.text(d.loc[(d.source == "CPS ASEC 2024") & (d.measure == "Total personal income") & (d.group == "Women"), "top 1%"].item(),
           yt + 0.32, "Women", ha="center", fontsize=9, fontweight="bold", color=pb.INK)
    b.text(d.loc[(d.source == "CPS ASEC 2024") & (d.measure == "Total personal income") & (d.group == "Men"), "top 1%"].item(),
           yt + 0.32, "Men", ha="center", fontsize=9, fontweight="bold", color=pb.INK)
    b.set_yticks(range(len(rows)), [r[2] for r in reversed(rows)], fontsize=9.5, color=pb.INK)
    b.set_xlim(200000, 640000)
    b.set_ylim(-0.8, len(rows) - 0.3)
    b.set_xticks(range(200000, 600001, 100000), [k(v) for v in range(200000, 600001, 100000)], fontsize=9)
    b.grid(axis="y", visible=False)
    b.grid(axis="x", color=pb.GRID, lw=0.8)
    b.set_title("B  Entry to the top 1%, every source\n     Black tick: both sexes ranked together",
                loc="left", fontsize=11.5, fontweight="bold", color=pb.INK, pad=10, linespacing=1.4)

    cw, cm = c.loc["Women", "top 1%"], c.loc["Men", "top 1%"]
    share = c["women_share_of_pooled_top1"].iloc[0]
    fig.suptitle(f"A woman reaches the top 1% of women at {k(cw)}. A man needs {k(cm)}.",
                 x=0.03, y=0.985, ha="left", fontsize=16, fontweight="bold", color=pb.INK)
    fig.text(0.03, 1 - 0.62 / fig.get_figheight(),
             f"Income at which each sex's own top group begins, adults 18+ with any income. Ranked together, the top 1% "
             f"starts at {k(c.loc['Pooled', 'top 1%'])} (CPS) and women are {share:.0%} of it.",
             ha="left", fontsize=10.5, color=pb.INK2)
    fig.text(0.03, 0.18 / fig.get_figheight(),
             "Weighted percentiles. CPS ASEC 2024 (income in 2023, nominal $); ACS 2024 1-year PUMS and PSID 2021 "
             "(2024 $). Earnings = wages + self-employment. PSID covers household heads and spouses only.\n"
             "* ACS replaces incomes above state caps ($398k–$907k) with one stand-in value per state; the men's 99th "
             "percentile falls in those values, so it is likely overstated.",
             ha="left", fontsize=8.2, color=pb.MUTED, linespacing=1.5)
    fig.subplots_adjust(left=0.115, right=0.975, top=1 - 1.45 / fig.get_figheight(), bottom=0.95 / fig.get_figheight())
    OUT_RAW.mkdir(parents=True, exist_ok=True)
    path = OUT_RAW / "top_income_by_sex.png"
    fig.savefig(path, facecolor=pb.SURFACE)
    plt.close(fig)
    return path


if __name__ == "__main__":
    path = chart(pd.read_csv(HERE / "top_income_by_sex.csv"))
    OUT_WM.mkdir(parents=True, exist_ok=True)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(path),
                    str(OUT_WM / f"{path.stem}_wm.png")], check=True)
    print("wrote", path)
```
