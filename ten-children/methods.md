# How much sex does it take to have ten children? By her age at marriage, with the Geruso fertility curve

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-17.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/ten-children/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `ten_children_sex.py`

```text
How much sex does an average couple need to have ten children?

Answers, for a woman marrying at 20, 25 or 30, how often a couple must have sex to expect ten live births,
using the Geruso et al. (2023) "Age and Infertility Revisited" age-fecundability curve.

Method
------
1. Age curve (level). Geruso et al. Appendix Figure A4: monthly probability of starting a pregnancy that ends in
   a live birth, among married, noncontracepting, non-pregnant, non-postpartum women (DHS, 62 countries), ages
   15-49. Values read off the local-linear fit by eye at 1-5 year knots and interpolated linearly. This curve is
   for women having sex at whatever frequency married women normally have it.
2. Baseline frequency. The curve does not observe coital frequency, so assume Geruso's women have sex as often
   as married US women of the same age in the GSS (1989-2024 SEXFREQ, women 18-49, weighted): 113/yr under 25,
   92 at 25-29, 83 at 30-34, 75 at 35-39, 68 at 40-44, 63 at 45-49. Geruso's Fig. A7b shows that restricting to
   women who report recent sex raises the curve only ~10-15%, so typical married frequency is the right reference.
3. Frequency response. Within a cycle, conception probability as a function of how often a couple has sex
   follows the day-specific model of Wilcox, Weinberg & Baird (1995, NEJM): intercourse falls on each of the six
   fertile days independently with probability q (sex acts per day, capped at 1 = daily), and
   P(q) = V * (1 - prod_i (1 - q * s * p_i)), with p_i = .10 .16 .14 .27 .31 .33 for days -5..0. V and s are fitted
   to Wilcox, Weinberg & Baird (2000, BMJ) cycle probabilities for young fecund couples: daily 0.37,
   every other day 0.33, once a week 0.15.
4. Combining. Age is a multiplier on the cycle probability: f(a, q) = f_geruso(a) * P(q) / P(q0(a)), where q0(a)
   is the GSS baseline. So sex beyond the baseline raises fecundability with Wilcox's diminishing returns, and the
   age decline is entirely Geruso's.
5. Family building. Monthly Monte Carlo from marriage to age 50. Each month at risk: a live-birth conception with
   probability f(a, q); else a conception that ends in miscarriage with probability f * r(a)/(1-r(a)), using
   age-specific miscarriage risk r(a) from Magnus et al. (2019, BMJ, Norway): 10% <30, 12% 30-34, 18% 35-39,
   33% 40-44, 53% 45+. A miscarriage costs 4 months (loss plus the 3-month recovery Geruso excludes). A live-birth
   conception costs 9 months of pregnancy plus a postpartum infecundable period (baseline 6 months, i.e. short
   or no breastfeeding, as in Geruso's Fig. 3d; 3 and 12 months as sensitivity). No twins, no deaths, no
   divorce, no contraception at any point.

Outputs: expected live births by frequency and marriage age, and the frequency needed to average ten.
```

### `ten_children_chart.py`

```text
Chart: how much sex it takes to have ten children, and how few couples have that much.

Panel A: expected live births (marriage to 50) against sex acts per week, for a woman marrying at 20, 25 or 30,
from the simulation in ten_children_sex.py (Geruso et al. 2023 age shape anchored to Wilcox's fecund couples,
Wilcox day-specific frequency response, Magnus 2019 miscarriage time, 6-month postpartum gap; validated against
Hutterite marital fertility, 9.6 simulated vs 10.9 actual). 8,000 simulated women per point.

Panel B: how often married couples actually have sex. US: General Social Survey 1989-2024, SEXFREQ (past 12 months),
married respondents aged 18-49, weighted (WTSSALL, else WTSSPS). China: China Health and Family Life Survey
1999-2000 (CHFLS), item AX02, married respondents aged 20-64, weighted (WEIGHT0X): 1.8% report daily or more.
The GSS's top category is "4+ times a week" and has no daily option.

Writes ten_children_frequency.csv (panel A) next to this script and the chart to the Substack Notes folders.
Run: uv run --with matplotlib,pillow,fonttools,numpy,pandas,pyreadstat python notebooks/fertility/ten_children_chart.py
```

