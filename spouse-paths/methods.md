# Big-family vs high-libido spouse: effect on your children and childlessness (GSS, Natsal-3 + model)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-21.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/spouse-paths/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `spouse_paths_chart.py`

```text
Two ways a spouse could raise your fertility: coming from a big family vs having a high libido.

Run:  uv run --with matplotlib,pillow,fonttools,pandas,pyreadstat,statsmodels python notebooks/fertility/spouse_paths_chart.py

Question. If you pick a spouse from a big family, or a spouse with a high libido, how much does that move
(a) your number of children and (b) your chance of staying childless? And what if you get both?

Baseline. GSS 1972-2024, people born 1945-79 and observed at 45-70 (completed fertility), weighted (WTSSPS,
falling back to WTSSALL): mean children (CHILDS) and share childless (CHILDS == 0).

Path A, spouse from a big family. In the same GSS sample, CHILDS and childlessness are regressed on SIBS (siblings,
top-coded at 6 in this file) with sex, race and birth cohort (WLS, robust SEs), with and without education and
church attendance. The raw-to-adjusted range of the per-sibling slope is carried as uncertainty. The contrast is a
spouse from a 6-child family against one from a 2-child family (4 more siblings). GSS has no spouse's siblings, so
the respondent's own sibship stands in: the spouse's background is assumed to carry phi = 0.5-1.0 of the weight
your own does on the couple's fertility. The raw correlation of sibship with children here is r = 0.18, inside the
0.1-0.2 range for post-transition countries (Murphy 2013; Solaz 2019).

Path B, spouse with a high libido (+1 SD of desire, about the 84th percentile). Libido moves fertility mostly through
unintended births, so the model is mechanistic:
  - The couple's coital frequency rises by theta = 0.3-0.6 of one SD of log monthly frequency (SD = 1.07 among married
    GSS respondents aged 25-44): couples settle between the two partners' desires, so one partner's +1 SD moves the
    couple only part of the way.
  - Unintended births are u = 20-30% of all births, and their rate scales with coital frequency with elasticity
    e = 0.3-1.0 (low for the pill and LARCs, where failure is mostly adherence; near 1 for condoms, withdrawal and
    fertility-awareness methods, where risk accrues per act).
  - Extra children = baseline children x u x (R^e - 1), with R the frequency ratio.
  - Childlessness falls by a hazard: P' = P0 x exp(-lambda0 x (R^e - 1)), with lambda0 = 0.1-0.3, the expected
    unintended births to a couple that would otherwise stay childless.
  - Intended births are held fixed: people who want a given number of children reach it either way.
Empirical checks on Path B, shown in the footnote rather than the bars:
  - Natsal-3 (Britain 2010-12), ages 45-74: wanting sex "much more often" and lacking interest for 3+ months both
    predict children at about zero (adjusted b = -0.06 to -0.11 children, not significant).
  - GSS 2006/08/10 panels, ages 18-40: each step up the 7-step sex-frequency scale at wave 1 predicts +2.6 to +3.6
    percentage points of having a new child within 4 years. This is an upper bound, because couples who are trying
    to conceive have more sex. Scaled to theta SDs over five 4-year windows it gives about +0.1 children.

Combined. Extra children add. Childlessness applies Path A's change first, then Path B's hazard.

Uncertainty. 20,000 Monte Carlo draws, each parameter uniform over its range. Bars are medians and whiskers are 80%
intervals. These show the spread of the assumptions, not sampling error alone.

Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/:
  spouse_paths.png
```

### `spouse_paths_natsal_check.py`

```text
Natsal-3: does sexual desire predict (a) completed fertility and (b) unplanned pregnancies?

Run:  uv run --with pandas,pyreadstat,statsmodels python notebooks/fertility/spouse_paths_natsal_check.py
Data: Natsal-3 (Britain, 2010-12, UK Data Service SN 7799), weighted with total_wt.
Desire measures: lackint3m (lacked interest in sex for 3+ months in the past year) and frequent == 1 (would like sex
"much more often"). Both are asked only of people who had sex in the past year.
(a) Ages 45-74: number of natural children (nochall) by desire group, then WLS of children on desire with sex, age,
    age squared, education (educ3) and importance of religion (religimp), with and without marital status (ms2).
    Robust (HC1) standard errors.
(b) Women 16-44 with a known pregnancy status for the past year (pregyrkw): share with an unplanned, ambivalent or
    planned pregnancy (planstat, from the London Measure of Unplanned Pregnancy), by desire group. Then weighted
    logistic regressions with age, age squared, marital status and education.
Used as an empirical check on the libido path of spouse_paths_chart.py.
```

