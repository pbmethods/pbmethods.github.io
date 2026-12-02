# How much socializing is enough? Isolation vs extra social time, GSS 1974-2024 and ATUS 2012-2021

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-02.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/socializing-dose/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `gss_social_freq.py`

```text
Frequency of social evenings vs happiness, GSS 1974-2024.

Data: GSS cumulative file (gss7224_r2.dta). Items SOCREL / SOCFREND / SOCOMMUN / SOCBAR: "How often do
you spend a social evening with relatives / friends who live outside the neighborhood / someone who
lives in your neighborhood / at a bar or tavern?" 1 almost daily, 2 once or twice a week, 3 several
times a month, 4 about once a month, 5 several times a year, 6 about once a year, 7 never.
'any_social' takes the most frequent of relatives, friends and neighbours.
Outcomes: HAPPY (very happy = 1 / not too happy = 1, linear probability models, percentage points).
Controls: age (cubic), sex, race, marital status, degree, log real family income (REALINC), year
fixed effects; a second spec adds self-rated health. Weight: WTSSALL (WTSSPS where WTSSALL missing).
Reference category: "several times a month". adj_pct = covariate-standardised % (everyone set to that
frequency, averaged over the sample). Cross-sectional: reverse causation and confounding
(extraversion, health, unemployment) are not removed.
```

### `atus_social_dose.py`

```text
Dose-response of daily social time on well-being, ATUS Well-Being Module.

Data: American Time Use Survey 2003-2024 (activity, who, respondent, roster, CPS files) joined to the
ATUS Well-Being Module (2010, 2012, 2013, 2021). Each respondent keeps a 24-hour diary of one day.

Exposures (minutes on the diary day):
  socializing  activity codes 1201xx-1202xx (socializing & communicating, attending/hosting social
               events) plus 1601xx (phone calls)
  with_nonhh   non-work minutes in the company of friends, non-household family, neighbours or
               other non-household people (who codes 40, 51-54, 56-58)
  with_anyone  non-work minutes with anyone (household members included); work = codes 05xxxx and
               who codes 55, 59-62 are not counted as social
Outcomes:
  cantril      Cantril ladder 0-10 (2012, 2013, 2021 only)
  net_affect   mean over the 3 randomly sampled diary episodes of happy minus mean(sad, stress), 0-6
               scales (a day-level measure of how the day felt)
Model: weighted OLS (module final weight WUFINLWGT), outcome ~ bins or a natural cubic spline of the
exposure + age (spline), sex, spouse present, number of children, labour-force status, education,
family income band, weekend/holiday diary day, year, work minutes. A second spec adds self-rated
health. The peak of the spline is bootstrapped (200 resamples).
Limitations: one diary day per person measures habitual social time with large noise (attenuates
slopes, blurs the peak); cross-sectional, so reverse causation (happier people socialise more) and
confounding (health, personality) are not removed.
```

### `social_dose_chart.py`

```text
How much socializing is enough? Isolation, not a lack of extra socializing, carries the happiness gap.

Run:  uv run --with pandas,statsmodels,patsy,matplotlib,pillow,fonttools python notebooks/socializing/social_dose_chart.py
(after gss_social_freq.py and atus_social_dose.py, which write the two CSVs this reads)

Panel A, GSS 1974-2024 (n = 39,908 adults): share saying they are "not too happy" (vs pretty/very happy), by how
often they spend a social evening with relatives, friends or neighbours (the most frequent of the three). Linear
probability model with age (cubic), sex, race, marital status, degree, log real family income and survey-year
fixed effects, WTSSALL weights; bars are covariate-standardised percentages (everyone set to that frequency,
averaged over the sample), whiskers 95% CIs (HC1) of the contrast with "several times a month".
Panel B, ATUS Well-Being Module 2012, 2013, 2021 (n = 27,640 adults with a Cantril ladder): difference in life
satisfaction (0-10 ladder) by minutes on the diary day spent, outside work, with friends, non-household family,
neighbours or other non-household people, relative to days with none. Weighted OLS (WUFINLWGT) with an age spline,
sex, spouse present, number of children, labour-force status, education, family income band, weekend/holiday,
year and work minutes; 95% CIs (HC1).
Both are cross-sectional: happier and healthier people socialize more, so neither panel is causal, and one diary
day is a noisy measure of a person's usual social time (which flattens panel B).
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/:
  social_dose.png
```

## Results

### `gss_social_freq.csv`

