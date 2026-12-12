# Non-monogamy among high-body-count men: HCMST 2020 and Aella's Big Kink Survey

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-12.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/cnm-body-count/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `cnm_charts.py`

```text
Who is in a non-monogamous relationship, and how much of the high-body-count tail they make up.

Method
------
Data 1: How Couples Meet and Stay Together (HCMST) 2017-2022, v2.2 (Rosenfeld, Thomas & Hausen; Stanford),
wave 3 (2020 interview). Ipsos KnowledgePanel probability sample of US adults. Estimates use the wave-3 combined
weight (w3_combo_weight). Sample: men in a man-woman couple (w3_ppgender == 1, w3_same_sex_couple == 0) who
answered both exclusivity items:
  w3_monogamy   "Do YOU expect to have sex only with [partner]?"
  w3_p_monogamy "Do you expect [partner] to have sexual activity only with you?"
Classification:
  mutual (open both ways): no to both, i.e. neither partner is expected to be exclusive. This is the stricter
      consensual non-monogamy (CNM) measure.
  one-sided: no to exactly one. Mostly "I won't be exclusive, but she will" (13 of 15 men), which can be cheating
      or an unequal arrangement; the survey cannot tell consent apart.
Lifetime sexual partners = w3_past_partners_gender_1 + w3_past_partners_gender_2 (female + male partners; missing
only if both are missing). The top decile of men on lifetime partners, by weighted quantile, starts at 30.
Education: BA or higher (w3_ppeducat == 4) vs. less. Age: w3_ppage at the 2020 interview.
Whiskers in chart 2 panel B are 90% bootstrap intervals for the total (mutual + one-sided) share, from 2,000
resamples of respondents, with weights carried along.

Data 2: Aella's Big Kink Survey, public stratified subsample (15,511 rows of ~980k; ages 14-32 in this file).
Respondents under 18 are dropped. "Preferred relationship style" was released with Middle and Poly merged into
"Not monogamous". The survey has no direct libido item; "How horny have you been in the last 24 hours?" (four
levels) is the libido proxy. Biological sex is biomale. Unweighted (an opt-in internet sample).

Purpose: a reader argued that CNM people make up a disproportionate share of high-libido, high-body-count men.
This checks that against a probability sample (HCMST) and against Aella's survey for the libido link.

Writes ~/Desktop/Recent Projects/Substack Notes/cnm_who_wm.png and cnm_body_count_wm.png, the unwatermarked
originals under Unwatermarked graphs/, and cnm_results.csv next to this script.

Run: uv run --with matplotlib,pillow,fonttools,pandas,pyarrow python notebooks/cnm/cnm_charts.py
```

## Results

### `cnm_results.csv`

| panel | group | n | n_cnm | mutual | one | pref_nonmono |
|---|---|---|---|---|---|---|
| education | No BA | 344.000 | 20.000 | 2.900 | 4.590 |  |
| education | BA or higher | 315.000 | 9.000 | 2.080 | 0.780 |  |
| age | 18–34 | 54.000 | 2.000 | 1.120 | 5.270 |  |
| age | 35–49 | 137.000 | 9.000 | 5.980 | 3.760 |  |
| age | 50–64 | 244.000 | 11.000 | 2.030 | 2.910 |  |
| age | 65+ | 224.000 | 7.000 | 0.210 | 0.690 |  |
| partners | 0–2 | 214.000 | 5.000 | 1.300 | 2.770 |  |
| partners | 3–9 | 231.000 | 9.000 | 1.230 | 3.410 |  |
| partners | 10–29 | 122.000 | 6.000 | 4.070 | 0.060 |  |
| partners | 30+ | 66.000 | 9.000 | 9.770 | 7.870 |  |
| top_decile | Top 10% (30+ partners) | 66.000 | 9.000 | 9.770 | 7.870 |  |
| top_decile | Other 90% | 567.000 | 20.000 | 1.810 | 2.520 |  |
| aella_horny | men: Not horny at all | 104.000 |  |  |  | 20.190 |
| aella_horny | women: Not horny at all | 95.000 |  |  |  | 23.160 |
| aella_horny | men: A little horny | 248.000 |  |  |  | 18.950 |
| aella_horny | women: A little horny | 228.000 |  |  |  | 18.420 |
| aella_horny | men: Moderately horny | 492.000 |  |  |  | 29.670 |
| aella_horny | women: Moderately horny | 298.000 |  |  |  | 21.140 |
| aella_horny | men: Real horny | 397.000 |  |  |  | 35.010 |
| aella_horny | women: Real horny | 240.000 |  |  |  | 21.250 |