### `spouse_paths_gss_panel_check.py`

```text
GSS 2006/08/10 panels: does sex frequency at wave 1 predict a new child by wave 3 (4 years later)?

Run:  uv run --with pandas,pyreadstat,statsmodels python notebooks/fertility/spouse_paths_gss_panel_check.py
Data: the three GSS re-interview panels (2006-10, 2008-12, 2010-14), pooled, weighted with WTPANNR123.
Sample: ages 18-40 at wave 1, with valid SEXFREQ (7-step scale, 0 = none to 6 = more than 3 times a week) and
CHILDS at waves 1 and 3. Outcome: CHILDS at wave 3 > CHILDS at wave 1.
Model: a weighted linear probability model of a new child on the wave-1 SEXFREQ step, with sex, age, age squared,
wave-1 children (0/1/2/3+), education, church attendance and panel. It is run on everyone, on everyone with a
married-at-wave-1 control, and on people married at both waves. Robust (HC1) standard errors.
Read as an upper bound: couples trying to conceive have more sex, so part of the link runs from intended births to
frequency, not the other way round.
```

## Results

### `spouse_paths.csv`

| path | kids_p10 | kids | kids_p90 | childless_p10 | childless | childless_p90 |
|---|---|---|---|---|---|---|
| Baseline | 2.132 | 2.132 | 2.132 | 0.163 | 0.163 | 0.163 |
| Spouse from a big family | 2.359 | 2.446 | 2.543 | 0.115 | 0.127 | 0.137 |
| Spouse with a high libido | 2.229 | 2.318 | 2.462 | 0.143 | 0.153 | 0.158 |
| Both | 2.508 | 2.640 | 2.803 | 0.105 | 0.118 | 0.129 |

## Notes and caveats

# Caveats: big-family vs high-libido spouse

- **Correlational, not causal.** The siblings-to-children slope mixes genes, religion, culture and family norms. It
  says what a big-family spouse *predicts*, not what changing a spouse's upbringing would do. Adding education and
  church attendance shrinks the slope by about 30% (0.12 to 0.09 children per sibling), and the model carries that
  range.
- **Own sibship stands in for the spouse's.** GSS does not record a spouse's siblings. The model assumes the
  spouse's background carries 50-100% of the weight your own does on the couple's fertility. Assortative mating on
  family size could make the true spouse effect partly a proxy for your own.
- **Cohorts.** The baseline and slope come from people born 1945-79, who grew up in bigger families (median
  sibship 4). The 0.18 correlation matches the 0.1-0.2 found for post-transition countries (Murphy 2013; Solaz
  2019), but slopes could differ for people marrying today. GSS sibling counts are top-coded in this file.
- **The libido path is a mechanism model, not an estimate.** Its parameter ranges (how far one partner's desire
  moves the couple's frequency, the unintended share of births, the elasticity of contraceptive failure to coital
  frequency, the hazard for otherwise-childless couples) are assumptions, not measurements. Its median (+0.19
  children) sits above both empirical checks: Natsal-3 finds about zero, and the GSS panels at most about +0.1,
  which is itself an upper bound. Read the libido bar as a ceiling.
- **Desire is poorly measured.** Natsal's items (lacking interest for 3+ months, wanting sex "much more often") are
  coarse and relative to current frequency. GSS measures frequency, which is negotiated within couples, not desire.
- **Childlessness** mostly reflects choice, partnering and infertility, none of which more sex changes. That is why
  the libido path barely moves panel B.
- **Intervals are over assumptions.** Whiskers are the 10th-90th percentiles of 20,000 draws, each parameter uniform
  over its stated range, and do not include the GSS sampling error.