| x | spec | y | level | code | coef | lo | hi | share | adj_pct |
|---|---|---|---|---|---|---|---|---|---|
| any_social | base | very | almost daily | 1 | 4.225 | 2.453 | 5.997 | 16.099 | 34.433 |
| any_social | base | very | monthly | 4 | -3.114 | -4.877 | -1.350 | 13.385 | 27.095 |
| any_social | base | very | never | 7 | -3.390 | -8.137 | 1.357 | 1.043 | 26.819 |
| any_social | base | nottoo | several/month | 3 | 0.000 | 0.000 | 0.000 | 21.598 | 11.112 |
| any_social | base | nottoo | yearly | 6 | 10.813 | 7.061 | 14.565 | 1.646 | 21.925 |
| any_social | +health | very | 1-2x/week | 2 | 2.624 | 0.946 | 4.302 | 37.320 | 32.452 |
| any_social | +health | very | several/year | 5 | -5.665 | -8.117 | -3.213 | 8.399 | 24.163 |
| any_social | +health | nottoo | almost daily | 1 | -1.335 | -3.083 | 0.414 | 15.746 | 10.867 |
| any_social | +health | nottoo | monthly | 4 | 1.024 | -0.475 | 2.524 | 13.717 | 13.226 |
| any_social | +health | nottoo | never | 7 | 14.046 | 8.056 | 20.037 | 1.079 | 26.248 |
| socfrend | base | very | several/month | 3 | 0.000 | 0.000 | 0.000 | 20.057 | 32.956 |
| socfrend | base | very | yearly | 6 | -6.041 | -8.183 | -3.899 | 7.823 | 26.915 |
| socfrend | base | nottoo | 1-2x/week | 2 | 0.616 | -0.545 | 1.776 | 17.711 | 10.388 |
| socfrend | base | nottoo | several/year | 5 | 2.497 | 1.386 | 3.608 | 19.731 | 12.269 |
| socfrend | +health | very | almost daily | 1 | -0.476 | -4.152 | 3.200 | 3.323 | 32.165 |
| socfrend | +health | very | monthly | 4 | -2.086 | -4.011 | -0.161 | 22.056 | 30.555 |
| socfrend | +health | very | never | 7 | -4.330 | -6.788 | -1.872 | 9.219 | 28.311 |
| socfrend | +health | nottoo | several/month | 3 | 0.000 | 0.000 | 0.000 | 20.029 | 10.940 |
| socfrend | +health | nottoo | yearly | 6 | 3.125 | 1.148 | 5.102 | 8.011 | 14.065 |
| socrel | base | very | 1-2x/week | 2 | 1.749 | 0.166 | 3.333 | 25.529 | 33.800 |
| socrel | base | very | several/year | 5 | -4.219 | -5.885 | -2.552 | 18.217 | 27.832 |
| socrel | base | nottoo | almost daily | 1 | 0.151 | -1.370 | 1.672 | 10.453 | 10.348 |
| socrel | base | nottoo | monthly | 4 | 1.430 | 0.285 | 2.575 | 16.624 | 11.626 |
| socrel | base | nottoo | never | 7 | 11.279 | 8.932 | 13.626 | 3.740 | 21.475 |
| socrel | +health | very | several/month | 3 | 0.000 | 0.000 | 0.000 | 18.440 | 31.531 |
| socrel | +health | very | yearly | 6 | -7.749 | -10.286 | -5.213 | 7.193 | 23.782 |
| socrel | +health | nottoo | 1-2x/week | 2 | -0.914 | -2.193 | 0.364 | 25.109 | 10.259 |
| socrel | +health | nottoo | several/year | 5 | 1.956 | 0.476 | 3.437 | 18.622 | 13.130 |
| socommun | base | very | almost daily | 1 | 2.137 | -0.604 | 4.879 | 4.922 | 34.980 |
| socommun | base | very | monthly | 4 | -0.199 | -2.265 | 1.866 | 14.787 | 32.643 |
| socommun | base | very | never | 7 | -4.588 | -6.404 | -2.771 | 28.796 | 28.255 |
| socommun | base | nottoo | several/month | 3 | 0.000 | 0.000 | 0.000 | 11.450 | 9.690 |
| socommun | base | nottoo | yearly | 6 | 2.086 | 0.639 | 3.534 | 10.147 | 11.776 |
| socommun | +health | very | 1-2x/week | 2 | 1.322 | -1.120 | 3.763 | 15.886 | 33.560 |
| socommun | +health | very | several/year | 5 | -2.854 | -5.428 | -0.280 | 13.822 | 29.384 |
| socommun | +health | nottoo | almost daily | 1 | 2.036 | -0.611 | 4.682 | 4.795 | 12.250 |
| socommun | +health | nottoo | monthly | 4 | 1.171 | -0.402 | 2.744 | 14.772 | 11.385 |
| socommun | +health | nottoo | never | 7 | 4.286 | 2.778 | 5.795 | 28.871 | 14.500 |
| socbar | base | very | several/month | 3 | 0.000 | 0.000 | 0.000 | 7.571 | 29.904 |
| socbar | base | very | yearly | 6 | -2.810 | -5.122 | -0.498 | 12.709 | 27.094 |
| socbar | base | nottoo | 1-2x/week | 2 | 0.210 | -1.677 | 2.096 | 7.279 | 11.157 |
| socbar | base | nottoo | several/year | 5 | 0.397 | -1.289 | 2.082 | 13.385 | 11.343 |
| socbar | +health | very | almost daily | 1 | 2.472 | -3.330 | 8.274 | 1.142 | 31.430 |
| socbar | +health | very | monthly | 4 | 0.509 | -2.379 | 3.398 | 10.934 | 29.467 |
| socbar | +health | very | never | 7 | 4.495 | 2.011 | 6.979 | 46.756 | 33.453 |
| socbar | +health | nottoo | several/month | 3 | 0.000 | 0.000 | 0.000 | 7.461 | 12.786 |
| socbar | +health | nottoo | yearly | 6 | -0.000 | -2.294 | 2.294 | 12.709 | 12.786 |

