# Jealousy by gender: Pew ATP 2019, Add Health Wave III, and China's CHFLS 1999-2000

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-20.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/jealousy-gender/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `jealousy_by_gender.py`

```text
Jealousy by gender: every jealousy item in our survey data, men vs women.

Chart 1 (jealousy_by_gender): one row per measure, men vs women.
- Pew Research Center American Trends Panel Wave 56 (Oct 2019), adults with a spouse or partner who uses social
  media: SNSFEEL_W56, "Have you ever felt jealous or unsure about your relationship because of the way your current
  spouse or partner interacts with other people on social media?" Share answering yes. Weight WEIGHT_W56.
- Add Health Wave III (2001-02, ages about 18-26), public-use file. Section 20 (relationship items, then the
  Bem Sex Role Inventory) was given only to the Wave III couples sub-sample (respondents recruited with a romantic
  partner; "Administer this section if CP $ 1 or COUPLE = 1"), so this is young adults in relationships. Item:
  "How often is each of the following statements true of you?" H3BM20 "I am jealous.", 1 (never or almost never true) to 7 (always or almost always true). Share at 5+
  ("often true" or more). Weight GSWGT3_2 (DS0021).
- Chinese Health and Family Life Survey (CHFLS) 1999-2000, adults 20-64 with a current partner: A46 "Have you ever
  felt insecure, 'swallowing vinegar', or even jealous about your partner?" (self-report) and A47 "Has your partner
  ever felt ... jealous about you?" Share answering often or sometimes. The partner item is shown by the sex of the
  jealous person: men's A47 answers describe their wives, women's describe their husbands. Weight weight0x.

Chart 2 (jealousy_by_age_income): the Pew item by age group and by family income, men vs women.

Bars: weighted shares; whiskers: 90% Wilson intervals on the Kish effective sample size.
Writes jealousy_results.csv and the two charts to ~/Desktop/Recent Projects/Substack Notes/ (watermarked) and
Unwatermarked graphs/.
Run: uv run --with matplotlib,pillow,fonttools,pandas,numpy,pyreadstat python notebooks/jealousy/jealousy_by_gender.py
```

## Results

### `jealousy_results.csv`

| chart | panel | label | sex | n | share | lo90 | hi90 |
|---|---|---|---|---|---|---|---|
| 1 |  | Felt jealous over partner's social media US adults, Pew 2019 | Men | 1075 | 0.170 | 0.144 | 0.199 |
| 2 | A  By age | 18-29 | Men | 122 | 0.259 | 0.176 | 0.364 |
| 2 | A  By age | 30-49 | Men | 400 | 0.205 | 0.161 | 0.256 |
| 2 | A  By age | 50-64 | Men | 339 | 0.148 | 0.107 | 0.201 |
| 2 | A  By age | 65+ | Men | 214 | 0.023 | 0.009 | 0.058 |
| 2 | B  By family income | Under $30k | Men | 114 | 0.366 | 0.270 | 0.473 |
| 2 | B  By family income | $30-75k | Men | 343 | 0.177 | 0.135 | 0.229 |
| 2 | B  By family income | $75k+ | Men | 599 | 0.098 | 0.072 | 0.132 |
| 1 |  | Felt jealous over partner's social media US adults, Pew 2019 | Women | 1103 | 0.294 | 0.264 | 0.327 |
| 2 | A  By age | 18-29 | Women | 272 | 0.391 | 0.321 | 0.467 |
| 2 | A  By age | 30-49 | Women | 503 | 0.317 | 0.272 | 0.366 |
| 2 | A  By age | 50-64 | Women | 239 | 0.238 | 0.183 | 0.303 |
| 2 | A  By age | 65+ | Women | 88 | 0.060 | 0.026 | 0.130 |
| 2 | B  By family income | Under $30k | Women | 249 | 0.443 | 0.372 | 0.515 |
| 2 | B  By family income | $30-75k | Women | 402 | 0.283 | 0.234 | 0.338 |
| 2 | B  By family income | $75k+ | Women | 424 | 0.186 | 0.148 | 0.231 |
| 1 |  | "I am jealous": often true or more US young adults, Add Health 2001-02 | Men | 503 | 0.243 | 0.209 | 0.280 |
| 1 |  | "I am jealous": often true or more US young adults, Add Health 2001-02 | Women | 802 | 0.297 | 0.268 | 0.329 |
| 1 |  | Jealous of partner, often or sometimes (self) China, CHFLS 1999-2000 | Men | 1678 | 0.116 | 0.091 | 0.146 |
| 1 |  | Jealous, often or sometimes (as their spouse tells it) China, CHFLS 1999-2000 | Women | 1678 | 0.211 | 0.178 | 0.249 |
| 1 |  | Jealous of partner, often or sometimes (self) China, CHFLS 1999-2000 | Women | 1683 | 0.137 | 0.110 | 0.168 |
| 1 |  | Jealous, often or sometimes (as their spouse tells it) China, CHFLS 1999-2000 | Men | 1683 | 0.150 | 0.122 | 0.183 |