- **Natsal's childlessness result is mixed.** At ages 45-74, men who lacked interest in sex and men who wanted it "much
  more often" were both more often childless (+6.2 points, SE 3.3; +6.9 points, SE 3.6; adjusted for age, education and
  religion). Neither clears the usual 5% threshold, and women show no clear difference (+0.1, SE 1.5; +3.7, SE 2.7).
  The model does not include this pattern, which could come from being unpartnered or from childlessness itself.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `spouse_paths_chart.py`

```python
"""Two ways a spouse could raise your fertility: coming from a big family vs having a high libido.

Run:  uv run --with matplotlib,pillow,fonttools,pandas,pyreadstat,statsmodels python notebooks/fertility/spouse_paths_chart.py

Question. If you pick a spouse from a big family, or a spouse with a high libido, how much does that move
(a) your number of children and (b) your chance of staying childless? And what if you get both?

Baseline. GSS 1972-2024, people born 1945-79 and observed at 45-70 (completed fertility), weighted (WTSSPS,
falling back to WTSSALL): mean children (CHILDS) and share childless (CHILDS == 0).

Path A, spouse from a big family. In the same GSS sample, CHILDS and childlessness are regressed on SIBS (siblings,
top-coded at 6 in this file) with sex, race and birth cohort (WLS, robust SEs), with and without education and
church attendance. The raw-to-adjusted range of the per-sibling slope is carried as uncertainty. The contrast is a
spouse from a 6-child family against one from a 2-child family (4 more siblings). GSS has no spouse's siblings, so
the respondent's own sibship stands in: the spouse's background is assumed to carry phi = 0.5-1.0 of the weight
your own does on the couple's fertility. The raw correlation of sibship with children here is r = 0.18, inside the
0.1-0.2 range for post-transition countries (Murphy 2013; Solaz 2019).

Path B, spouse with a high libido (+1 SD of desire, about the 84th percentile). Libido moves fertility mostly through
unintended births, so the model is mechanistic:
  - The couple's coital frequency rises by theta = 0.3-0.6 of one SD of log monthly frequency (SD = 1.07 among married
    GSS respondents aged 25-44): couples settle between the two partners' desires, so one partner's +1 SD moves the
    couple only part of the way.
  - Unintended births are u = 20-30% of all births, and their rate scales with coital frequency with elasticity
    e = 0.3-1.0 (low for the pill and LARCs, where failure is mostly adherence; near 1 for condoms, withdrawal and
    fertility-awareness methods, where risk accrues per act).
  - Extra children = baseline children x u x (R^e - 1), with R the frequency ratio.
  - Childlessness falls by a hazard: P' = P0 x exp(-lambda0 x (R^e - 1)), with lambda0 = 0.1-0.3, the expected
    unintended births to a couple that would otherwise stay childless.
  - Intended births are held fixed: people who want a given number of children reach it either way.
Empirical checks on Path B, shown in the footnote rather than the bars:
  - Natsal-3 (Britain 2010-12), ages 45-74: wanting sex "much more often" and lacking interest for 3+ months both
    predict children at about zero (adjusted b = -0.06 to -0.11 children, not significant).
  - GSS 2006/08/10 panels, ages 18-40: each step up the 7-step sex-frequency scale at wave 1 predicts +2.6 to +3.6
    percentage points of having a new child within 4 years. This is an upper bound, because couples who are trying
    to conceive have more sex. Scaled to theta SDs over five 4-year windows it gives about +0.1 children.

Combined. Extra children add. Childlessness applies Path A's change first, then Path B's hazard.

Uncertainty. 20,000 Monte Carlo draws, each parameter uniform over its range. Bars are medians and whiskers are 80%
intervals. These show the spread of the assumptions, not sampling error alone.

Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/:
  spouse_paths.png
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import statsmodels.formula.api as smf

HERE = Path(__file__).resolve().parent
DATA = HERE.parent / "us_public_data"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
NAME = "spouse_paths"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

rng = np.random.default_rng(20261216)
N = 20_000

# ---------- GSS: baseline and Path A slopes
g = pd.read_stata(DATA / "GSS_stata" / "gss7224_r3a.dta",
                  columns=["age", "cohort", "sex", "sibs", "childs", "race", "wtssps", "wtssall", "educ", "attend",
                           "marital", "sexfreq"], convert_categoricals=False)
g["w"] = g.wtssps.fillna(g.wtssall)
a = g[g.age.between(45, 70) & g.cohort.between(1945, 1979) & g.sibs.between(0, 30) & g.childs.between(0, 8)].dropna(subset=["w"]).copy()
a["childless"] = (a.childs == 0).astype(float)
a["sib"] = a.sibs.clip(upper=8)
K0 = float(np.average(a.childs, weights=a.w))
P0 = float(np.average(a.childless, weights=a.w))
R_SIB = float(np.corrcoef(a.sib, a.childs)[0, 1])
slopes = {}
for y in ["childs", "childless"]:
    raw = smf.wls(f"{y} ~ sib + C(sex) + C(race) + cohort", a, weights=a.w).fit(cov_type="HC1")
    b = a.dropna(subset=["educ", "attend"])
    adj = smf.wls(f"{y} ~ sib + C(sex) + C(race) + cohort + educ + attend", b, weights=b.w).fit(cov_type="HC1")
    slopes[y] = sorted([raw.params["sib"], adj.params["sib"]])
m = g[g.age.between(25, 44) & (g.marital == 1) & g.sexfreq.between(1, 6)]
MID = {1: 0.125, 2: 1.0, 3: 2.5, 4: 4.33, 5: 10.83, 6: 17.33}
SD_LOGF = float(np.log(m.sexfreq.map(MID)).std())
print(f"baseline: {K0:.2f} children, {P0:.1%} childless (n={len(a):,}); r(sibs, children)={R_SIB:.2f}")
print(f"per sibling: children {slopes['childs']}, childless {slopes['childless']}; SD log freq={SD_LOGF:.2f}")

# ---------- Monte Carlo
U = lambda lo, hi: rng.uniform(lo, hi, N)  # noqa: E731
DSIB = 4                                   # 6-child family vs 2-child family
phi = U(0.5, 1.0)
dK_A = DSIB * phi * U(*slopes["childs"])
dP_A = DSIB * phi * U(*slopes["childless"])

theta, u, e, lam0 = U(0.3, 0.6), U(0.20, 0.30), U(0.3, 1.0), U(0.1, 0.3)
R = np.exp(theta * SD_LOGF)
lift = R ** e - 1
dK_B = K0 * u * lift
P_B = P0 * np.exp(-lam0 * lift)

res = {
    "Baseline": (np.full(N, K0), np.full(N, P0)),
    "Spouse from a\nbig family": (K0 + dK_A, P0 + dP_A),
    "Spouse with a\nhigh libido": (K0 + dK_B, P_B),
    "Both": (K0 + dK_A + dK_B, (P0 + dP_A) * np.exp(-lam0 * lift)),
}
rows = []
for k, (kids, cl) in res.items():
    q = lambda x: np.percentile(x, [10, 50, 90])  # noqa: E731
    rows.append(dict(path=k.replace("\n", " "), kids_p10=q(kids)[0], kids=q(kids)[1], kids_p90=q(kids)[2],
                     childless_p10=q(cl)[0], childless=q(cl)[1], childless_p90=q(cl)[2]))
T = pd.DataFrame(rows)
T.to_csv(HERE / "spouse_paths.csv", index=False)
print(T.round(3).to_string(index=False))

# ---------- chart
pb.apply()
fig, axes = plt.subplots(1, 2, figsize=(11, 5.4), gridspec_kw=dict(wspace=0.32))
cols = [pb.NAVY, pb.GRAYS[0], pb.GRAYS[0], pb.RED]
x = np.arange(len(T))
for ax, key, fmt, title in [(axes[0], "kids", "{:.2f}", "A  Children per person"),
                            (axes[1], "childless", "{:.0%}", "B  Share who end up childless")]:
    v, lo, hi = T[key].to_numpy(), T[f"{key}_p10"].to_numpy(), T[f"{key}_p90"].to_numpy()
    ax.bar(x, v, color=cols, width=0.62)
    err = np.vstack([v - lo, hi - v])
    ax.errorbar(x[1:], v[1:], yerr=err[:, 1:], fmt="none", ecolor=pb.INK2, elinewidth=1.1, capsize=4)
    for i in range(len(T)):
        top = hi[i] if i else v[i]
        txt = fmt.format(v[i])
        if i:
            d = v[i] - v[0]
            txt += f"\n({d:+.2f})" if key == "kids" else f"\n({d * 100:+.1f} pts)"
        ax.text(i, top + (0.04 if key == "kids" else 0.004), txt, ha="center", va="bottom", fontsize=9.5,
                fontweight="bold", color=pb.INK)
    ax.set_xticks(x)
    ax.set_xticklabels(res.keys(), fontsize=9.5)
    ax.set_title(title, loc="left", fontsize=11.5, fontweight="bold")
    ax.grid(axis="x", visible=False)
    ax.set_yticks([])
    for s in ax.spines.values():
        s.set_visible(False)
axes[0].set_ylim(0, T.kids_p90.max() * 1.18)
axes[1].set_ylim(0, P0 * 1.25)
fig.text(0.06, 0.985, "A spouse from a big family adds more children than a high-libido spouse",
         fontsize=14.5, fontweight="bold", color=pb.INK, va="top")
fig.text(0.06, 0.935, "Modelled effect on your completed fertility of a spouse from a 6-child (vs 2-child) family, "
         "a spouse 1 SD above average in sex drive, or both",
         fontsize=10, color=pb.INK2, va="top")
fig.text(0.06, 0.035,
         f"Baseline: GSS, born 1945-79, ages 45-70 (n={len(a):,}). Big family: GSS siblings-to-children slope "
         f"(r = {R_SIB:.2f}), spouse weighted 0.5-1.0 of own. Libido: acts only through\n"
         "unintended births (20-30% of births) via higher coital frequency. Checks: Natsal-3 finds desire predicts ~0 "
         "children; GSS panel sex frequency predicts\nat most ~+0.1. Bars are medians of 20,000 draws; whiskers are 80% "
         "ranges over the assumptions.",
         fontsize=7.8, color=pb.MUTED, va="bottom")
fig.subplots_adjust(top=0.80, bottom=0.25, left=0.06, right=0.97)

orig = NOTES / "Unwatermarked graphs" / f"{NAME}.png"
wm = NOTES / f"{NAME}_wm.png"
fig.savefig(orig, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(orig), str(wm)], check=True)
print("wrote", wm)
```

