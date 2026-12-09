# Who ever has a child: deep past, 1950s parents, today, and a 2065 projection (GSS + scenario model)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-09.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/who-reproduces/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `who_reproduces_data.py`

```text
Share of men and women who ever have a child: deep past, 1950s parents, today, and a 2065 projection.

Run:  uv run --with pandas,pyreadstat,pyarrow python notebooks/fertility/who_reproduces_data.py
Writes notebooks/fertility/who_reproduces.csv (one row per era x sex: share, low, high, kind).

Four eras, three kinds of evidence:

1. Deep past (illustrative, built from a DNA ratio, not measured). Karmin et al. (2015, Genome Research), as charted
   by Lyman Stone: the ratio of reproducing women to reproducing men, from mtDNA vs Y-chromosome effective population
   sizes, ran about 2-4:1 over most of the last 150,000 years, then spiked to ~12-17:1 about 5,000-7,000 years ago
   (a short Neolithic bottleneck tied to patrilineal clans). The bar pair uses 90% of women and 30% of men, a 3:1
   ratio inside that long-run range. Only the ratio comes from the DNA; the 90% level for women is an assumption,
   so the pair carries no interval. For comparison, Baumeister's 2007 APA address (citing Wilder, Mobasher & Hammer
   2004) gives 80% / 40%, a 2:1 ratio.

2. 1950s parents (measured). General Social Survey 1972-2024 cumulative file (gss7224_r2.dta): respondents born
   1925-1934 (the baby-boom parents), observed at ages 45-79. "Ever had a child" = CHILDS > 0 (children ever born,
   including from previous marriages). Weighted by WTSSPS. 95% intervals use Kish's effective sample size.

3. Today (measured). Same GSS definition, respondents born 1965-1979, observed at ages 45-59 (2010-2024 surveys),
   i.e. the most recent cohorts past their childbearing years. Men may under-report children they fathered (a known
   survey bias), so the male figure may be slightly low; it matches NSFG's ~20% childlessness for men in their 40s.

4. 2065 (projection, a scenario model, not data). People finishing childbearing around 2065 (born ~2015-2025).
   share with a child = M * p_married + (1 - M) * p_never_married, where M is the share ever married by ~45.
   - M: extrapolated from cohort ever-married curves (women: ~92% for the 1940 cohort, ~86% for 1960, ~80% for
     1980, ~72-76% projected for 1990, ~65-70% for 2000); the per-decade decline has risen from ~2 to ~6-8 points,
     and is continued at that pace. Men run a few points below women.
   - p_married / p_never_married: calibrated so the formula reproduces the GSS "today" figures (women: M 0.82,
     0.93 / 0.65 -> 0.88; men: M 0.78, 0.90 / 0.45 -> 0.80). These within-status rates are rough calibrations, not
     measured from data.
   - Scenario A ("marriage only"): M falls, within-status rates stay at today's values.
   - Scenario B ("rates slide too"): M falls further and within-status rates keep declining (the non-marital birth
     rate has fallen ~30% since 2007; later marriage trims married fertility).
   The bar is the midpoint of A and B, the whisker spans A to B. It is not a confidence interval.
```

### `who_reproduces_chart.py`

```text
Share of men and women who ever have a child: deep past, 1950s parents, today, and a 2065 projection.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/fertility/who_reproduces_chart.py
Data: notebooks/fertility/who_reproduces.csv, built by who_reproduces_data.py. That script's docstring is the full
  method; in short:
  - Deep past: illustrative 90% of women / 30% of men, a 3:1 ratio within the ~2-4:1 range of reproducing women to men
    that Karmin et al. (2015) infer from mtDNA vs Y-chromosome diversity over most of the last 150,000 years. Only the
    ratio comes from DNA; the 90% level is assumed. Not a headcount; no interval.
  - 1950s parents and today: General Social Survey 1972-2024, share with CHILDS > 0, weighted (WTSSPS); people born
    1925-34 (ages 45-79) and 1965-79 (ages 45-59). Whiskers are 95% intervals (Kish effective n).
  - 2065: a scenario model, not data: share = M * p_married + (1 - M) * p_never_married, with the ever-married share M
    extrapolated from cohort marriage curves and within-status rates calibrated to today's GSS figures. Bar = midpoint
    of a "marriage only" and a "rates slide too" scenario; whisker spans the two.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/:
  who_reproduces.png
```

## Results

### `who_reproduces.csv`