## Notes and caveats

# Caveats: jealousy by gender

- **Three different items, not one scale.** Pew asks about jealousy or insecurity triggered by a partner's social
  media use; Add Health asks a general personality item ("I am jealous", 1-7) with no partner in view; CHFLS asks
  whether the respondent has ever felt jealous or insecure about their partner. Compare men with women within a
  row, not rows with each other.
- **Pew covers only part of the population.** The item was asked of partnered adults whose partner uses social
  media (about 2,200 people). The age and income gradients may partly reflect how much partners use social media,
  not jealousy in general. Women 65+ (n=88) are a small group.
- **Add Health is young adults in couples, not a random subsample.** The Bem Sex Role Inventory section was given
  only to the Wave III couples sub-sample (respondents recruited along with a romantic partner), 1,305 of 4,882 in
  the public-use file, ages roughly 18-26 in 2001-02. Some respondents' partners are themselves in the data, so
  men's and women's answers are not fully independent. The cutoff (5+ = "often true" or more) is a
  choice; at the top box alone (7) the gap is 6% vs 8% and not statistically clear.
- **CHFLS "as their spouse tells it" is a proxy report.** Men's answers about their wives and women's answers about
  their husbands come from different couples (one respondent per household), so the row compares wives as
  described by husbands with husbands as described by wives. A spouse who cheated may notice or remember jealousy
  more. CHFLS is China in 1999-2000.
- **Self-reports.** People may differ by sex in their willingness to admit jealousy. The CHFLS spouse-report row is
  the one check against that, and it points the same way.
- **No controls.** These are raw weighted shares by sex. Earlier checks showed that education effects in both Pew
  and CHFLS disappear once age, income and urban residence are controlled; the sex gap was not tested with
  controls here.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `jealousy_by_gender.py`