### `spouse_paths_natsal_check.py`

```python
"""Natsal-3: does sexual desire predict (a) completed fertility and (b) unplanned pregnancies?

Run:  uv run --with pandas,pyreadstat,statsmodels python notebooks/fertility/spouse_paths_natsal_check.py
Data: Natsal-3 (Britain, 2010-12, UK Data Service SN 7799), weighted with total_wt.
Desire measures: lackint3m (lacked interest in sex for 3+ months in the past year) and frequent == 1 (would like sex
"much more often"). Both are asked only of people who had sex in the past year.
(a) Ages 45-74: number of natural children (nochall) by desire group, then WLS of children on desire with sex, age,
    age squared, education (educ3) and importance of religion (religimp), with and without marital status (ms2).
    Robust (HC1) standard errors.
(b) Women 16-44 with a known pregnancy status for the past year (pregyrkw): share with an unplanned, ambivalent or
    planned pregnancy (planstat, from the London Measure of Unplanned Pregnancy), by desire group. Then weighted
    logistic regressions with age, age squared, marital status and education.
Used as an empirical check on the libido path of spouse_paths_chart.py.
"""
import sys
import numpy as np, pandas as pd, pyreadstat
import statsmodels.formula.api as smf

P = "~/src/revimg/notebooks/us_public_data/NATSAL/UKDA-7799-stata/stata/stata11/eul_natsal_2010_for_archive.dta"
cols = ["total_wt", "dage", "rsex", "nochall", "lackint3m", "frequent", "sex4wks", "ms2", "educ3", "religimp",
        "pregyrkw", "planstat", "unplanned", "lmupscore", "fertint"]
d, meta = pyreadstat.read_dta(P, usecols=cols)
d["kids"] = d.nochall.where(d.nochall < 99)
d["lowdes"] = d.lackint3m.where(d.lackint3m.isin([0, 1]))
d["wantmore"] = d.frequent.where(d.frequent.isin([1, 2, 3, 4, 5]))
d["wantmuch"] = (d.wantmore == 1).astype(float).where(d.wantmore.notna())
d["freq"] = d.sex4wks.where(d.sex4wks < 100)
d["female"] = (d.rsex == 2).astype(int)
for c in ["ms2", "educ3", "religimp"]:
    d[c] = d[c].where(d[c] != 9)


def wmean(s, w):
    m = s.notna() & w.notna()
    return np.average(s[m], weights=w[m]) if m.any() else np.nan


print("=== A. Completed fertility, ages 45-74 ===")
a = d[d.dage.between(45, 74) & d.kids.notna()].copy()
for name, var in [("lacked interest 3+ mo", "lowdes"), ("wants sex MUCH more often", "wantmuch")]:
    for sx, lab in [(0, "men"), (1, "women")]:
        s = a[a.female == sx]
        g = s.groupby(var).apply(lambda x: pd.Series({"n": len(x), "kids": wmean(x.kids, x.total_wt),
                                                      "childless": wmean((x.kids == 0).astype(float), x.total_wt)}))
        print(f"\n{name} -- {lab}\n{g.round(2)}")

for var in ["lowdes", "wantmuch"]:
    s = a.dropna(subset=[var, "ms2", "educ3", "religimp"])
    m = smf.wls(f"kids ~ {var} + female + dage + I(dage**2) + C(educ3) + C(religimp)", s, weights=s.total_wt).fit(cov_type="HC1")
    m2 = smf.wls(f"kids ~ {var} + female + dage + I(dage**2) + C(educ3) + C(religimp) + C(ms2)", s, weights=s.total_wt).fit(cov_type="HC1")
    r = np.corrcoef(s[var], s.kids)[0, 1]
    print(f"\n{var}: raw r with kids = {r:+.3f} (n={len(s)}); "
          f"adj b = {m.params[var]:+.3f} (se {m.bse[var]:.3f}); +marital b = {m2.params[var]:+.3f} (se {m2.bse[var]:.3f})")

print("\n=== B. Women 16-44: pregnancy in last year, by planning status ===")
b = d[(d.female == 1) & d.dage.between(16, 44) & d.pregyrkw.isin([0, 1])].copy()
b["preg_unpl"] = ((b.pregyrkw == 1) & (b.planstat == 1)).astype(float)
b["preg_amb"] = ((b.pregyrkw == 1) & (b.planstat == 2)).astype(float)
b["preg_plan"] = ((b.pregyrkw == 1) & (b.planstat == 3)).astype(float)
b = b[~((b.pregyrkw == 1) & ~b.planstat.isin([1, 2, 3]))]
print(f"n women = {len(b)}, pregnancies = {(b.pregyrkw==1).sum()}")
print("share of last-year pregnancies: unplanned %.0f%%, ambivalent %.0f%%, planned %.0f%%" % tuple(
    100 * wmean(b[c], b.total_wt) / wmean((b.pregyrkw == 1).astype(float), b.total_wt) for c in ["preg_unpl", "preg_amb", "preg_plan"]))
for var in ["lowdes", "wantmuch"]:
    g = b.groupby(var).apply(lambda x: pd.Series({"n": len(x), **{c: 100 * wmean(x[c], x.total_wt) for c in ["preg_unpl", "preg_amb", "preg_plan"]}}))
    print(f"\n% of women with a pregnancy in the last year, by {var}\n{g.round(2)}")
    s = b.dropna(subset=[var, "ms2", "educ3"])
    for c in ["preg_unpl", "preg_plan"]:
        m = smf.glm(f"{c} ~ {var} + dage + I(dage**2) + C(ms2) + C(educ3)", s, family=__import__("statsmodels.api").api.families.Binomial(),
                    freq_weights=s.total_wt / s.total_wt.mean()).fit()
        print(f"  {c}: adj OR for {var} = {np.exp(m.params[var]):.2f} (95% CI {np.exp(m.conf_int().loc[var,0]):.2f}-{np.exp(m.conf_int().loc[var,1]):.2f})")
```