| era | sex | share | lo | hi | n | kind |
|---|---|---|---|---|---|---|
| deep past | men | 0.300 |  |  |  | DNA ratio, illustrative |
| deep past | women | 0.900 |  |  |  | DNA ratio, illustrative |
| 1950s parents | men | 0.895 | 0.881 | 0.910 | 2240.000 | GSS measured |
| 1950s parents | women | 0.916 | 0.905 | 0.928 | 2963.000 | GSS measured |
| today | men | 0.807 | 0.779 | 0.835 | 1353.000 | GSS measured |
| today | women | 0.867 | 0.845 | 0.890 | 1635.000 | GSS measured |
| 2065 | women | 0.719 | 0.648 | 0.790 |  | projection |
| 2065 | men | 0.601 | 0.535 | 0.666 |  | projection |

## Notes and caveats

# Caveats: who ever has a child

- **Deep past is illustrative.** Only the ratio comes from genetics: Karmin et al. (2015) estimate about 2–4
  reproducing women per reproducing man over most of the last 150,000 years, from female vs male effective
  population sizes (mtDNA vs Y-chromosome diversity). The chart's 90% / 30% (3:1) picks a level for women and
  applies a ratio inside that range; effective population size is not literally the share who reproduced.
  Baumeister (2007, citing Wilder, Mobasher & Hammer 2004) gives 80% / 40%, a 2:1 version of the same idea.
- **The Karmin et al. (2015) bottleneck** (up to ~17 reproducing women per man, ~5,000–7,000 years ago) is a
  short Neolithic episode tied to patrilineal clan competition, and is about lineage survival, so it is mentioned
  but not plotted.
- **Men under-report children** in surveys (children from short relationships they don't know about or don't
  report), so the GSS male shares may be a few points low.
- **GSS older cohorts are observed late in life.** People born 1925–34 are seen at 45–79; differential mortality
  (parents may live longer) could nudge their share up slightly.
- **2065 is a scenario model, not a forecast with a confidence interval.** It extrapolates the recent acceleration
  in the decline of ever-married shares (which could instead slow, if recent drops are mostly delay rather than
  forgoing marriage), and the parenthood rates among married and never-married people are calibrated to reproduce
  today's GSS figures, not measured separately. The whisker spans two scenarios, not sampling error.
- **The FT/Lyman Stone decomposition** suggests recent US fertility decline is mostly fewer couples (married or
  cohabiting), so partnering, not marriage alone, is the lever; the model uses marriage as the observable proxy.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `who_reproduces_data.py`

