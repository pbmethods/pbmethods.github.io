# Non-monogamy among high-body-count men: HCMST 2020 and Aella's Big Kink Survey

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-12.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

![chart 3](chart3.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/cnm-body-count/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `cnm_charts.py`

```text
Who is in a non-monogamous relationship, and how much of the high-body-count tail they make up.

Method
------
Data 1: How Couples Meet and Stay Together (HCMST) 2017-2022, v2.2 (Rosenfeld, Thomas & Hausen; Stanford),
wave 3 (2022 interview; wave 2 was 2020). Ipsos KnowledgePanel probability sample of US adults. Estimates use the wave-3 combined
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
Education: BA or higher (w3_ppeducat == 4) vs. less. Age: w3_ppage at the 2022 interview.
Whiskers in chart 2 panel B are 90% bootstrap intervals for the total (mutual + one-sided) share, from 2,000
resamples of respondents, with weights carried along.

Data 2: Aella's Big Kink Survey, public stratified subsample (15,511 rows of ~980k; ages 14-32 in this file).
Respondents under 18 are dropped. "Preferred relationship style" was released with Middle and Poly merged into
"Not monogamous". The survey has no direct libido item; "How horny have you been in the last 24 hours?" (four
levels) is the libido proxy. Biological sex is biomale. Unweighted (an opt-in internet sample).

Chart 3 (cnm_quality): three checks on how much of the non-exclusive group is consensual.
  A: HCMST wave 3, men and women in man-woman couples pooled (both exclusivity items answered): weighted share rating
     the relationship "excellent" (w3_rel_qual == 1 on a 5-point scale), by monogamous / open both ways / one-sided
     (either direction). 90% bootstrap intervals.
  B: HCMST prospective: respondents in man-woman couples at wave 2 (2020) who answered w2_p_monogamy ("Do you expect
     [partner] to have sexual activity only with you?"; wave 2 did not ask about the respondent's own exclusivity),
     followed into wave 3 (2022). Breakup = w3_relationship_end_combo in (divorce, separation/breakup); a partner's
     death is not a breakup. Weighted by w2_combo_weight, 90% bootstrap intervals.
  C: GSS 2000-2024, currently married men with no male partners since 18: XMARSEX ("a married person having sexual
     relations with someone other than the marriage partner" is always / almost always / sometimes / not wrong at all),
     for men with 2+ sex partners in the past 12 months (PARTNERS >= 2, a proxy for outside sex in the past year) vs.
     0-1. Weighted by WTSSPS (WTSSALL where missing). Men in open marriages should rarely call it "always wrong", so
     this bounds how much past-year outside sex is consensual.

Purpose: a reader argued that CNM people make up a disproportionate share of high-libido, high-body-count men.
This checks that against a probability sample (HCMST) and against Aella's survey for the libido link.

Writes ~/Desktop/Recent Projects/Substack Notes/cnm_who_wm.png, cnm_body_count_wm.png and cnm_quality_wm.png, the unwatermarked
originals under Unwatermarked graphs/, and cnm_results.csv plus cnm_quality_results.csv next to this script.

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

### `cnm_quality_results.csv`

| panel | group | share | lo | hi | n |
|---|---|---|---|---|---|
| A_rel_excellent | Monogamous | 52.010 | 49.170 | 54.780 | 1155 |
| A_rel_excellent | Open both ways | 9.090 | 0.650 | 22.410 | 20 |
| A_rel_excellent | One-sided | 14.020 | 2.330 | 28.740 | 28 |
| B_breakup_2020_2022 | Expects partner to be exclusive | 3.000 | 2.040 | 4.020 | 1115 |
| B_breakup_2020_2022 | Expects partner to have others | 31.820 | 12.990 | 52.820 | 24 |
| C_gss_xmarsex | 2+ partners in past year: Always wrong | 50.840 |  |  | 89 |
| C_gss_xmarsex | 2+ partners in past year: Almost always | 12.560 |  |  | 89 |
| C_gss_xmarsex | 2+ partners in past year: Sometimes | 30.260 |  |  | 89 |
| C_gss_xmarsex | 2+ partners in past year: Not wrong at all | 6.350 |  |  | 89 |
| C_gss_xmarsex | 0–1 partners in past year: Always wrong | 78.500 |  |  | 2922 |
| C_gss_xmarsex | 0–1 partners in past year: Almost always | 14.240 |  |  | 2922 |
| C_gss_xmarsex | 0–1 partners in past year: Sometimes | 5.810 |  |  | 2922 |
| C_gss_xmarsex | 0–1 partners in past year: Not wrong at all | 1.450 |  |  | 2922 |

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

## How much of the non-exclusive group is cheating? (triangulation)

None of these settles it on its own. Together they say HCMST's non-exclusive group, both bars, looks more like
troubled relationships and infidelity than like contented consensual non-monogamy.

1. **GSS behavior.** Among currently married men with 30+ lifetime female partners (the top decile in both GSS and
   HCMST), 9.0% had 2+ partners in the past year, against 2.0% of other married men. That figure covers cheaters and
   open marriages together. If HCMST's one-sided group (7.9% of top-decile men) were all cheaters, they would account
   for nearly all of that, leaving little room for the 9.8% "open both ways". So the one-sided group isn't all
   cheating, though expectations (HCMST) and past-year behavior (GSS) don't map one to one.
2. **GSS attitudes (chart 3, C).** Of married men with 2+ partners in the past year (n=89), 51% say extramarital sex
   is "always wrong" and only 6% "not wrong at all". Men in agreed open marriages should rarely say "always wrong",
   so most past-year outside sex by married men looks non-consensual.
3. **GSS ever-cheated.** 43% of ever-married men with 30+ partners report ever having sex outside the marriage (17%
   of other men). Ever-cheaters have been divorced or separated far more often: 59% vs. 33%. Allen & Atkins (2012,
   *Journal of Family Issues*, GSS 1991–2008) find more than half of those reporting extramarital sex eventually
   divorce.
4. **Women's mirror answers (HCMST).** 2.1% of men say "I won't be exclusive, she will"; 1.7% of women (different
   couples) say "I'm exclusive, he isn't." Much of men's one-sided non-exclusivity is therefore known to or suspected
   by the partner, which argues against reading the gray bars as mostly *secret* cheating. Known isn't the same as
   agreed to. Groups are 13 men and 7 women.
5. **Relationship quality (chart 3, A).** 52% of monogamous people in man–woman couples rate the relationship
   "excellent", against 9% of open-both-ways and 14% of one-sided. The two non-exclusive groups also look alike on
   online flirting with others and sex frequency with the partner.
6. **Breakups (chart 3, B).** 32% of people who in 2020 expected their partner to have other partners had broken up
   by 2022 (n=24), against 3% of everyone else. Wave 2 didn't ask about the respondent's own exclusivity, so this
   mixes consensual arrangements with suspected cheating.

## Literature: CNM vs. monogamy

- **Convenience samples find no satisfaction gap.** Anderson et al. (2025, *Journal of Sex Research*) meta-analyze
  35 studies (about 24,500 people) and find no difference in relationship or sexual satisfaction between monogamous
  and non-monogamous people. Swingers and polyamorists are marginally higher on sexual satisfaction, with no
  differences by agreement type. Conley et al. (2017, *Perspectives on Psychological Science*) find the same in a
  2,124-person online sample. These studies mostly recruit people who identify as CNM, often through CNM
  communities: people for whom the arrangement is working.
- **Probability samples find lower satisfaction.** Levine et al. (2018, *Archives of Sexual Behavior*, NSSHB 2012):
  4% open, 8% non-consensual non-monogamy, and both groups report lower relationship satisfaction than monogamous
  people. HCMST agrees. Fairbrother et al. (2019, Canada, n=2,003) find no difference, so the probability-sample
  evidence is mixed.
- **Breakups.** No longitudinal study comparing dissolution in CNM vs. monogamous couples turned up. Cross-sectional
  reviews report similar relationship longevity. Infidelity is the most commonly cited cause of divorce, and
  extramarital sex predicts later divorce (Allen & Atkins 2012), though it is partly a symptom of an already failing
  marriage.
- **The gap between the two kinds of sample is itself informative.** Survey questions about non-exclusivity in
  general-population samples catch self-identified CNM, tolerated affairs and failing relationships alike. Self-selected
  CNM samples catch only the first.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `cnm_charts.py`

```python
"""Who is in a non-monogamous relationship, and how much of the high-body-count tail they make up.

Method
------
Data 1: How Couples Meet and Stay Together (HCMST) 2017-2022, v2.2 (Rosenfeld, Thomas & Hausen; Stanford),
wave 3 (2022 interview; wave 2 was 2020). Ipsos KnowledgePanel probability sample of US adults. Estimates use the wave-3 combined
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
Education: BA or higher (w3_ppeducat == 4) vs. less. Age: w3_ppage at the 2022 interview.
Whiskers in chart 2 panel B are 90% bootstrap intervals for the total (mutual + one-sided) share, from 2,000
resamples of respondents, with weights carried along.

Data 2: Aella's Big Kink Survey, public stratified subsample (15,511 rows of ~980k; ages 14-32 in this file).
Respondents under 18 are dropped. "Preferred relationship style" was released with Middle and Poly merged into
"Not monogamous". The survey has no direct libido item; "How horny have you been in the last 24 hours?" (four
levels) is the libido proxy. Biological sex is biomale. Unweighted (an opt-in internet sample).

Chart 3 (cnm_quality): three checks on how much of the non-exclusive group is consensual.
  A: HCMST wave 3, men and women in man-woman couples pooled (both exclusivity items answered): weighted share rating
     the relationship "excellent" (w3_rel_qual == 1 on a 5-point scale), by monogamous / open both ways / one-sided
     (either direction). 90% bootstrap intervals.
  B: HCMST prospective: respondents in man-woman couples at wave 2 (2020) who answered w2_p_monogamy ("Do you expect
     [partner] to have sexual activity only with you?"; wave 2 did not ask about the respondent's own exclusivity),
     followed into wave 3 (2022). Breakup = w3_relationship_end_combo in (divorce, separation/breakup); a partner's
     death is not a breakup. Weighted by w2_combo_weight, 90% bootstrap intervals.
  C: GSS 2000-2024, currently married men with no male partners since 18: XMARSEX ("a married person having sexual
     relations with someone other than the marriage partner" is always / almost always / sometimes / not wrong at all),
     for men with 2+ sex partners in the past 12 months (PARTNERS >= 2, a proxy for outside sex in the past year) vs.
     0-1. Weighted by WTSSPS (WTSSALL where missing). Men in open marriages should rarely call it "always wrong", so
     this bounds how much past-year outside sex is consensual.

Purpose: a reader argued that CNM people make up a disproportionate share of high-libido, high-body-count men.
This checks that against a probability sample (HCMST) and against Aella's survey for the libido link.

Writes ~/Desktop/Recent Projects/Substack Notes/cnm_who_wm.png, cnm_body_count_wm.png and cnm_quality_wm.png, the unwatermarked
originals under Unwatermarked graphs/, and cnm_results.csv plus cnm_quality_results.csv next to this script.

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

# ---------------------------------------------------------------- Chart 3 data: quality, breakups, attitudes
hh = pd.read_stata(DATA / "hcmst" / "hcmst_2017_2022_v2.2.dta", convert_categoricals=False)


def wshare(v, w, reps=2000):
    v, w = np.asarray(v, float), np.asarray(w, float)
    idx = rng.integers(0, len(v), (reps, len(v)))
    lo, hi = np.percentile((v[idx] * w[idx]).sum(1) / w[idx].sum(1) * 100, [5, 95])
    return np.average(v, weights=w) * 100, lo, hi, len(v)


q = hh[(hh.w3_same_sex_couple == 0) & hh.w3_monogamy.notna() & hh.w3_p_monogamy.notna() & hh.w3_rel_qual.notna()].copy()
q["cat"] = np.select([(q.w3_monogamy == 0) & (q.w3_p_monogamy == 0), (q.w3_monogamy == 0) | (q.w3_p_monogamy == 0)],
                     ["Open both ways", "One-sided"], "Monogamous")
QC = ["Monogamous", "Open both ways", "One-sided"]
qa = {c: wshare(q[q.cat == c].w3_rel_qual == 1, q[q.cat == c][W]) for c in QC}

f = hh[(hh.w2_same_sex_couple == 0) & hh.w2_p_monogamy.isin([1, 2])].copy()
f = f[f.w3_relationship_end_combo.notna() | f.w3_monogamy.notna() | f.w3_rel_qual.notna()]
f["ended"] = f.w3_relationship_end_combo.isin([1, 2])
QB = {"Expects partner\nto be exclusive": 1, "Expects partner\nto have others": 2}
qb = {k: wshare(f[f.w2_p_monogamy == v].ended, f[f.w2_p_monogamy == v].w2_combo_weight) for k, v in QB.items()}

g = pd.read_stata(DATA / "gss7224_r2.dta", convert_categoricals=False,
                  columns=["year", "sex", "marital", "nummen", "partners", "xmarsex", "wtssall", "wtssps"])
g = g[(g.sex == 1) & (g.year >= 2000) & (g.marital == 1) & ((g.nummen == 0) | g.nummen.isna())
      & g.partners.between(0, 8) & g.xmarsex.between(1, 4)].copy()
g["w"] = g.wtssps.fillna(g.wtssall)
XL = ["Always wrong", "Almost always", "Sometimes", "Not wrong at all"]
QG = {"2+ partners\nin past year": g[g.partners >= 2], "0–1 partners\nin past year": g[g.partners < 2]}
qc = {k: [np.average(x.xmarsex == i, weights=x.w) * 100 for i in (1, 2, 3, 4)] + [len(x)] for k, x in QG.items()}

out = [dict(panel="A_rel_excellent", group=k, share=v[0], lo=v[1], hi=v[2], n=v[3]) for k, v in qa.items()]
out += [dict(panel="B_breakup_2020_2022", group=k.replace("\n", " "), share=v[0], lo=v[1], hi=v[2], n=v[3])
        for k, v in qb.items()]
out += [dict(panel="C_gss_xmarsex", group=f"{k.replace(chr(10), ' ')}: {lab}", share=v[i], n=v[4])
        for k, v in qc.items() for i, lab in enumerate(XL)]
pd.DataFrame(out).round(2).to_csv(HERE / "cnm_quality_results.csv", index=False)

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
     "Men in man–woman couples, HCMST 2022 (A, B): share not expecting sexual exclusivity in their relationship.\n"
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
     "Men in man–woman couples, HCMST 2022: share not expecting sexual exclusivity, by lifetime sexual partners.\n"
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
         "Source: How Couples Meet and Stay Together 2017–2022 v2.2, wave 3 (2022), weighted. Partners = lifetime female "
         "plus male partners. Top decile cut (30+) is the weighted 90th percentile among these men.\n"
         "Whiskers: 90% bootstrap interval for the total. Inside labels: open both ways. Current arrangements only; "
         "“ever been non-monogamous” rates run about five times higher in other surveys.",
         fontsize=8.5, color=pb.MUTED, va="bottom", linespacing=1.5)
save(fig, "cnm_body_count")

print(edu.round(2), age.round(2), bc.round(2), td.round(2), ci, ak.round(1), sep="\n\n")

# ---------------------------------------------------------------- Chart 3 plot
fig, axs = plt.subplots(1, 3, figsize=(15, 6.4), gridspec_kw=dict(width_ratios=[3, 2.4, 4.2], wspace=0.3))
fig.subplots_adjust(left=0.05, right=0.98, top=0.76, bottom=0.17)
head(fig, "Non-exclusive couples are unhappier and split far more; most married men with outside partners call it wrong",
     "HCMST (A, B): people in man–woman couples, weighted. GSS 2000–2024 (C): currently married men, weighted.\n"
     "The pattern fits troubled relationships and cheating better than contented, negotiated non-monogamy.")


def bars(ax, d, cols, ylim, fmt="{:.0f}%"):
    for i, (k, (v, lo, hi, n)) in enumerate(d.items()):
        ax.bar(i, v, color=cols[i], width=0.62)
        ax.plot([i + 0.36] * 2, [lo, hi], color=pb.INK2, lw=1.1)
        ax.text(i, v + ylim * 0.012, fmt.format(v), ha="center", va="bottom", fontsize=11, fontweight=700, color=pb.INK)
        ax.text(i, -ylim * 0.012, f"n={n}", ha="center", va="top", fontsize=8.5, color=pb.MUTED)
    ax.set_xticks(range(len(d)), list(d))
    ax.tick_params(axis="x", length=0, pad=16)
    ax.set_ylim(0, ylim)
    ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")


ax = axs[0]
bars(ax, qa, [pb.NAVY, pb.GRAYS[0], ONE_SIDED], 80)
ax.set_title("A  Rate their relationship “excellent”", loc="left", fontsize=12.5, fontweight=700, pad=12)
ax = axs[1]
bars(ax, qb, [pb.NAVY, pb.RED], 60)
ax.set_title("B  Broke up, 2020 → 2022", loc="left", fontsize=12.5, fontweight=700, pad=12)
ax = axs[2]
XC = [pb.GRAYS[2], pb.GRAYS[1], pb.GRAYS[0], pb.RED]
for j, (k, v) in enumerate(qc.items()):
    left = 0
    for i in range(4):
        ax.barh(j, v[i], left=left, color=XC[i], height=0.55)
        if v[i] >= 4:
            ax.text(left + v[i] / 2, j, f"{v[i]:.0f}%", ha="center", va="center", fontsize=10, fontweight=700,
                    color="white")
        left += v[i]
    ax.text(101, j, f"n={v[4]}", va="center", fontsize=8.5, color=pb.MUTED)
ax.set_yticks(range(2), list(qc))
ax.invert_yaxis()
ax.set_xlim(0, 108)
ax.xaxis.set_major_formatter(lambda v, _: f"{v:.0f}%" if v <= 100 else "")
ax.tick_params(axis="y", length=0)
ax.grid(axis="y", visible=False)
for i, lab in enumerate(XL):
    ax.add_patch(plt.Rectangle((0.0 + i * 0.25, 1.02), 0.025, 0.04, color=XC[i], transform=ax.transAxes, clip_on=False))
    ax.text(0.032 + i * 0.25, 1.04, lab, transform=ax.transAxes, fontsize=9, color=pb.INK2, va="center")
ax.set_title("C  Married men's view of extramarital sex", loc="left", fontsize=12.5, fontweight=700, pad=30)
fig.text(0.04, 0.035,
         "A: HCMST wave 3 (2022), one-sided = only one partner expected to be exclusive, either direction. B: HCMST wave 2 "
         "(2020) asked only whether the partner was expected to be exclusive; breakups by the 2022 interview.\n"
         "C: GSS men with no male partners; 2+ partners in the past year is a proxy for outside sex. Whiskers: 90% "
         "bootstrap intervals. Small groups: read as direction, not precise rates.",
         fontsize=8.5, color=pb.MUTED, va="bottom", linespacing=1.5)
save(fig, "cnm_quality")
print(qa, qb, qc, sep="\n")
```