```python
"""Jealousy by gender: every jealousy item in our survey data, men vs women.

Chart 1 (jealousy_by_gender): one row per measure, men vs women.
- Pew Research Center American Trends Panel Wave 56 (Oct 2019), adults with a spouse or partner who uses social
  media: SNSFEEL_W56, "Have you ever felt jealous or unsure about your relationship because of the way your current
  spouse or partner interacts with other people on social media?" Share answering yes. Weight WEIGHT_W56.
- Add Health Wave III (2001-02, ages about 18-26), public-use file. Section 20 (relationship items, then the
  Bem Sex Role Inventory) was given only to the Wave III couples sub-sample (respondents recruited with a romantic
  partner; "Administer this section if CP $ 1 or COUPLE = 1"), so this is young adults in relationships. Item:
  "How often is each of the following statements true of you?" H3BM20 "I am jealous.", 1 (never or almost never true) to 7 (always or almost always true). Share at 5+
  ("often true" or more). Weight GSWGT3_2 (DS0021).
- Chinese Health and Family Life Survey (CHFLS) 1999-2000, adults 20-64 with a current partner: A46 "Have you ever
  felt insecure, 'swallowing vinegar', or even jealous about your partner?" (self-report) and A47 "Has your partner
  ever felt ... jealous about you?" Share answering often or sometimes. The partner item is shown by the sex of the
  jealous person: men's A47 answers describe their wives, women's describe their husbands. Weight weight0x.

Chart 2 (jealousy_by_age_income): the Pew item by age group and by family income, men vs women.

Bars: weighted shares; whiskers: 90% Wilson intervals on the Kish effective sample size.
Writes jealousy_results.csv and the two charts to ~/Desktop/Recent Projects/Substack Notes/ (watermarked) and
Unwatermarked graphs/.
Run: uv run --with matplotlib,pillow,fonttools,pandas,numpy,pyreadstat python notebooks/jealousy/jealousy_by_gender.py
"""
import os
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
MEN, WOMEN = pb.NAVY, pb.RED


def wprop(x, w, z=1.645):
    x, w = np.asarray(x, float), np.asarray(w, float)
    p = np.average(x, weights=w)
    n = w.sum() ** 2 / (w ** 2).sum()
    c = (p + z * z / (2 * n)) / (1 + z * z / n)
    hw = z * np.sqrt(p * (1 - p) / n + z * z / (4 * n * n)) / (1 + z * z / n)
    return p, max(c - hw, 0), min(c + hw, 1)


rows = []


def add(chart, panel, label, sex, y, w):
    p, lo, hi = wprop(y, w)
    rows.append(dict(chart=chart, panel=panel, label=label, sex=sex, n=len(y), share=p, lo90=lo, hi90=hi))


# ---------------- Pew W56 ----------------
pw, _ = pyreadstat.read_sav(str(DATA / "pew" / "atp" / "W056_2019-10_dating" / "W56_Oct19" / "ATP W56.sav"),
                            apply_value_formats=True)
pw = pw[pw.SNSFEEL_W56.astype(str).str.startswith(("Yes", "No")) & pw.F_SEX.astype(str).isin(["Male", "Female"])]
pw = pw.assign(y=pw.SNSFEEL_W56.astype(str).str.startswith("Yes").astype(int), sex=pw.F_SEX.astype(str))
PEW = "Felt jealous over partner's social media\nUS adults, Pew 2019"
for s, lab in [("Male", "Men"), ("Female", "Women")]:
    d = pw[pw.sex == s]
    add(1, "", PEW, lab, d.y, d.WEIGHT_W56)
    for col, panel, order in [("F_AGECAT", "A  By age", ["18-29", "30-49", "50-64", "65+"]),
                              ("F_INCOME_RECODE", "B  By family income", ["<$30,000", "$30-$74,999", "$75,000+"])]:
        for lvl in order:
            e = d[d[col].astype(str) == lvl]
            add(2, panel, lvl.replace("$30-$74,999", "$30-75k").replace("<$30,000", "Under $30k")
                .replace("$75,000+", "$75k+"), lab, e.y, e.WEIGHT_W56)

# ---------------- Add Health W3 ----------------
AH = DATA / "Add Health - ICPSR_21600"
a, _ = pyreadstat.read_dta(str(AH / "DS0008" / "21600-0008-Data.dta"), usecols=["AID", "H3BM20", "BIO_SEX3"])
wt, _ = pyreadstat.read_dta(str(AH / "DS0021" / "21600-0021-Data.dta"), usecols=["AID", "GSWGT3_2"])
a = a[a.H3BM20 <= 7].merge(wt, on="AID", how="left")
a["GSWGT3_2"] = a.GSWGT3_2.fillna(a.GSWGT3_2.median())
for s, lab in [(1, "Men"), (2, "Women")]:
    d = a[a.BIO_SEX3 == s]
    add(1, "", "\"I am jealous\": often true or more\nUS young adults, Add Health 2001-02", lab, d.H3BM20 >= 5,
        d.GSWGT3_2)

# ---------------- CHFLS ----------------
c, _ = pyreadstat.read_dta(str(DATA / "CHFLS" / "data" / "chfls1.dta"))
c = c[c.a46.isin([1, 2, 3, 4]) & c.a47.isin([1, 2, 3, 4])]
for s, lab, other in [(1, "Men", "Women"), (2, "Women", "Men")]:
    d = c[c.zj05 == s]
    add(1, "", "Jealous of partner, often or sometimes (self)\nChina, CHFLS 1999-2000", lab, d.a46.isin([1, 2]),
        d.weight0x)
    # A47 answered by this sex describes the other sex's jealousy
    add(1, "", "Jealous, often or sometimes (as their spouse tells it)\nChina, CHFLS 1999-2000", other,
        d.a47.isin([1, 2]), d.weight0x)

res = pd.DataFrame(rows)
res.to_csv(HERE / "jealousy_results.csv", index=False, float_format="%.4f")
print(res.round(3).to_string(index=False))


def bars(ax, d, labels, value_x):
    """Grouped horizontal bars, men above women, per label."""
    for i, lab in enumerate(labels):
        y0 = len(labels) - 1 - i
        for off, sex, col in [(0.19, "Men", MEN), (-0.19, "Women", WOMEN)]:
            r = d[(d.label == lab) & (d.sex == sex)].iloc[0]
            ax.barh(y0 + off, r.share * 100, height=0.34, color=col, zorder=2)
            ax.errorbar(r.share * 100, y0 + off, xerr=[[(r.share - r.lo90) * 100], [(r.hi90 - r.share) * 100]],
                        fmt="none", ecolor=pb.INK2, elinewidth=0.9, zorder=3)
            ax.text(value_x, y0 + off, f"{r.share * 100:.0f}%", va="center", ha="right", fontsize=9.5,
                    fontweight=700, color=pb.INK)
            ax.text(value_x + 1.5, y0 + off, f"n={r.n:,}", va="center", ha="left", fontsize=7.5, color=pb.MUTED)
    ax.set_yticks(range(len(labels))[::-1])
    ax.tick_params(axis="y", length=0)
    ax.grid(axis="y", visible=False)


def save(fig, name):
    raw = NOTES / "Unwatermarked graphs" / f"{name}.png"
    raw.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(raw, dpi=200, facecolor=pb.SURFACE)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(raw),
                    str(NOTES / f"{name}_wm.png")], check=True, env=os.environ)
    print("wrote", name)


pb.apply()

# ---------------- Chart 1 ----------------
d1 = res[res.chart == 1]
labels = list(dict.fromkeys(d1.label))
fig, ax = plt.subplots(figsize=(9, 6.6))
fig.subplots_adjust(left=0.40, right=0.96, top=0.76, bottom=0.17)
bars(ax, d1, labels, 44)
ax.set_yticklabels(labels, fontsize=9.3, linespacing=1.35)
for t in ax.get_yticklabels():
    t.set_color(pb.INK)
ax.set_xlim(0, 53)
ax.set_xticks([0, 10, 20, 30, 40])
ax.set_xticklabels(["0%", "10%", "20%", "30%", "40%"])
top = len(labels) - 1
m1 = d1[(d1.label == labels[0]) & (d1.sex == "Men")].iloc[0]
ax.text(0.8, top + 0.19, "Men", va="center", fontsize=9, fontweight=700, color="white", zorder=4)
w1 = d1[(d1.label == labels[0]) & (d1.sex == "Women")].iloc[0]
ax.text(0.8, top - 0.19, "Women", va="center", fontsize=9, fontweight=700, color="white", zorder=4)
pm, pf = m1.share * 100, w1.share * 100
fig.text(0.03, 0.955, "Women report more jealousy than men, in every survey we have", fontsize=15.5,
         fontweight=700, color=pb.INK, va="top")
fig.text(0.03, 0.895,
         f"Share reporting jealousy, men vs women. The biggest gap is in the US: {pf:.0f}% of women vs {pm:.0f}% of "
         "men\nhave felt jealous over how their partner acts on social media. In China, wives are more jealous "
         "than\nhusbands both by their own account and by their spouse's.",
         fontsize=10, color=pb.INK2, va="top", linespacing=1.45)
fig.text(0.03, 0.025,
         "Sources: Pew Research Center ATP Wave 56 (Oct 2019, partnered adults whose partner uses social media); Add "
         "Health Wave III public-use\nfile (couples sub-sample, 1-7 personality item); Chinese Health and Family "
         "Life Survey 1999-2000 (partnered adults 20-64).\nThe items differ, so compare men with women within a row, "
         "not rows with each other. Weighted; whiskers are 90% intervals.",
         fontsize=7.6, color=pb.MUTED, va="bottom", linespacing=1.5)
save(fig, "jealousy_by_gender")
plt.close(fig)

# ---------------- Chart 2 ----------------
d2 = res[res.chart == 2]
fig, axes = plt.subplots(1, 2, figsize=(10, 5.6), sharex=True)
fig.subplots_adjust(left=0.12, right=0.97, top=0.72, bottom=0.17, wspace=0.3)
for ax, (panel, d) in zip(axes, d2.groupby("panel", sort=True)):
    labs = list(dict.fromkeys(d.label))
    bars(ax, d, labs, 60)
    ax.set_yticklabels(labs, fontsize=9.5)
    ax.set_title(panel, loc="left", fontsize=11.5, fontweight=700, color=pb.INK, pad=10)
    ax.set_xlim(0, 72)
    ax.set_xticks([0, 20, 40])
    ax.set_xticklabels(["0%", "20%", "40%"])
a0 = d2[d2.panel.str.startswith("A") & (d2.label == "18-29")]
for sex, off in [("Men", 0.19), ("Women", -0.19)]:
    r = a0[a0.sex == sex].iloc[0]
    axes[0].text(1, 3 + off, sex, va="center", fontsize=9, fontweight=700, color="white", zorder=4)
young = a0.set_index("sex").share * 100
fig.text(0.03, 0.955, "The gender gap in jealousy shows up at every age and income", fontsize=15.5, fontweight=700,
         color=pb.INK, va="top")
fig.text(0.03, 0.885,
         "Share of US adults who have felt jealous or unsure because of how their partner interacts with others on "
         f"social media.\nJealousy falls with age and income for both sexes; young women are highest ({young.Women:.0f}%"
         f" vs {young.Men:.0f}% of young men).",
         fontsize=10, color=pb.INK2, va="top", linespacing=1.45)
fig.text(0.03, 0.025,
         "Source: Pew Research Center American Trends Panel Wave 56 (Oct 2019), adults with a spouse or partner who "
         "uses social media, weighted.\nWhiskers are 90% intervals. Women 65+ are a small group (n=88).",
         fontsize=7.6, color=pb.MUTED, va="bottom", linespacing=1.5)
save(fig, "jealousy_by_age_income")
```