## Notes and caveats

# Caveats: non-monogamy and body count

- **Expectations, not agreements.** HCMST asks whether each partner is *expected* to have sex only with the other.
  "Open both ways" is the closest thing to consensual non-monogamy (CNM), but it doesn't record consent. One-sided
  answers (mostly "I won't be exclusive, she will") can be cheating or an unequal arrangement.
- **Current, not lifetime.** HCMST measures the current relationship of partnered people only. Other surveys find
  "ever engaged in CNM" about five times the "currently" rate: one-fifth ever vs. 2.4% currently in Canada
  (Fairbrother, Hart & Fairbrother 2019), and about 21% of US singles ever (Haupert et al. 2017). Singles with high
  partner counts aren't in this sample.
- **Small cells.** About 660 men in man–woman couples, 29 of whom give a non-exclusive answer. The top-decile bar
  rests on 66 men (9 non-exclusive). The education panel has 9 non-exclusive BA+ men. Read the bars as directions,
  with wide intervals.
- **Direction of causation.** An open relationship adds partners mechanically, so a higher CNM share among
  high-count men doesn't show that high-libido men select into CNM.
- **Aella's survey (panel C)** is an opt-in internet sample of people interested in a kink survey. Its public file
  covers ages 14–32 (under-18s dropped here) and merges "middle" with "poly" preferences. "Horny in the last 24
  hours" is a state measure, used as a proxy because there is no trait-libido item.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `cnm_charts.py`