## Results

### `ten_children_frequency.csv`

| marry_age | per_week | mean_births | p_ten_plus |
|---|---|---|---|
| 20 | 0.500 | 7.335 | 0.081 |
| 20 | 1.000 | 9.839 | 0.592 |
| 20 | 1.500 | 11.134 | 0.881 |
| 20 | 2.000 | 11.920 | 0.960 |
| 20 | 2.500 | 12.451 | 0.984 |
| 20 | 3.000 | 12.813 | 0.994 |
| 20 | 3.500 | 13.063 | 0.997 |
| 20 | 4.000 | 13.226 | 0.999 |
| 20 | 4.500 | 13.340 | 0.999 |
| 20 | 5.000 | 13.421 | 0.998 |
| 20 | 5.500 | 13.483 | 0.999 |
| 20 | 6.000 | 13.509 | 0.999 |
| 20 | 6.500 | 13.531 | 0.999 |
| 20 | 7.000 | 13.546 | 0.999 |
| 25 | 0.750 | 6.222 | 0.010 |
| 25 | 1.250 | 7.662 | 0.088 |
| 25 | 1.750 | 8.505 | 0.230 |
| 25 | 2.250 | 9.063 | 0.372 |
| 25 | 2.750 | 9.417 | 0.476 |
| 25 | 3.250 | 9.673 | 0.557 |
| 25 | 3.750 | 9.850 | 0.611 |
| 25 | 4.250 | 9.969 | 0.647 |
| 25 | 4.750 | 10.059 | 0.670 |
| 25 | 5.250 | 10.118 | 0.687 |
| 25 | 5.750 | 10.156 | 0.698 |
| 25 | 6.250 | 10.178 | 0.702 |
| 25 | 6.750 | 10.189 | 0.706 |
| 30 | 0.500 | 3.050 | 0.000 |
| 30 | 1.000 | 4.493 | 0.000 |
| 30 | 1.500 | 5.322 | 0.000 |
| 30 | 2.000 | 5.863 | 0.001 |
| 30 | 2.500 | 6.226 | 0.004 |
| 30 | 3.000 | 6.483 | 0.006 |
| 30 | 3.500 | 6.653 | 0.009 |
| 30 | 4.000 | 6.777 | 0.012 |
| 30 | 4.500 | 6.863 | 0.014 |
| 30 | 5.000 | 6.927 | 0.017 |
| 30 | 5.500 | 6.961 | 0.018 |
| 30 | 6.000 | 6.981 | 0.019 |
| 30 | 6.500 | 6.993 | 0.019 |
| 30 | 7.000 | 7.003 | 0.019 |

_Every 2th row of 81 shown; full file: [ten_children_frequency.csv](ten_children_frequency.csv)._

## Notes and caveats

# Caveats: how much sex it takes to have ten children

- **Geruso's levels are not used as they stand.** Geruso et al. (2023) measure monthly fecundability among all
  married women not using contraception in 62 DHS countries, which includes couples not trying and sterile couples.
  Their levels (about 6% a month at 20) predict only 5.2 births for the Hutterites, who had 10.9. The model keeps
  Geruso's age *shape* and anchors the *level* to Wilcox's couples who were actively trying, at age 29. That
  version reproduces Hutterite fertility (9.6 to 10.7 simulated vs 10.9).
- **Curve values were read by eye** from Geruso's Appendix Figure A4 at 1-5 year knots, not taken from published
  numbers.