_Every 3th row of 140 shown; full file: [gss_social_freq.csv](gss_social_freq.csv)._

### `atus_social_dose_bins.csv`

| y | x | spec | bin | coef | lo | hi | n |
|---|---|---|---|---|---|---|---|
| cantril | socializing | base | 0 | 0.000 | 0.000 | 0.000 | 15899 |
| cantril | socializing | base | 31-60 | -0.006 | -0.123 | 0.111 | 2326 |
| cantril | socializing | base | 121-180 | 0.155 | 0.022 | 0.289 | 1555 |
| cantril | socializing | base | 241-360 | 0.116 | -0.089 | 0.321 | 940 |
| cantril | socializing | base | 480+ | 0.270 | -0.136 | 0.676 | 210 |
| cantril | socializing | +health | 1-30 | 0.009 | -0.088 | 0.105 | 2796 |
| cantril | socializing | +health | 61-120 | 0.040 | -0.056 | 0.136 | 2597 |
| cantril | socializing | +health | 181-240 | 0.191 | 0.017 | 0.366 | 956 |
| cantril | socializing | +health | 361-480 | -0.035 | -0.282 | 0.212 | 361 |
| cantril | with_nonhh | base | 0 | 0.000 | 0.000 | 0.000 | 13375 |
| cantril | with_nonhh | base | 31-60 | -0.021 | -0.176 | 0.135 | 1274 |
| cantril | with_nonhh | base | 121-180 | 0.154 | 0.028 | 0.280 | 1781 |
| cantril | with_nonhh | base | 241-360 | 0.156 | 0.031 | 0.281 | 2394 |
| cantril | with_nonhh | base | 480+ | 0.268 | 0.144 | 0.392 | 2371 |
| cantril | with_nonhh | +health | 1-30 | -0.059 | -0.200 | 0.082 | 1157 |
| cantril | with_nonhh | +health | 61-120 | 0.050 | -0.055 | 0.154 | 2134 |
| cantril | with_nonhh | +health | 181-240 | -0.017 | -0.151 | 0.117 | 1632 |
| cantril | with_nonhh | +health | 361-480 | 0.219 | 0.089 | 0.349 | 1522 |
| cantril | with_anyone | base | 0 | 0.000 | 0.000 | 0.000 | 4112 |
| cantril | with_anyone | base | 31-60 | -0.131 | -0.335 | 0.072 | 785 |
| cantril | with_anyone | base | 121-180 | 0.062 | -0.083 | 0.206 | 1778 |
| cantril | with_anyone | base | 241-360 | 0.122 | -0.004 | 0.249 | 3846 |
| cantril | with_anyone | base | 480+ | 0.305 | 0.177 | 0.433 | 9877 |
| cantril | with_anyone | +health | 1-30 | -0.181 | -0.383 | 0.020 | 679 |
| cantril | with_anyone | +health | 61-120 | 0.039 | -0.108 | 0.185 | 1592 |
| cantril | with_anyone | +health | 181-240 | 0.018 | -0.119 | 0.156 | 1992 |
| cantril | with_anyone | +health | 361-480 | 0.066 | -0.071 | 0.203 | 2979 |
| net_affect | socializing | base | 0 | 0.000 | 0.000 | 0.000 | 22707 |
| net_affect | socializing | base | 31-60 | 0.071 | -0.031 | 0.173 | 3335 |
| net_affect | socializing | base | 121-180 | 0.239 | 0.121 | 0.356 | 2217 |
| net_affect | socializing | base | 241-360 | 0.301 | 0.134 | 0.467 | 1362 |
| net_affect | socializing | base | 480+ | 0.560 | 0.243 | 0.878 | 300 |
| net_affect | socializing | +health | 1-30 | -0.050 | -0.139 | 0.039 | 4229 |
| net_affect | socializing | +health | 61-120 | 0.091 | 0.001 | 0.181 | 3789 |
| net_affect | socializing | +health | 181-240 | 0.058 | -0.099 | 0.216 | 1344 |
| net_affect | socializing | +health | 361-480 | 0.212 | -0.024 | 0.447 | 534 |
| net_affect | with_nonhh | base | 0 | 0.000 | 0.000 | 0.000 | 18711 |
| net_affect | with_nonhh | base | 31-60 | -0.024 | -0.151 | 0.104 | 1873 |
| net_affect | with_nonhh | base | 121-180 | 0.164 | 0.055 | 0.273 | 2663 |
| net_affect | with_nonhh | base | 241-360 | 0.302 | 0.203 | 0.401 | 3540 |
| net_affect | with_nonhh | base | 480+ | 0.586 | 0.488 | 0.683 | 3602 |
| net_affect | with_nonhh | +health | 1-30 | -0.134 | -0.276 | 0.008 | 1751 |
| net_affect | with_nonhh | +health | 61-120 | 0.094 | -0.003 | 0.190 | 3117 |
| net_affect | with_nonhh | +health | 181-240 | 0.135 | 0.026 | 0.245 | 2322 |
| net_affect | with_nonhh | +health | 361-480 | 0.336 | 0.213 | 0.458 | 2238 |
| net_affect | with_anyone | base | 0 | 0.000 | 0.000 | 0.000 | 5680 |
| net_affect | with_anyone | base | 31-60 | 0.026 | -0.165 | 0.216 | 1085 |
| net_affect | with_anyone | base | 121-180 | 0.405 | 0.272 | 0.537 | 2506 |
| net_affect | with_anyone | base | 241-360 | 0.580 | 0.467 | 0.693 | 5645 |
| net_affect | with_anyone | base | 480+ | 0.857 | 0.741 | 0.973 | 14470 |
| net_affect | with_anyone | +health | 1-30 | 0.231 | 0.048 | 0.414 | 1014 |
| net_affect | with_anyone | +health | 61-120 | 0.318 | 0.181 | 0.455 | 2268 |
| net_affect | with_anyone | +health | 181-240 | 0.448 | 0.322 | 0.574 | 2834 |
| net_affect | with_anyone | +health | 361-480 | 0.562 | 0.440 | 0.684 | 4315 |