```python
"""Who is in a non-monogamous relationship, and how much of the high-body-count tail they make up.

Method
------
Data 1: How Couples Meet and Stay Together (HCMST) 2017-2022, v2.2 (Rosenfeld, Thomas & Hausen; Stanford),
wave 3 (2020 interview). Ipsos KnowledgePanel probability sample of US adults. Estimates use the wave-3 combined
weight (w3_combo_weight). Sample: men in a man-woman couple (w3_ppgender == 1, w3_same_sex_couple == 0) who
answered both exclusivity items:
  w3_monogamy   "Do YOU expect to have sex only with [partner]?"
  w3_p_monogamy "Do you expect [partner] to have sexual activity only with you?"
Classification:
  mutual (open both ways): no to both, i.e. neither partner is expected to be exclusive. This is the stricter
      consensual non-monogamy (CNM) measure.
  one-sided: no to exactly one. Mostly "I won't be exclusive, but she will" (13 of 15 men), which can be cheating
      or an unequal arrangement; the survey cannot tell consent apart.
Lifetime sexual partners = w3_past_partners_gender_1 + w3_past_partners_gender_2 (female + male partners; missing
only if both are missing). The top decile of men on lifetime partners, by weighted quantile, starts at 30.
Education: BA or higher (w3_ppeducat == 4) vs. less. Age: w3_ppage at the 2020 interview.
Whiskers in chart 2 panel B are 90% bootstrap intervals for the total (mutual + one-sided) share, from 2,000
resamples of respondents, with weights carried along.

Data 2: Aella's Big Kink Survey, public stratified subsample (15,511 rows of ~980k; ages 14-32 in this file).
Respondents under 18 are dropped. "Preferred relationship style" was released with Middle and Poly merged into
"Not monogamous". The survey has no direct libido item; "How horny have you been in the last 24 hours?" (four
levels) is the libido proxy. Biological sex is biomale. Unweighted (an opt-in internet sample).

Purpose: a reader argued that CNM people make up a disproportionate share of high-libido, high-body-count men.
This checks that against a probability sample (HCMST) and against Aella's survey for the libido link.

Writes ~/Desktop/Recent Projects/Substack Notes/cnm_who_wm.png and cnm_body_count_wm.png, the unwatermarked
originals under Unwatermarked graphs/, and cnm_results.csv next to this script.

Run: uv run --with matplotlib,pillow,fonttools,pandas,pyarrow python notebooks/cnm/cnm_charts.py
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
DATA = HERE.parent / "us_public_data"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
W = "w3_combo_weight"
ONE_SIDED = "#b9b7b0"
rng = np.random.default_rng(20261213)

# ---------------------------------------------------------------- HCMST
h = pd.read_stata(DATA / "hcmst" / "hcmst_2017_2022_v2.2.dta", convert_categoricals=False)
h = h[(h.w3_ppgender == 1) & (h.w3_same_sex_couple == 0)
      & h.w3_monogamy.notna() & h.w3_p_monogamy.notna()].copy()
a, b = h.w3_past_partners_gender_1, h.w3_past_partners_gender_2
h["np"] = a.fillna(0) + b.fillna(0)
h.loc[a.isna() & b.isna(), "np"] = np.nan
h["mutual"] = ((h.w3_monogamy == 0) & (h.w3_p_monogamy == 0)).astype(float)
h["one"] = ((h.w3_monogamy == 0) ^ (h.w3_p_monogamy == 0)).astype(float)
h["any"] = h.mutual + h.one


def shares(g):
    w = g[W]
    return pd.Series({"n": len(g), "n_cnm": int(g["any"].sum()),
                      "mutual": np.average(g.mutual, weights=w) * 100,
                      "one": np.average(g.one, weights=w) * 100})


def boot_any(g, reps=2000):
    v, w = g["any"].to_numpy(), g[W].to_numpy()
    idx = rng.integers(0, len(g), (reps, len(g)))
    return np.percentile((v[idx] * w[idx]).sum(1) / w[idx].sum(1) * 100, [5, 95])


rows = []
edu = h.groupby(np.where(h.w3_ppeducat == 4, "BA or higher", "No BA")).apply(shares).loc[["No BA", "BA or higher"]]
age = h.groupby(pd.cut(h.w3_ppage, [17, 34, 49, 64, 120], labels=["18–34", "35–49", "50–64", "65+"]),
                observed=True).apply(shares)
hp = h[h.np.notna()]
s = hp.sort_values("np")
cw = s[W].cumsum() / s[W].sum()
P90 = s.np[cw >= 0.9].iloc[0]
bins = pd.cut(hp.np, [-1, 2, 9, 29, 10_000], labels=["0–2", "3–9", "10–29", "30+"])
bc = hp.groupby(bins, observed=True).apply(shares)
top = hp.np >= P90
td = pd.DataFrame({"Top 10%\n(30+ partners)": shares(hp[top]), "Other 90%": shares(hp[~top])}).T
ci = {"Top 10%\n(30+ partners)": boot_any(hp[top]), "Other 90%": boot_any(hp[~top])}

# ---------------------------------------------------------------- Aella BKS
k = pd.read_parquet(DATA / "Aella kink survey" / "BKSPublic.parquet")
R = "Personally, your preferred relationship style is: (4jib23m)"
HZ = "How horny have you been in the last 24 hours? (2hyrmvh)"
LEV = ["Not horny at all", "A little horny", "Moderately horny", "Real horny"]
k = k[k[R].isin(["Monogamous", "Not monogamous"]) & k[HZ].isin(LEV) & (k.age != "14-17")].copy()
k["nm"] = (k[R] == "Not monogamous") * 100.0
ak = k.groupby(["biomale", HZ]).nm.agg(["mean", "size"]).unstack(0)

for name, df in [("education", edu), ("age", age), ("partners", bc), ("top_decile", td)]:
    for lab, r in df.iterrows():
        rows.append(dict(panel=name, group=str(lab).replace("\n", " "), **r.to_dict()))
for lev in LEV:
    for sx, nm in [(1.0, "men"), (0.0, "women")]:
        rows.append(dict(panel="aella_horny", group=f"{nm}: {lev}", n=ak[("size", sx)][lev],
                         pref_nonmono=ak[("mean", sx)][lev]))
pd.DataFrame(rows).round(2).to_csv(HERE / "cnm_results.csv", index=False)

# ---------------------------------------------------------------- charts
pb.apply()


def stacked(ax, df, xlabels, mutual_col, one_col, top_note=True):
    x = np.arange(len(df))
    ax.bar(x, df.mutual, color=mutual_col, width=0.66)
    ax.bar(x, df.one, bottom=df.mutual, color=one_col, width=0.66)
    if top_note:
        for i, (_, r) in enumerate(df.iterrows()):
            ax.text(i, r.mutual + r.one + 0.35, f"{r.mutual + r.one:.1f}%", ha="center", va="bottom",
                    fontsize=10.5, fontweight=700, color=pb.INK)
            ax.text(i, -0.25, f"n={int(r.n)}", ha="center", va="top", fontsize=8.5, color=pb.MUTED)
    ax.set_xticks(x, xlabels)
    ax.tick_params(axis="x", length=0, pad=16)
    ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")


def head(fig, title, sub):
    fig.text(0.04, 0.945, title, fontsize=17, fontweight=700, color=pb.INK)
    fig.text(0.04, 0.903, sub, fontsize=11, color=pb.INK2, va="top", linespacing=1.4)


def legend(ax, x, y, c1, c2):
    for i, (c, t) in enumerate([(c1, "Open both ways"), (c2, "One-sided (mostly “me not, her yes”)")]):
        ax.add_patch(plt.Rectangle((x, y - i * 0.075), 0.03, 0.045, color=c, transform=ax.transAxes, clip_on=False))
        ax.text(x + 0.045, y - i * 0.075 + 0.022, t, transform=ax.transAxes, fontsize=9.5, color=pb.INK2, va="center")


def save(fig, stem):
    out = NOTES / "Unwatermarked graphs" / f"{stem}.png"
    wm = NOTES / f"{stem}_wm.png"
    fig.savefig(out, dpi=200, facecolor=pb.SURFACE)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)],
                   check=True)
    print("wrote", wm)


# Chart 1: who
fig, axs = plt.subplots(1, 3, figsize=(15, 6.4), gridspec_kw=dict(width_ratios=[2, 4, 4.6], wspace=0.28))
fig.subplots_adjust(left=0.05, right=0.98, top=0.76, bottom=0.17)
head(fig, "Non-monogamy is rarest among degree-holders and peaks in mid-life",
     "Men in man–woman couples, HCMST 2020 (A, B): share not expecting sexual exclusivity in their relationship.\n"
     "Aella's Big Kink Survey, adults 18–32 (C): share preferring a non-monogamous relationship style.")
ax = axs[0]
stacked(ax, edu, ["No BA", "BA+"], pb.NAVY, ONE_SIDED)
drop = 1 - edu["mutual"].add(edu["one"])["BA or higher"] / edu["mutual"].add(edu["one"])["No BA"]
ax.set_title("A  By education", loc="left", fontsize=12.5, fontweight=700, pad=12)
ax.text(0.68, 5.4, f"−{drop:.0%}", ha="center", fontsize=15, fontweight=700, color=pb.RED)
ax.set_ylim(0, 11)
ax = axs[1]
stacked(ax, age, list(age.index), pb.NAVY, ONE_SIDED)
ax.set_title("B  By age", loc="left", fontsize=12.5, fontweight=700, pad=12)
ax.set_ylim(0, 11)
legend(ax, 0.48, 0.93, pb.NAVY, ONE_SIDED)
ax = axs[2]
x = np.arange(len(LEV))
for off, sx, col, lab in [(-0.2, 1.0, pb.NAVY, "Men"), (0.2, 0.0, pb.GRAYS[0], "Women")]:
    v = ak[("mean", sx)][LEV]
    ax.bar(x + off, v, width=0.38, color=col)
    for xi, vi in zip(x + off, v):
        ax.text(xi, vi + 0.5, f"{vi:.0f}%", ha="center", va="bottom", fontsize=9.5, fontweight=700, color=pb.INK)
ax.set_xticks(x, ["Not at all", "A little", "Moderately", "Real horny"])
ax.tick_params(axis="x", length=0)
ax.set_xlabel("Horny in the last 24 hours (libido proxy)", fontsize=10, color=pb.INK2)
ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
ax.set_ylim(0, 42)
for i, (c, t) in enumerate([(pb.NAVY, "Men"), (pb.GRAYS[0], "Women")]):
    ax.add_patch(plt.Rectangle((0.03, 0.93 - i * 0.075), 0.03, 0.045, color=c, transform=ax.transAxes, clip_on=False))
    ax.text(0.075, 0.952 - i * 0.075, t, transform=ax.transAxes, fontsize=9.5, color=pb.INK2, va="center")
ax.set_title("C  Hornier men lean non-monogamous; women don't", loc="left", fontsize=12.5, fontweight=700, pad=12)
fig.text(0.04, 0.035,
         "Sources: HCMST 2017–2022 v2.2, wave 3 (Rosenfeld, Thomas & Hausen), weighted; Aella Big Kink Survey public "
         "subsample, unweighted opt-in sample; “not monogamous” merges middle and poly preferences.\n"
         "A and B: “open both ways” = neither partner expected to be exclusive; one-sided = only one is. Survey items "
         "ask about expectations, so one-sided answers can include planned cheating.",
         fontsize=8.5, color=pb.MUTED, va="bottom", linespacing=1.5)
save(fig, "cnm_who")

# Chart 2: body count
fig, axs = plt.subplots(1, 2, figsize=(13, 6.4), gridspec_kw=dict(width_ratios=[6, 2.6], wspace=0.22))
fig.subplots_adjust(left=0.06, right=0.97, top=0.76, bottom=0.2)
t_tot = td.mutual + td.one
head(fig, f"Men with 30+ partners are about {td.mutual.iloc[0] / td.mutual.iloc[1]:.0f}x as likely to be in an open relationship",
     "Men in man–woman couples, HCMST 2020: share not expecting sexual exclusivity, by lifetime sexual partners.\n"
     "Only about half of it is open both ways; the rest is one-sided, mostly men who expect only their partner to be exclusive.")
ax = axs[0]
stacked(ax, bc, list(bc.index), pb.NAVY, ONE_SIDED)
ax.set_xlabel("Lifetime sexual partners", fontsize=10.5, color=pb.INK2, labelpad=4)
ax.set_title("A  By lifetime partners", loc="left", fontsize=12.5, fontweight=700, pad=12)
ax.set_ylim(0, 20)
legend(ax, 0.03, 0.93, pb.NAVY, ONE_SIDED)
ax = axs[1]
xs = np.arange(2)
ax.bar(xs, td.mutual, color=[pb.RED, pb.GRAYS[1]], width=0.62)
ax.bar(xs, td.one, bottom=td.mutual, color=[pb.MUTE, ONE_SIDED], width=0.62)
for i, lab in enumerate(td.index):
    lo, hi = ci[lab]
    ax.plot([i + 0.38] * 2, [lo, hi], color=pb.INK2, lw=1.1)
    ax.text(i, t_tot.iloc[i] + 0.5, f"{t_tot.iloc[i]:.1f}%", ha="center", va="bottom", fontsize=11, fontweight=700,
            color=pb.INK)
    ax.text(i, td.mutual.iloc[i] / 2, f"{td.mutual.iloc[i]:.1f}%", ha="center", va="center", fontsize=9.5,
            fontweight=700, color="white")
    ax.text(i, -0.3, f"n={int(td.n.iloc[i])}", ha="center", va="top", fontsize=8.5, color=pb.MUTED)
ax.set_xticks(xs, list(td.index))
ax.tick_params(axis="x", length=0, pad=16)
ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
ax.set_ylim(0, 32)
ax.set_title("B  Top decile vs. the rest", loc="left", fontsize=12.5, fontweight=700, pad=12)
fig.text(0.04, 0.035,
         "Source: How Couples Meet and Stay Together 2017–2022 v2.2, wave 3 (2020), weighted. Partners = lifetime female "
         "plus male partners. Top decile cut (30+) is the weighted 90th percentile among these men.\n"
         "Whiskers: 90% bootstrap interval for the total. Inside labels: open both ways. Current arrangements only; "
         "“ever been non-monogamous” rates run about five times higher in other surveys.",
         fontsize=8.5, color=pb.MUTED, va="bottom", linespacing=1.5)
save(fig, "cnm_body_count")

print(edu.round(2), age.round(2), bc.round(2), td.round(2), ci, ak.round(1), sep="\n\n")
```