- **Wilcox couples had no known fertility problems**, so the modeled couple is somewhat more fertile than an average
  couple. Roughly 10-15% of couples are subfecund.
- **Sex frequency response** comes from the day-specific model of Wilcox et al. (1995), fitted to their 2000
  results (daily 37%, every other day 33%, weekly 15% per cycle), with sex on random days. Sex on fertile days
  specifically would need less.
- **Postpartum gap** is 6 months (little or no breastfeeding). With 12 months, marriage at 20 needs about 2.5x
  a week and marriage at 25 cannot reach ten on average even with daily sex.
- **No twins** (would add about 0.2 births), no divorce, widowhood or contraception.
- **Sex frequency data** are self-reports. The GSS top category is "4+ times a week", so the share at 4.4x a week
  is at most 8% of married adults aged 18-49 and is probably lower. Couples would also need to keep this up for
  20+ years, while frequency falls with age (14% at 4+ a week under 30, 6% in their 40s). The CHFLS (China
  1999-2000) puts daily sex at 1.8% of married adults.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `ten_children_sex.py`

```python
"""How much sex does an average couple need to have ten children?

Answers, for a woman marrying at 20, 25 or 30, how often a couple must have sex to expect ten live births,
using the Geruso et al. (2023) "Age and Infertility Revisited" age-fecundability curve.

Method
------
1. Age curve (level). Geruso et al. Appendix Figure A4: monthly probability of starting a pregnancy that ends in
   a live birth, among married, noncontracepting, non-pregnant, non-postpartum women (DHS, 62 countries), ages
   15-49. Values read off the local-linear fit by eye at 1-5 year knots and interpolated linearly. This curve is
   for women having sex at whatever frequency married women normally have it.
2. Baseline frequency. The curve does not observe coital frequency, so assume Geruso's women have sex as often
   as married US women of the same age in the GSS (1989-2024 SEXFREQ, women 18-49, weighted): 113/yr under 25,
   92 at 25-29, 83 at 30-34, 75 at 35-39, 68 at 40-44, 63 at 45-49. Geruso's Fig. A7b shows that restricting to
   women who report recent sex raises the curve only ~10-15%, so typical married frequency is the right reference.
3. Frequency response. Within a cycle, conception probability as a function of how often a couple has sex
   follows the day-specific model of Wilcox, Weinberg & Baird (1995, NEJM): intercourse falls on each of the six
   fertile days independently with probability q (sex acts per day, capped at 1 = daily), and
   P(q) = V * (1 - prod_i (1 - q * s * p_i)), with p_i = .10 .16 .14 .27 .31 .33 for days -5..0. V and s are fitted
   to Wilcox, Weinberg & Baird (2000, BMJ) cycle probabilities for young fecund couples: daily 0.37,
   every other day 0.33, once a week 0.15.
4. Combining. Age is a multiplier on the cycle probability: f(a, q) = f_geruso(a) * P(q) / P(q0(a)), where q0(a)
   is the GSS baseline. So sex beyond the baseline raises fecundability with Wilcox's diminishing returns, and the
   age decline is entirely Geruso's.
5. Family building. Monthly Monte Carlo from marriage to age 50. Each month at risk: a live-birth conception with
   probability f(a, q); else a conception that ends in miscarriage with probability f * r(a)/(1-r(a)), using
   age-specific miscarriage risk r(a) from Magnus et al. (2019, BMJ, Norway): 10% <30, 12% 30-34, 18% 35-39,
   33% 40-44, 53% 45+. A miscarriage costs 4 months (loss plus the 3-month recovery Geruso excludes). A live-birth
   conception costs 9 months of pregnancy plus a postpartum infecundable period (baseline 6 months, i.e. short
   or no breastfeeding, as in Geruso's Fig. 3d; 3 and 12 months as sensitivity). No twins, no deaths, no
   divorce, no contraception at any point.

Outputs: expected live births by frequency and marriage age, and the frequency needed to average ten.
"""
import numpy as np

# 1. Geruso et al. 2023, Appendix Fig. A4 local-linear fit (monthly live-birth fecundability)
AGE_KNOTS = np.array([15, 17, 19, 20, 22, 25, 27, 30, 32, 35, 37, 40, 42, 45, 47, 50])
F_KNOTS = np.array([.045, .053, .059, .060, .058, .048, .042, .033, .027, .019, .014, .008, .005, .0025, .0012, .0003])

# 2. GSS married women, sex acts per year by age band
GSS_FREQ = [(25, 113), (30, 92), (35, 83), (40, 75), (45, 68), (99, 63)]

# 3. Wilcox 1995 day-specific probabilities, days -5..0
P_DAY = np.array([.10, .16, .14, .27, .31, .33])
WILCOX_2000 = [(1.0, .37), (0.5, .33), (1 / 7, .15)]


def cycle_raw(q, s):
    return 1 - np.prod(1 - np.minimum(q, 1)[..., None] * s * P_DAY, axis=-1)


def fit_wilcox():
    best = None
    for s in np.linspace(0.3, 3.0, 541):
        qs = np.array([w[0] for w in WILCOX_2000])
        tgt = np.array([w[1] for w in WILCOX_2000])
        raw = cycle_raw(qs, s)
        V = min((raw * tgt).sum() / (raw * raw).sum(), 1.0)
        err = ((V * raw - tgt) ** 2).sum()
        if best is None or err < best[0]:
            best = (err, s, V)
    return best[1], best[2]


S, V = fit_wilcox()


def cycle_p(q):
    return V * cycle_raw(np.asarray(q, float), S)


def f_geruso(age):
    return np.interp(age, AGE_KNOTS, F_KNOTS)


def q0(age):
    for upper, n in GSS_FREQ:
        if age < upper:
            return n / 365
    return GSS_FREQ[-1][1] / 365


def miscarriage_risk(age):
    return np.select([age < 30, age < 35, age < 40, age < 45], [.10, .12, .18, .33], .53)


WILCOX_AGE = 29        # approx. mean age of the NC Early Pregnancy Study women
LIVE_BIRTH_SHARE = .70  # 22% of hCG-detected conceptions lost early (Wilcox 1988) x 90% clinical survival


def monthly_f(age, per_week, mode="trying"):
    """Monthly probability of a conception that ends in a live birth.

    mode="geruso": Geruso's DHS levels taken literally (average married noncontracepting woman, typical frequency).
    mode="trying": Geruso's age shape, anchored to Wilcox's fecund couples trying to conceive at age 29.
    """
    q = per_week / 7
    if mode == "geruso":
        return f_geruso(age) * cycle_p(q) / cycle_p(q0(age))
    return LIVE_BIRTH_SHARE * cycle_p(q) * f_geruso(age) / f_geruso(WILCOX_AGE)


def simulate(marry_age, per_week, postpartum=6, n=20000, seed=0, end_age=50, mode="trying"):
    rng = np.random.default_rng(seed)
    months = int((end_age - marry_age) * 12)
    ages = marry_age + np.arange(months) / 12
    f = np.array([monthly_f(a, per_week, mode) for a in ages])
    loss = f * miscarriage_risk(ages) / (1 - miscarriage_risk(ages))
    busy = np.zeros(n, int)
    births = np.zeros(n, int)
    for t in range(months):
        free = busy == 0
        u = rng.random(n)
        lb = free & (u < f[t])
        mc = free & ~lb & (u < f[t] + loss[t])
        births += lb
        busy[lb] = 9 + postpartum
        busy[mc] = 4
        busy[~free] -= 1
    return births


def needed_freq(marry_age, target=10, postpartum=6, mode="trying"):
    """Sex acts per week (<= 7, daily) for mean births >= target; None if daily is not enough."""
    lo, hi = 0.25, 7.0
    if simulate(marry_age, hi, postpartum, n=8000, mode=mode).mean() < target:
        return None
    for _ in range(20):
        mid = (lo + hi) / 2
        if simulate(marry_age, mid, postpartum, n=8000, mode=mode).mean() >= target:
            hi = mid
        else:
            lo = mid
    return hi


HUTTERITE_ASFR = {20: .550, 25: .502, 30: .447, 35: .406, 40: .222, 45: .061}  # marital, 1921-30


def asfr(marry_age, per_week, postpartum, mode, n=20000):
    """Simulated births per woman-year by 5-year age band (for the Hutterite check)."""
    rng = np.random.default_rng(1)
    months = int((50 - marry_age) * 12)
    ages = marry_age + np.arange(months) / 12
    f = np.array([monthly_f(a, per_week, mode) for a in ages])
    r = miscarriage_risk(ages)
    loss = f * r / (1 - r)
    busy = np.zeros(n, int)
    bm = np.zeros(months)
    for t in range(months):
        free = busy == 0
        u = rng.random(n)
        lb = free & (u < f[t])
        mc = free & ~lb & (u < f[t] + loss[t])
        bm[t] = lb.mean()
        busy[lb] = 9 + postpartum
        busy[mc] = 4
        busy[~free] -= 1
    return {a: bm[(ages >= a) & (ages < a + 5)].sum() / 5 for a in HUTTERITE_ASFR}


if __name__ == "__main__":
    print(f"Wilcox fit: s={S:.3f} V={V:.3f}; cycle prob daily {cycle_p(1):.3f}, "
          f"alt days {cycle_p(.5):.3f}, weekly {cycle_p(1/7):.3f}\n")
    print("Validation: Hutterites (married ~20, ~2/wk assumed, 12-mo breastfeeding gap), TMFR 20-49")
    print(f"  actual {5*sum(HUTTERITE_ASFR.values()):.1f}", end="")
    for mode in ["geruso", "trying"]:
        print(f"   {mode}: {5*sum(asfr(20, 2, 12, mode).values()):.1f}", end="")
    print("\n")
    for mode in ["trying", "geruso"]:
        print(f"===== mode = {mode} =====")
        print("Monthly live-birth fecundability by age")
        for a in [20, 25, 30, 35, 40, 45]:
            print(f"  {a}: 1/wk {monthly_f(a,1,mode):.3f}  2/wk {monthly_f(a,2,mode):.3f}  "
                  f"4/wk {monthly_f(a,4,mode):.3f}  daily {monthly_f(a,7,mode):.3f}  "
                  f"(annual, daily: {1-(1-monthly_f(a,7,mode))**12:.0%})")
        freqs = [1, 2, 3, 4, 5, 7]
        for pp in [6, 12]:
            print(f"Mean live births (P >= 10) by sex acts per week, {pp}-month postpartum gap")
            print("marry  " + "".join(f"{x:>14}" for x in freqs))
            for m in [20, 25, 30]:
                row = []
                for x in freqs:
                    b = simulate(m, x, pp, mode=mode)
                    row.append(f"{b.mean():6.1f} ({(b >= 10).mean():4.0%})")
                print(f"{m:>5}  " + "".join(f"{r:>14}" for r in row))
        print("Sex acts/week needed to AVERAGE ten births")
        for pp in [3, 6, 12]:
            out = []
            for m in [20, 25, 30]:
                x = needed_freq(m, postpartum=pp, mode=mode)
                out.append(f"marry {m}: " + ("unreachable even daily" if x is None
                                              else f"{x:.1f}/wk (~{x*52*(45-m):,.0f} acts to 45)"))
            print(f"  postpartum {pp:>2} mo: " + "; ".join(out))
        print()
```