### `spouse_paths_gss_panel_check.py`

```python
"""GSS 2006/08/10 panels: does sex frequency at wave 1 predict a new child by wave 3 (4 years later)?

Run:  uv run --with pandas,pyreadstat,statsmodels python notebooks/fertility/spouse_paths_gss_panel_check.py
Data: the three GSS re-interview panels (2006-10, 2008-12, 2010-14), pooled, weighted with WTPANNR123.
Sample: ages 18-40 at wave 1, with valid SEXFREQ (7-step scale, 0 = none to 6 = more than 3 times a week) and
CHILDS at waves 1 and 3. Outcome: CHILDS at wave 3 > CHILDS at wave 1.
Model: a weighted linear probability model of a new child on the wave-1 SEXFREQ step, with sex, age, age squared,
wave-1 children (0/1/2/3+), education, church attendance and panel. It is run on everyone, on everyone with a
married-at-wave-1 control, and on people married at both waves. Robust (HC1) standard errors.
Read as an upper bound: couples trying to conceive have more sex, so part of the link runs from intended births to
frequency, not the other way round.
"""
import numpy as np, pandas as pd, pyreadstat
import statsmodels.api as sm, statsmodels.formula.api as smf

B = "~/src/revimg/notebooks/us_public_data/gss_panel/"
F = {"2006": "GSS_2006_Panel_Stata/GSS_panel06w123_R6a - Stata.dta",
     "2008": "GSS_2008_Panel_stata/GSS_panel08w123_R6 - stata.dta",
     "2010": "GSS_2010_Panel_stata/GSS_panel2010w123_R6 - stata.dta"}
want = ["age_1", "sex_1", "marital_1", "marital_3", "childs_1", "childs_3", "sexfreq_1", "educ_1", "attend_1", "wtpannr123"]
parts = []
for k, f in F.items():
    _, m = pyreadstat.read_dta(B + f, metadataonly=True)
    lut = {c.lower(): c for c in m.column_names}
    d, _ = pyreadstat.read_dta(B + f, usecols=[lut[c] for c in want])
    d.columns = [c.lower() for c in d.columns]
    d["panel"] = k
    parts.append(d)
d = pd.concat(parts, ignore_index=True)
d = d[d.age_1.between(18, 40) & d.childs_1.between(0, 8) & d.childs_3.between(0, 8) & d.sexfreq_1.between(0, 6)]
d = d.dropna(subset=["marital_1", "educ_1", "attend_1", "wtpannr123"])
d["newkid"] = (d.childs_3 > d.childs_1).astype(float)
d["female"] = (d.sex_1 == 2).astype(int)
d["married"] = (d.marital_1 == 1).astype(int)
d["kids1"] = d.childs_1.clip(upper=3).astype(int)
d["sf"] = d.sexfreq_1.astype(float)
d["w"] = d.wtpannr123 / d.wtpannr123.mean()
print(f"n = {len(d)} adults aged 18-40 at wave 1; {d.newkid.mean():.0%} had a new child by wave 3")
print("\nShare with a new child within 4 years, by wave-1 sex frequency:")
lab = {0: "none", 1: "1-2/yr", 2: "monthly", 3: "2-3/mo", 4: "weekly", 5: "2-3/wk", 6: ">3/wk"}
t = d.groupby("sexfreq_1").apply(lambda x: pd.Series({"n": len(x), "new child %": 100 * np.average(x.newkid, weights=x.w)}))
t.index = t.index.map(lambda v: lab[int(v)])
print(t.round(1))

base = "newkid ~ sf + female + age_1 + I(age_1**2) + C(kids1) + educ_1 + attend_1 + C(panel)"
for name, f, s in [("all, no marital control", base, d),
                   ("all, + married at w1", base + " + married", d),
                   ("married at w1 and w3 only", base, d[(d.marital_1 == 1) & (d.marital_3 == 1)])]:
    m = smf.wls(f, s, weights=s.w).fit(cov_type="HC1")
    ci = m.conf_int().loc["sf"]*100
    print(f"{name:28s} n={len(s):4d}  pp per sexfreq step = {100*m.params["sf"]:+.1f} ({ci[0]:+.1f} to {ci[1]:+.1f})")
```