```python
"""Share of men and women who ever have a child: deep past, 1950s parents, today, and a 2065 projection.

Run:  uv run --with pandas,pyreadstat,pyarrow python notebooks/fertility/who_reproduces_data.py
Writes notebooks/fertility/who_reproduces.csv (one row per era x sex: share, low, high, kind).

Four eras, three kinds of evidence:

1. Deep past (illustrative, built from a DNA ratio, not measured). Karmin et al. (2015, Genome Research), as charted
   by Lyman Stone: the ratio of reproducing women to reproducing men, from mtDNA vs Y-chromosome effective population
   sizes, ran about 2-4:1 over most of the last 150,000 years, then spiked to ~12-17:1 about 5,000-7,000 years ago
   (a short Neolithic bottleneck tied to patrilineal clans). The bar pair uses 90% of women and 30% of men, a 3:1
   ratio inside that long-run range. Only the ratio comes from the DNA; the 90% level for women is an assumption,
   so the pair carries no interval. For comparison, Baumeister's 2007 APA address (citing Wilder, Mobasher & Hammer
   2004) gives 80% / 40%, a 2:1 ratio.

2. 1950s parents (measured). General Social Survey 1972-2024 cumulative file (gss7224_r2.dta): respondents born
   1925-1934 (the baby-boom parents), observed at ages 45-79. "Ever had a child" = CHILDS > 0 (children ever born,
   including from previous marriages). Weighted by WTSSPS. 95% intervals use Kish's effective sample size.

3. Today (measured). Same GSS definition, respondents born 1965-1979, observed at ages 45-59 (2010-2024 surveys),
   i.e. the most recent cohorts past their childbearing years. Men may under-report children they fathered (a known
   survey bias), so the male figure may be slightly low; it matches NSFG's ~20% childlessness for men in their 40s.

4. 2065 (projection, a scenario model, not data). People finishing childbearing around 2065 (born ~2015-2025).
   share with a child = M * p_married + (1 - M) * p_never_married, where M is the share ever married by ~45.
   - M: extrapolated from cohort ever-married curves (women: ~92% for the 1940 cohort, ~86% for 1960, ~80% for
     1980, ~72-76% projected for 1990, ~65-70% for 2000); the per-decade decline has risen from ~2 to ~6-8 points,
     and is continued at that pace. Men run a few points below women.
   - p_married / p_never_married: calibrated so the formula reproduces the GSS "today" figures (women: M 0.82,
     0.93 / 0.65 -> 0.88; men: M 0.78, 0.90 / 0.45 -> 0.80). These within-status rates are rough calibrations, not
     measured from data.
   - Scenario A ("marriage only"): M falls, within-status rates stay at today's values.
   - Scenario B ("rates slide too"): M falls further and within-status rates keep declining (the non-marital birth
     rate has fallen ~30% since 2007; later marriage trims married fertility).
   The bar is the midpoint of A and B, the whisker spans A to B. It is not a confidence interval.
"""
from pathlib import Path

import numpy as np
import pandas as pd
import pyreadstat

HERE = Path(__file__).resolve().parent
GSS = HERE.parent / "us_public_data" / "gss7224_r2.dta"

# 2065 scenario inputs: (M, p_married, p_never_married)
SCEN = {
    "women": {"A": (0.50, 0.93, 0.65), "B": (0.45, 0.89, 0.45)},
    "men": {"A": (0.48, 0.90, 0.45), "B": (0.42, 0.86, 0.30)},
}


def gss_share(d, lo, hi, amax):
    out = {}
    g = d[(d.cohort >= lo) & (d.cohort <= hi) & (d.age <= amax)]
    for code, sex in [(1, "men"), (2, "women")]:
        s = g[g.sex == code]
        w = s.wtssps
        p = np.average(s.kid, weights=w)
        neff = w.sum() ** 2 / (w ** 2).sum()
        se = np.sqrt(p * (1 - p) / neff)
        out[sex] = (p, p - 1.96 * se, p + 1.96 * se, len(s))
    return out


def main():
    d, _ = pyreadstat.read_dta(GSS, usecols=["year", "cohort", "age", "sex", "childs", "wtssps"],
                               encoding="latin1", apply_value_formats=False)
    d = d[(d.age >= 45) & d.childs.notna() & d.cohort.notna() & d.sex.isin([1, 2])].copy()
    d["kid"] = (d.childs > 0).astype(float)

    rows = []
    for sex, p in [("men", 0.30), ("women", 0.90)]:
        rows.append(dict(era="deep past", sex=sex, share=p, lo=np.nan, hi=np.nan, n=np.nan, kind="DNA ratio, illustrative"))
    for era, lo, hi, amax in [("1950s parents", 1925, 1934, 79), ("today", 1965, 1979, 59)]:
        for sex, (p, l, h, n) in gss_share(d, lo, hi, amax).items():
            rows.append(dict(era=era, sex=sex, share=p, lo=l, hi=h, n=n, kind="GSS measured"))
    for sex, sc in SCEN.items():
        a, b = [m * pm + (1 - m) * pn for m, pm, pn in (sc["A"], sc["B"])]
        rows.append(dict(era="2065", sex=sex, share=(a + b) / 2, lo=min(a, b), hi=max(a, b), n=np.nan,
                         kind="projection"))
    t = pd.DataFrame(rows)
    t.to_csv(HERE / "who_reproduces.csv", index=False)
    print(t.round(3).to_string(index=False))


if __name__ == "__main__":
    main()
```

### `who_reproduces_chart.py`