_Every 2th row of 108 shown; full file: [atus_social_dose_bins.csv](atus_social_dose_bins.csv)._

## Notes and caveats

# Caveats: how much socializing is enough?

- **Correlational.** Both datasets are cross-sectional. Happier, healthier and more extraverted people socialize
  more, and depression or illness cuts social life, so the gaps are not the causal effect of socializing. Adding
  self-rated health as a control barely changes either panel.
- **Panel A (GSS) frequencies are self-reported** on a 7-point scale ("almost every day" to "never") about social
  *evenings*, not total social time. Only about 2.6% of adults are in the yearly/never groups, so those
  estimates are the least precise. "Never" is noisy enough that its "very happy" share is not lower than "yearly".
- **Panel B (ATUS) uses one diary day per person.** A single day is a noisy measure of someone's usual social life,
  which flattens the curve and blurs any peak. Social time counts non-work activities with friends, non-household
  family, neighbours and other non-household people. Time with a spouse or children at home is excluded.
- **Mood vs life satisfaction.** Same-day mood (happy minus sad/stressed in three random moments) rises much more
  steeply with social time than the life-satisfaction ladder does, but part of that is mechanical because social
  moments themselves get rated happier. Restricted to non-social moments, the mood gain is small and appears
  only after about 4 hours.
- **Averages.** Introverts and extraverts may have different curves. These data do not test personality.
- **Literature agrees on shape, not a number.** Ren, Stavrova & Loh (2022, JPSP; six studies, n = 161,836) find
  diminishing returns, not an inverted U. Gallup (Rath & Harter) puts the good-day benchmark near six hours a
  day, but counts work, phone and email.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `gss_social_freq.py`