### `ten_children_chart.py`

```python
"""Chart: how much sex it takes to have ten children, and how few couples have that much.

Panel A: expected live births (marriage to 50) against sex acts per week, for a woman marrying at 20, 25 or 30,
from the simulation in ten_children_sex.py (Geruso et al. 2023 age shape anchored to Wilcox's fecund couples,
Wilcox day-specific frequency response, Magnus 2019 miscarriage time, 6-month postpartum gap; validated against
Hutterite marital fertility, 9.6 simulated vs 10.9 actual). 8,000 simulated women per point.

Panel B: how often married couples actually have sex. US: General Social Survey 1989-2024, SEXFREQ (past 12 months),
married respondents aged 18-49, weighted (WTSSALL, else WTSSPS). China: China Health and Family Life Survey
1999-2000 (CHFLS), item AX02, married respondents aged 20-64, weighted (WEIGHT0X): 1.8% report daily or more.
The GSS's top category is "4+ times a week" and has no daily option.

Writes ten_children_frequency.csv (panel A) next to this script and the chart to the Substack Notes folders.
Run: uv run --with matplotlib,pillow,fonttools,numpy,pandas,pyreadstat python notebooks/fertility/ten_children_chart.py
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).parent
sys.path.insert(0, str(HERE))
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402
import ten_children_sex as m  # noqa: E402

REPO = HERE.parents[1]
GSS = REPO / "notebooks/us_public_data/gss7224_r2.dta"
SN = Path.home() / "Desktop/Recent Projects/Substack Notes"
NAME = "ten_children_sex_frequency"
CHINA_DAILY = 1.8  # CHFLS married, weighted share reporting sex at least daily

# ---- panel A data
freqs = np.round(np.arange(0.5, 7.01, 0.25), 2)
rows = []
for age in [20, 25, 30]:
    for f in freqs:
        b = m.simulate(age, f, postpartum=6, n=8000)
        rows.append(dict(marry_age=age, per_week=f, mean_births=b.mean(), p_ten_plus=(b >= 10).mean()))
A = pd.DataFrame(rows)
A.to_csv(HERE / "ten_children_frequency.csv", index=False)
need25 = m.needed_freq(25)
need20 = m.needed_freq(20)

# ---- panel B data (GSS married 18-49)
g = pd.read_stata(GSS, columns=["sexfreq", "age", "marital", "wtssall", "wtssps"], convert_categoricals=False)
g = g[(g.marital == 1) & g.sexfreq.between(0, 6) & g.age.between(18, 49)]
g["w"] = g.wtssall.fillna(g.wtssps)
share = (g.groupby("sexfreq").w.sum() / g.w.sum() * 100).reindex(range(7), fill_value=0)
labels = ["Not at all", "Once or twice\na year", "Once a\nmonth", "2-3 times\na month", "Weekly",
          "2-3 times\na week", "4+ times\na week"]

# ---- chart
pb.apply()
fig = plt.figure(figsize=(12, 6.6))
gs = fig.add_gridspec(1, 2, width_ratios=[1.1, 1], wspace=0.55, left=0.06, right=0.97, top=0.78, bottom=0.17)
ax, bx = fig.add_subplot(gs[0]), fig.add_subplot(gs[1])

colors = {20: pb.NAVY, 25: pb.GRAYS[0], 30: pb.GRAYS[2]}
for age in [20, 25, 30]:
    d = A[A.marry_age == age]
    ax.plot(d.per_week, d.mean_births, color=colors[age], lw=2.4)
    y = d.mean_births.iloc[-1]
    ax.text(7.12, y, f"Married at {age}", va="center", fontsize=10.5, fontweight=700, color=pb.INK)
ax.axhline(10, color=pb.RED, lw=1.6, ls=(0, (4, 3)))
ax.text(2.2, 10.3, "Ten children", color=pb.INK, fontsize=10.5, fontweight=700)
for x, age in [(need20, 20), (need25, 25)]:
    ax.plot([x], [10], "o", color=pb.RED, ms=7, zorder=5)
ax.annotate(f"{need20:.1f}x a week", (need20, 10), xytext=(need20 + 0.15, 9.2), fontsize=9.5, color=pb.INK2)
ax.annotate(f"{need25:.1f}x a week", (need25, 10), xytext=(need25, 10.55), fontsize=9.5, color=pb.INK2,
            ha="center")
ax.text(4.5, 7.55, "Married at 30 never reaches ten,\neven with daily sex", fontsize=9.5, color=pb.INK2, ha="center")
ax.set_xlim(0.5, 7)
ax.set_xticks([1, 2, 3, 4, 5, 6, 7])
ax.set_xticklabels(["1", "2", "3", "4", "5", "6", "7\n(daily)"])
ax.set_ylim(0, 15)
ax.set_xlabel("Times a week a couple has sex, from marriage on")
ax.set_ylabel("Expected live births by age 50")
ax.set_title("A  Children by how often a couple has sex", loc="left", fontsize=12, fontweight=700, pad=10)
ax.spines[["top", "right"]].set_visible(False)

bar_colors = [pb.MUTE] * 6 + [pb.RED]
bx.barh(range(7), share.values, color=bar_colors, height=0.68)
for i, v in enumerate(share.values):
    bx.text(v + 0.6, i, f"{v:.0f}%", va="center", fontsize=10, fontweight=700, color=pb.INK)
bx.set_yticks(range(7))
bx.set_yticklabels(labels, fontsize=9.5)
bx.set_xlim(0, max(share.values) * 1.75)
bx.set_xticks([])
top_weekly = share.values[4:].sum()
bx.text(share.values[6] + 4.5, 6, f"Married at 25 needs {need25:.1f}x a week:\nat most the top {share.values[6]:.0f}%"
        f" of couples\n(China: {CHINA_DAILY:.1f}% report daily sex)", va="center", fontsize=9.5, color=pb.INK)
bx.annotate("", xy=(share.values[4:].max() + 9, 3.7), xytext=(share.values[4:].max() + 9, 6.35),
            arrowprops=dict(arrowstyle="-", color=pb.INK2, lw=1))
bx.text(share.values[4:].max() + 10, 4.6, f"Married at 20\nneeds weekly:\ntop {top_weekly:.0f}%",
        va="center", fontsize=9.5, color=pb.INK)
bx.set_title("B  How often married US adults aged 18-49 have sex", loc="left", fontsize=12, fontweight=700,
             pad=10)
bx.spines[["top", "right", "bottom"]].set_visible(False)
bx.grid(False)

fig.text(0.06, 0.94, "Ten children takes weekly sex if she marries at 20, and sex nearly every day at 25",
         fontsize=17, fontweight=700, color=pb.INK)
fig.text(0.06, 0.885, "Simulated couples who never use contraception, by her age at marriage. At 30, ten is out of "
         f"reach. Only {share.values[6]:.0f}% of married US adults under 50 have sex 4+ times a week.", fontsize=11.5, color=pb.INK2)
fig.text(0.06, 0.035, "Model: Geruso et al. (2023) age-fecundability curve, anchored to fecund couples trying to "
         "conceive (Wilcox et al. 1995, 2000); miscarriage by age (Magnus 2019);\n6 months postpartum before she can "
         "conceive again; no twins. Reproduces Hutterite fertility (9.6 simulated vs 10.9 actual). Sex frequency: "
         "GSS 1989-2024, married, weighted; CHFLS 1999-2000.", fontsize=8.5, color=pb.MUTED, va="bottom")

raw = SN / "Unwatermarked graphs" / f"{NAME}.png"
wm = SN / f"{NAME}_wm.png"
fig.savefig(raw, dpi=200, facecolor=pb.SURFACE)
print(raw, f"need20={need20:.2f} need25={need25:.2f}", share.round(1).to_dict())
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(raw), str(wm)], check=True)
```