```python
"""Share of men and women who ever have a child: deep past, 1950s parents, today, and a 2065 projection.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/fertility/who_reproduces_chart.py
Data: notebooks/fertility/who_reproduces.csv, built by who_reproduces_data.py. That script's docstring is the full
  method; in short:
  - Deep past: illustrative 90% of women / 30% of men, a 3:1 ratio within the ~2-4:1 range of reproducing women to men
    that Karmin et al. (2015) infer from mtDNA vs Y-chromosome diversity over most of the last 150,000 years. Only the
    ratio comes from DNA; the 90% level is assumed. Not a headcount; no interval.
  - 1950s parents and today: General Social Survey 1972-2024, share with CHILDS > 0, weighted (WTSSPS); people born
    1925-34 (ages 45-79) and 1965-79 (ages 45-59). Whiskers are 95% intervals (Kish effective n).
  - 2065: a scenario model, not data: share = M * p_married + (1 - M) * p_never_married, with the ever-married share M
    extrapolated from cohort marriage curves and within-status rates calibrated to today's GSS figures. Bar = midpoint
    of a "marriage only" and a "rates slide too" scenario; whisker spans the two.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/:
  who_reproduces.png
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
NAME = "who_reproduces"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED = pb.INK, pb.INK2, pb.MUTED
ERAS = ["deep past", "1950s parents", "today", "2065"]
LABELS = ["Deep past\nfrom DNA ratios", "1950s parents\nborn 1925–34", "Today\nborn 1965–79", "2065\nprojection"]
COL = {"women": pb.NAVY, "men": pb.GRAYS[1]}
ESTIMATED = {"deep past", "2065"}


def main():
    d = pd.read_csv(HERE / "who_reproduces.csv").set_index(["era", "sex"])
    fig = plt.figure(figsize=(11, 7.4))
    ax = fig.add_axes([0.07, 0.22, 0.9, 0.6])
    x = np.arange(len(ERAS))
    w = 0.36
    for k, sex in enumerate(["women", "men"]):
        for i, era in enumerate(ERAS):
            r = d.loc[(era, sex)]
            xi = x[i] + (k - 0.5) * w
            y = r.share * 100
            est = era in ESTIMATED
            ax.bar(xi, y, width=w * 0.92, color=COL[sex], alpha=0.45 if est else 1, hatch="///" if est else None,
                   edgecolor=COL[sex], linewidth=0, zorder=2)
            top = y
            if not np.isnan(r.lo):
                ax.errorbar(xi, y, yerr=[[y - r.lo * 100], [r.hi * 100 - y]], fmt="none", ecolor=INK2, elinewidth=1,
                            capsize=0, zorder=3)
                top = r.hi * 100
            ax.text(xi, top + 1.5, f"{y:.0f}%", ha="center", va="bottom", fontsize=12, fontweight="bold", color=INK)
            if i == 0:
                ax.text(xi, 3, "Women" if sex == "women" else "Men", ha="center", va="bottom", fontsize=10.5,
                        fontweight="bold", color="white" if sex == "women" else INK)
    ax.set_xticks(x)
    ax.set_xticklabels(LABELS, fontsize=11)
    ax.set_xlim(-0.6, len(ERAS) - 0.4)
    ax.set_ylim(0, 105)
    ax.set_yticks(range(0, 101, 20))
    ax.set_yticklabels([f"{v}%" for v in range(0, 101, 20)])
    ax.grid(axis="x", visible=False)
    ax.set_ylabel("Share who ever have a child", color=INK2)

    fig.text(0.07, 0.94, "The 1950s, when nearly everyone had kids, were the exception", fontsize=20,
             fontweight="bold", ha="left")
    fig.text(0.07, 0.855, "Share of women and men who ever have a child. For most of history two to four times as many women "
             "as men reproduced.\nBaby-boom parents closed that gap; if marriage keeps declining at its recent pace, "
             "it reopens, with men falling faster.", fontsize=11.5, color=INK2, ha="left", linespacing=1.4)

    foot = (
        "Sources: Deep past: Karmin et al. (2015), mtDNA vs Y-chromosome diversity: about 2–4 reproducing women per reproducing "
        "man over most of the last 150,000 years (spiking to ~17 about\n5,000–7,000 years ago). Bars show an illustrative "
        "3:1 split, 90% vs 30%; only the ratio comes from DNA, the levels are assumed (Baumeister 2007 gives 80% vs 40%).\n1950s and today: General Social "
        "Survey 1972–2024, share with any children ever born, weighted, ages 45–79 (born 1925–34; n = 5,203) and 45–59 "
        "(born 1965–79; n = 2,988); whiskers 95% intervals.\n2065: scenario model, not data: the share ever married by 45 "
        "extrapolated from cohort marriage curves (~45–50%), times parenthood rates among married and never-married people\n"
        "calibrated to today's GSS; bar is the midpoint of a \"marriage decline only\" and a \"parenthood rates also fall\" "
        "scenario, whisker spans the two. Hatched bars are estimates, not measurements."
    )
    fig.text(0.07, 0.02, foot, fontsize=8.1, color=MUTED, ha="left", va="bottom", linespacing=1.45)

    orig = NOTES / "Unwatermarked graphs" / f"{NAME}.png"
    wm = NOTES / f"{NAME}_wm.png"
    orig.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(orig, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(orig), str(wm)], check=True)
    print("wrote", orig, "and", wm)


if __name__ == "__main__":
    main()
```