```python
"""Frequency of social evenings vs happiness, GSS 1974-2024.

Data: GSS cumulative file (gss7224_r2.dta). Items SOCREL / SOCFREND / SOCOMMUN / SOCBAR: "How often do
you spend a social evening with relatives / friends who live outside the neighborhood / someone who
lives in your neighborhood / at a bar or tavern?" 1 almost daily, 2 once or twice a week, 3 several
times a month, 4 about once a month, 5 several times a year, 6 about once a year, 7 never.
'any_social' takes the most frequent of relatives, friends and neighbours.
Outcomes: HAPPY (very happy = 1 / not too happy = 1, linear probability models, percentage points).
Controls: age (cubic), sex, race, marital status, degree, log real family income (REALINC), year
fixed effects; a second spec adds self-rated health. Weight: WTSSALL (WTSSPS where WTSSALL missing).
Reference category: "several times a month". adj_pct = covariate-standardised % (everyone set to that
frequency, averaged over the sample). Cross-sectional: reverse causation and confounding
(extraversion, health, unemployment) are not removed.
"""
import numpy as np, pandas as pd, statsmodels.formula.api as smf
from pathlib import Path

D = Path(__file__).resolve().parents[1] / "us_public_data"
cols = ["year", "socrel", "socfrend", "socommun", "socbar", "happy", "age", "sex", "race", "marital",
        "degree", "realinc", "health", "wtssall", "wtssps"]
g = pd.read_stata(D/"gss7224_r2.dta", columns=cols, convert_categoricals=False)
for c in cols:
    g[c] = pd.to_numeric(g[c], errors="coerce")
g = g[g.happy.between(1, 3)]
for c in ["socrel", "socfrend", "socommun", "socbar"]:
    g[c] = g[c].where(g[c].between(1, 7))
g["any_social"] = g[["socrel", "socfrend", "socommun"]].min(axis=1, skipna=False)
g["very"] = (g.happy == 1) * 100.0
g["nottoo"] = (g.happy == 3) * 100.0
g["linc"] = np.log(g.realinc.clip(lower=1000))
g["w"] = g.wtssall.fillna(g.wtssps)
g["w"] = g.w / g.w.mean()
LAB = {1: "almost daily", 2: "1-2x/week", 3: "several/month", 4: "monthly", 5: "several/year",
       6: "yearly", 7: "never"}
CTRL = "age + I(age**2) + I(age**3) + C(sex) + C(race) + C(marital) + C(degree) + linc + C(year)"

out = []
for x in ["any_social", "socfrend", "socrel", "socommun", "socbar"]:
    for spec, extra in [("base", ""), ("+health", " + C(health)")]:
        d = g.dropna(subset=[x, "age", "sex", "race", "marital", "degree", "linc", "w"] +
                     (["health"] if extra else []))
        d = d.assign(**{x: d[x].astype(int)})
        if extra:
            d = d[d.health.between(1, 4)]
        print(f"\n== {x} [{spec}] n={len(d)}")
        for y in ["very", "nottoo"]:
            m = smf.wls(f"{y} ~ C({x}, Treatment(3)) + {CTRL}{extra}", d, weights=d.w).fit(cov_type="HC1")
            for k in range(1, 8):
                t = f"C({x}, Treatment(3))[T.{k}]"
                c, lo, hi = (0, 0, 0) if k == 3 else (m.params[t], *m.conf_int().loc[t])
                share = np.average(d[x] == k, weights=d.w) * 100
                adj = np.average(m.predict(d.assign(**{x: k})), weights=d.w)  # everyone set to level k
                out.append(dict(x=x, spec=spec, y=y, level=LAB[k], code=k, coef=c, lo=lo, hi=hi, share=share,
                                adj_pct=adj))
        t = pd.DataFrame([r for r in out if r["x"] == x and r["spec"] == spec])
        print(t.pivot_table(index="level", columns="y", values="coef", sort=False)
              .join(t.drop_duplicates("level").set_index("level")[["share"]]).round(1).to_string())
pd.DataFrame(out).to_csv(Path(__file__).resolve().parent/"gss_social_freq.csv", index=False)
```

### `atus_social_dose.py`

```python
"""Dose-response of daily social time on well-being, ATUS Well-Being Module.

Data: American Time Use Survey 2003-2024 (activity, who, respondent, roster, CPS files) joined to the
ATUS Well-Being Module (2010, 2012, 2013, 2021). Each respondent keeps a 24-hour diary of one day.

Exposures (minutes on the diary day):
  socializing  activity codes 1201xx-1202xx (socializing & communicating, attending/hosting social
               events) plus 1601xx (phone calls)
  with_nonhh   non-work minutes in the company of friends, non-household family, neighbours or
               other non-household people (who codes 40, 51-54, 56-58)
  with_anyone  non-work minutes with anyone (household members included); work = codes 05xxxx and
               who codes 55, 59-62 are not counted as social
Outcomes:
  cantril      Cantril ladder 0-10 (2012, 2013, 2021 only)
  net_affect   mean over the 3 randomly sampled diary episodes of happy minus mean(sad, stress), 0-6
               scales (a day-level measure of how the day felt)
Model: weighted OLS (module final weight WUFINLWGT), outcome ~ bins or a natural cubic spline of the
exposure + age (spline), sex, spouse present, number of children, labour-force status, education,
family income band, weekend/holiday diary day, year, work minutes. A second spec adds self-rated
health. The peak of the spline is bootstrapped (200 resamples).
Limitations: one diary day per person measures habitual social time with large noise (attenuates
slopes, blurs the peak); cross-sectional, so reverse causation (happier people socialise more) and
confounding (health, personality) are not removed.
"""
import numpy as np, pandas as pd, statsmodels.formula.api as smf
from pathlib import Path

D = Path(__file__).resolve().parents[1] / "us_public_data"
OUT = Path(__file__).resolve().parent

wb = pd.concat([pd.read_csv(D/"atus_wb/wbresp_1013/wbresp_1013.dat"),
                pd.read_csv(D/"atus_wb/wbresp-2021/wbresp_2021.dat")])
ids = set(wb.TUCASEID)
wa = pd.concat([pd.read_csv(D/"atus_wb/wbact_1013/wbact_1013.dat"),
                pd.read_csv(D/"atus_wb/wbact-2021/wbact_2021.dat")])

act = pd.read_csv(D/"atus_0324/atusact-0324/atusact_0324.dat",
                  usecols=["TUCASEID", "TUACTIVITY_N", "TUACTDUR24", "TRCODEP"])
act = act[act.TUCASEID.isin(ids)]
who = pd.read_csv(D/"atus_0324/atuswho-0324/atuswho_0324.dat")
who = who[who.TUCASEID.isin(ids)]
resp = pd.read_csv(D/"atus_0324/atusresp-0324/atusresp_0324.dat",
                   usecols=["TUCASEID", "TUYEAR", "TUDIARYDAY", "TRCHILDNUM", "TRSPPRES", "TELFS", "TRHOLIDAY"])
rost = pd.read_csv(D/"atus_0324/atusrost-0324/atusrost_0324.dat", usecols=["TUCASEID", "TULINENO", "TEAGE", "TESEX"])
rost = rost[rost.TULINENO == 1].drop(columns="TULINENO")
cps = pd.read_csv(D/"atus_0324/atuscps-0324/atuscps_0324.dat", usecols=["TUCASEID", "TULINENO", "HEFAMINC", "PEEDUCA"])
cps = cps[cps.TULINENO == 1].drop(columns="TULINENO")

code = act.TRCODEP
act["work"] = (code // 10000 == 5)
act["soc"] = code.between(120100, 120299) | (code // 100 == 1601)
w = who.assign(nonhh=who.TUWHO_CODE.isin([40, 51, 52, 53, 54, 56, 57, 58]),
               anyone=who.TUWHO_CODE.isin(list(range(20, 31)) + [40, 51, 52, 53, 54, 56, 57, 58]))
w = w.groupby(["TUCASEID", "TUACTIVITY_N"])[["nonhh", "anyone"]].any().reset_index()
act = act.merge(w, on=["TUCASEID", "TUACTIVITY_N"], how="left").fillna({"nonhh": False, "anyone": False})
dur = act.TUACTDUR24
day = pd.DataFrame({
    "TUCASEID": act.TUCASEID,
    "socializing": dur * act.soc,
    "with_nonhh": dur * (act.nonhh & ~act.work),
    "with_anyone": dur * (act.anyone & ~act.work),
    "work_min": dur * act.work,
}).groupby("TUCASEID").sum().reset_index()

wa = wa[(wa.WUHAPPY >= 0) & (wa.WUSAD >= 0) & (wa.WUSTRESS >= 0)]
wa["net"] = wa.WUHAPPY - (wa.WUSAD + wa.WUSTRESS) / 2
aff = wa.groupby("TUCASEID").agg(net_affect=("net", "mean"), happy=("WUHAPPY", "mean")).reset_index()

df = (wb[["TUCASEID", "WECANTRIL", "WEGENHTH", "WUFINLWGT"]]
      .merge(day, on="TUCASEID").merge(resp, on="TUCASEID").merge(rost, on="TUCASEID")
      .merge(cps, on="TUCASEID").merge(aff, on="TUCASEID", how="left"))
df["cantril"] = df.WECANTRIL.where(df.WECANTRIL >= 0)
df["health"] = df.WEGENHTH.where(df.WEGENHTH > 0)
df["weekend"] = (df.TUDIARYDAY.isin([1, 7]) | (df.TRHOLIDAY == 1)).astype(int)
df["inc"] = df.HEFAMINC.where(df.HEFAMINC > 0, 0)
df["educ"] = pd.cut(df.PEEDUCA, [0, 38, 39, 42, 43, 99], labels=["<HS", "HS", "some", "BA", "grad"])
df["w"] = df.WUFINLWGT / df.WUFINLWGT.mean()
df = df[df.TEAGE >= 18]

CTRL = ("cr(TEAGE, df=4) + C(TESEX) + C(TRSPPRES) + TRCHILDNUM + C(TELFS) + C(educ) + C(inc) + weekend"
        " + C(TUYEAR) + work_min")
BINS = [-1, 0, 30, 60, 120, 180, 240, 360, 480, 2000]
LAB = ["0", "1-30", "31-60", "61-120", "121-180", "181-240", "241-360", "361-480", "480+"]
GRID = np.arange(0, 601, 10)


def binned(y, x, data, extra=""):
    d = data.dropna(subset=[y]).copy()
    d["b"] = pd.cut(d[x], BINS, labels=LAB)
    m = smf.wls(f"{y} ~ C(b, Treatment('0')) + {CTRL}{extra}", d, weights=d.w).fit(cov_type="HC1")
    rows = [("0", 0.0, 0.0, 0.0, int((d.b == "0").sum()))]
    for l in LAB[1:]:
        k = f"C(b, Treatment('0'))[T.{l}]"
        rows.append((l, m.params[k], *m.conf_int().loc[k], int((d.b == l).sum())))
    return pd.DataFrame(rows, columns=["bin", "coef", "lo", "hi", "n"])


def spline_peak(y, x, data, extra="", boot=200, seed=0):
    d = data.dropna(subset=[y]).copy()
    d[x] = d[x].clip(upper=600)
    f = f"{y} ~ cr({x}, df=5) + {CTRL}{extra}"

    def peak(dd):
        m = smf.wls(f, dd, weights=dd.w).fit()
        g = dd.iloc[[0] * len(GRID)].copy(); g[x] = GRID
        p = m.predict(g).values
        return GRID[p.argmax()], p - p[0]
    pk, curve = peak(d)
    rng = np.random.default_rng(seed)
    bs = [peak(d.sample(len(d), replace=True, random_state=rng.integers(1e9)))[0] for _ in range(boot)]
    return pk, np.percentile(bs, [5, 95]), curve


if __name__ == "__main__":
    res = []
    print(f"N adults: {len(df)}  with Cantril: {df.cantril.notna().sum()}  with affect: {df.net_affect.notna().sum()}")
    print(df[["socializing", "with_nonhh", "with_anyone"]].describe(percentiles=[.25, .5, .75, .9]).round(0))
    for y in ["cantril", "net_affect"]:
        for x in ["socializing", "with_nonhh", "with_anyone"]:
            for spec, extra in [("base", ""), ("+health", " + C(health)")]:
                b = binned(y, x, df, extra)
                pk, ci, curve = spline_peak(y, x, df, extra, boot=100)
                print(f"\n== {y} ~ {x} [{spec}]  spline peak {pk} min (90% boot {ci[0]:.0f}-{ci[1]:.0f}); "
                      f"gain at peak {curve.max():.3f}, at 600 {curve[-1]:.3f}")
                print(b.round(3).to_string(index=False))
                b.insert(0, "spec", spec); b.insert(0, "x", x); b.insert(0, "y", y)
                res.append(b)
    pd.concat(res).to_csv(OUT/"atus_social_dose_bins.csv", index=False)
```

### `social_dose_chart.py`

```python
"""How much socializing is enough? Isolation, not a lack of extra socializing, carries the happiness gap.

Run:  uv run --with pandas,statsmodels,patsy,matplotlib,pillow,fonttools python notebooks/socializing/social_dose_chart.py
(after gss_social_freq.py and atus_social_dose.py, which write the two CSVs this reads)

Panel A, GSS 1974-2024 (n = 39,908 adults): share saying they are "not too happy" (vs pretty/very happy), by how
often they spend a social evening with relatives, friends or neighbours (the most frequent of the three). Linear
probability model with age (cubic), sex, race, marital status, degree, log real family income and survey-year
fixed effects, WTSSALL weights; bars are covariate-standardised percentages (everyone set to that frequency,
averaged over the sample), whiskers 95% CIs (HC1) of the contrast with "several times a month".
Panel B, ATUS Well-Being Module 2012, 2013, 2021 (n = 27,640 adults with a Cantril ladder): difference in life
satisfaction (0-10 ladder) by minutes on the diary day spent, outside work, with friends, non-household family,
neighbours or other non-household people, relative to days with none. Weighted OLS (WUFINLWGT) with an age spline,
sex, spouse present, number of children, labour-force status, education, family income band, weekend/holiday,
year and work minutes; 95% CIs (HC1).
Both are cross-sectional: happier and healthier people socialize more, so neither panel is causal, and one diary
day is a noisy measure of a person's usual social time (which flattens panel B).
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/:
  social_dose.png
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED, GRID, SURFACE = pb.INK, pb.INK2, pb.MUTED, pb.GRID, pb.SURFACE

GSS_LAB = ["Almost\ndaily", "1–2×\na week", "Several×\na month", "About\nmonthly", "Several×\na year",
           "About\nyearly", "Never"]
ATUS_LAB = ["None", "<½h", "½–1h", "1–2h", "2–3h", "3–4h", "4–6h", "6–8h", "8h+"]

FOOTNOTE = (
    "A: General Social Survey 1974–2024, n = 39,908 adults. \"How often do you spend a social evening with relatives / "
    "friends outside the neighborhood / someone in your neighborhood?\"; the most frequent of the three.\nAdjusted for "
    "age, sex, race, marital status, education, family income and survey year; whiskers are 95% CIs vs \"several "
    "times a month\". Below each bar: share of adults at that frequency.\n"
    "B: American Time Use Survey Well-Being Module 2012, 2013, 2021, n = 27,640 adults. Non-work time on the diary day "
    "with friends, family outside the household, neighbours or other non-household people;\nlife satisfaction on the "
    "0–10 Cantril ladder, vs days with none. Same kinds of controls plus children, employment, weekend and hours worked. "
    "Correlational: happier, healthier people also socialize more."
)


def main():
    g = pd.read_csv(HERE / "gss_social_freq.csv")
    g = g[(g.x == "any_social") & (g.spec == "base") & (g.y == "nottoo")].sort_values("code")
    a = pd.read_csv(HERE / "atus_social_dose_bins.csv")
    a = a[(a.y == "cantril") & (a.x == "with_nonhh") & (a.spec == "base")]

    fig = plt.figure(figsize=(13.5, 7.2), facecolor=SURFACE)
    gs = fig.add_gridspec(1, 2, width_ratios=[1, 1.08], wspace=0.16, left=0.055, right=0.985, top=0.74, bottom=0.27)
    ax, bx = fig.add_subplot(gs[0]), fig.add_subplot(gs[1])

    # --- A: GSS, % not too happy by social-evening frequency
    xs = range(len(g))
    cols = [pb.RED if c >= 6 else pb.MUTE for c in g.code]
    ax.bar(xs, g.adj_pct, width=0.66, color=cols)
    half = (g.hi - g.lo) / 2
    ax.errorbar(xs, g.adj_pct, yerr=half.where(g.code != 3, 0), fmt="none", ecolor=INK2, elinewidth=1, capsize=0)
    for x, v, h, s in zip(xs, g.adj_pct, half, g.share):
        ax.text(x, v + h + 0.8, f"{v:.0f}%", ha="center", fontsize=12.5, fontweight="bold", color=INK)
        ax.text(x, -3.6, f"{s:.0f}%" if s >= 1.5 else f"{s:.1f}%", ha="center", va="top", fontsize=9, color=MUTED)
    ax.set_xticks(list(xs))
    ax.set_xticklabels(GSS_LAB, fontsize=10, color=INK)
    ax.tick_params(axis="x", pad=4)
    ax.set_ylim(0, 35)
    ax.set_yticks([0, 10, 20, 30])
    ax.set_yticklabels(["0%", "10%", "20%", "30%"], fontsize=10)
    ax.set_title("A   Share \"not too happy\", by how often they spend a social evening with\n"
                 "      friends, relatives or neighbours", fontsize=11.5, color=INK, loc="left", pad=12,
                 fontweight="bold", x=-0.07)
    ax.annotate("Several evenings a month already\ngets nearly all of the benefit", xy=(2, 12.5), xytext=(2.6, 24),
                fontsize=10, color=INK2, ha="left", arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))

    # --- B: ATUS, life satisfaction by daily minutes with non-household people
    xs = range(len(a))
    bx.axhline(0, color=INK2, linewidth=1)
    bx.errorbar(xs, a.coef, yerr=[a.coef - a.lo, a.hi - a.coef], fmt="o", color=pb.NAVY, ecolor=pb.NAVY_RAMP[0],
                elinewidth=2, markersize=8, capsize=0, markeredgecolor=SURFACE, markeredgewidth=1.5)
    for x, v, hi in zip(xs, a.coef, a.hi):
        if x:
            bx.text(x, hi + 0.03, f"{v:+.2f}", ha="center", fontsize=11, fontweight="bold", color=INK)
    bx.set_xticks(list(xs))
    bx.set_xticklabels(ATUS_LAB, fontsize=10, color=INK)
    bx.set_ylim(-0.3, 0.55)
    bx.set_yticks([-0.2, 0, 0.2, 0.4])
    bx.set_yticklabels(["−0.2", "0", "+0.2", "+0.4"], fontsize=10)
    bx.set_xlabel("Time with friends and family outside the household that day (excluding work)", fontsize=10,
                  color=INK2, labelpad=8)
    bx.set_title("B   Life satisfaction (0–10) vs days with no time with friends or family,\n"
                 "      by time spent with them that day", fontsize=11.5, color=INK, loc="left", pad=12,
                 fontweight="bold", x=-0.07)
    bx.annotate("No point where more\nstarts to hurt", xy=(8, 0.38), xytext=(5.6, 0.45), fontsize=10, color=INK2,
                ha="left", va="bottom", arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))

    fig.text(0.025, 0.93, "The happiness cost of socializing too little is mostly the cost of isolation", fontsize=18,
             fontweight="bold", color=INK)
    fig.text(0.025, 0.885, "Americans who get a social evening with friends, family or neighbours only once a year or "
             "never are about twice as likely to say they're \"not too happy\".\nAbove a few evenings a month the extra "
             "gain is small, and even very social days show no downside.", fontsize=11, color=INK2, va="top")
    fig.text(0.025, 0.03, FOOTNOTE, fontsize=7.8, color=MUTED, linespacing=1.55)

    out = NOTES / "Unwatermarked graphs" / "social_dose.png"
    out.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(out, dpi=200, facecolor=SURFACE)
    plt.close(fig)
    wm = NOTES / (out.stem + "_wm.png")
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)], check=True)
    print(out, wm, sep="\n")


if __name__ == "__main__":
    main()
```
