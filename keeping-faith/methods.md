# Who still attends weekly after being raised on weekly services

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2027-01-01.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/keeping-faith/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `rls_retention.py`

```text
Share of US adults raised attending weekly who did not keep the faith, by birth decade (Pew RLS 2023-24).

Run:  uv run --with pandas,pyreadstat python notebooks/keep_faith/rls_retention.py   -> rls_retention.csv
Headline definition: "keeping the faith" = attending weekly or more as an adult, like the parents; the headline
outcome is therefore "not weekly". The other outcomes are secondary.

Base: raised in a religion (FRMREL not unaffiliated/refused), CHATTEND = weekly or more when growing up. "Devout home"
additionally needs religion very important to the family (CHIMPREL_B = 1). Childhood attendance is the respondent's own,
recalled as an adult; it stands in for parents' attendance. Outcomes now: unaffiliated (CURREL); different religion
(CURREL differs from FRMREL, Protestant counted as one family); seldom/never attends in person; not weekly in person.
"Not weekly" is also split into people with no religion now and people who still have one; the two add up to it.
Data: Pew Religious Landscape Study 2023-24 public use file, 36,908 US adults, full-sample weight WEIGHT. Every figure
is a weighted share. 95% intervals use the 500 Rao-Wu bootstrap replicate weights (mean squared deviation from the
full-sample estimate), or the Kish effective-sample-size formula where that is wider. The public file gives birth
decade, not birth year, so Zennials (about 1993-98) fall inside "1990s" and cannot be separated.
```

### `extract_nlsy97.py`

```text
Pull parent attendance (1997, parent-reported) and child's adult attendance from the NLSY97 zip into
us_public_data/nlsy/nlsy97_religion_extract.parquet. Run: uv run --with pandas,pyarrow python extract_nlsy97.py
```

### `nlsy97_retention.py`

```text
Attendance at ages ~30-35 (2015) of NLSY97 children (born 1980-84) by their parent's own attendance in 1997.

Run extract_nlsy97.py first, then: uv run --with pandas,pyarrow python notebooks/keep_faith/nlsy97_retention.py
Headline definition: "keeping the faith" = attending weekly or more as an adult, like the parents; the headline
outcome is therefore "not weekly". The other outcomes are secondary.

The responding parent reported in 1997 how often they (R05524) and their spouse/partner (R05559) attended in the past
year. Child's own attendance is YSAQ-282A, 2000-2011 and 2015. Weekly = codes 6-8 (once a week or more). Weight
SAMPLING_WEIGHT_CC 2015. Intervals use the Kish effective sample size; siblings share households, so slightly narrow.
```

### `keep_faith_chart.py`

```text
Chart: people raised attending religious services weekly who do not attend weekly as adults.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/keep_faith/keep_faith_chart.py
Data: rls_retention.csv (rls_retention.py, Pew Religious Landscape Study 2023-24) and nlsy97_retention.csv
  (extract_nlsy97.py then nlsy97_retention.py, National Longitudinal Survey of Youth 1997). Their docstrings hold the
  full method.
Panel A: by birth decade, the weighted share of adults raised in a religion and attending weekly or more as children who
  now attend less than weekly in person, split into those with no religion now and those who still have one.
Panel B: the same "not weekly" share by kind of upbringing. Pew rows pool people born in the 1980s and 1990s; NLSY97
  rows are people born 1980-84, asked in 2015, grouped by what the parent reported in 1997. Lines are 95% intervals.
Writes keep_faith_wm.png to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/.
```

## Results

### `nlsy97_retention.csv`

| year | parent | outcome | n | share | lo | hi |
|---|---|---|---|---|---|---|
| 2002 | parent weekly+ | weekly+ | 2645 | 0.337 | 0.317 | 0.356 |
| 2002 | parent weekly+ | not weekly | 2645 | 0.663 | 0.644 | 0.683 |
| 2002 | parent weekly+ | once/twice a year or never | 2645 | 0.342 | 0.322 | 0.362 |
| 2002 | parent weekly+ | never | 2645 | 0.149 | 0.135 | 0.164 |
| 2002 | both parents weekly+ | weekly+ | 1373 | 0.400 | 0.372 | 0.428 |
| 2002 | both parents weekly+ | not weekly | 1373 | 0.600 | 0.572 | 0.628 |
| 2002 | both parents weekly+ | once/twice a year or never | 1373 | 0.274 | 0.248 | 0.299 |
| 2002 | both parents weekly+ | never | 1373 | 0.111 | 0.093 | 0.129 |
| 2002 | parent weekly+, partner not | weekly+ | 503 | 0.235 | 0.195 | 0.276 |
| 2002 | parent weekly+, partner not | not weekly | 503 | 0.765 | 0.724 | 0.805 |
| 2002 | parent weekly+, partner not | once/twice a year or never | 503 | 0.432 | 0.385 | 0.479 |
| 2002 | parent weekly+, partner not | never | 503 | 0.190 | 0.152 | 0.227 |
| 2002 | parent monthly-ish (3-5) | weekly+ | 2418 | 0.111 | 0.097 | 0.125 |
| 2002 | parent monthly-ish (3-5) | not weekly | 2418 | 0.889 | 0.875 | 0.903 |
| 2002 | parent monthly-ish (3-5) | once/twice a year or never | 2418 | 0.585 | 0.564 | 0.607 |
| 2002 | parent monthly-ish (3-5) | never | 2418 | 0.318 | 0.298 | 0.339 |
| 2002 | parent rarely/never (1-2) | weekly+ | 1943 | 0.068 | 0.056 | 0.080 |
| 2002 | parent rarely/never (1-2) | not weekly | 1943 | 0.932 | 0.920 | 0.944 |
| 2002 | parent rarely/never (1-2) | once/twice a year or never | 1943 | 0.764 | 0.744 | 0.785 |
| 2002 | parent rarely/never (1-2) | never | 1943 | 0.540 | 0.516 | 0.564 |
| 2008 | parent weekly+ | weekly+ | 2477 | 0.265 | 0.246 | 0.284 |
| 2008 | parent weekly+ | not weekly | 2477 | 0.735 | 0.716 | 0.754 |
| 2008 | parent weekly+ | once/twice a year or never | 2477 | 0.458 | 0.437 | 0.480 |
| 2008 | parent weekly+ | never | 2477 | 0.228 | 0.210 | 0.246 |
| 2008 | both parents weekly+ | weekly+ | 1283 | 0.300 | 0.273 | 0.327 |
| 2008 | both parents weekly+ | not weekly | 1283 | 0.700 | 0.673 | 0.727 |
| 2008 | both parents weekly+ | once/twice a year or never | 1283 | 0.414 | 0.385 | 0.443 |
| 2008 | both parents weekly+ | never | 1283 | 0.202 | 0.178 | 0.226 |
| 2008 | parent weekly+, partner not | weekly+ | 472 | 0.179 | 0.141 | 0.217 |
| 2008 | parent weekly+, partner not | not weekly | 472 | 0.821 | 0.783 | 0.859 |
| 2008 | parent weekly+, partner not | once/twice a year or never | 472 | 0.555 | 0.506 | 0.604 |
| 2008 | parent weekly+, partner not | never | 472 | 0.280 | 0.235 | 0.324 |
| 2008 | parent monthly-ish (3-5) | weekly+ | 2211 | 0.116 | 0.101 | 0.131 |
| 2008 | parent monthly-ish (3-5) | not weekly | 2211 | 0.884 | 0.869 | 0.899 |
| 2008 | parent monthly-ish (3-5) | once/twice a year or never | 2211 | 0.642 | 0.620 | 0.664 |
| 2008 | parent monthly-ish (3-5) | never | 2211 | 0.381 | 0.359 | 0.404 |
| 2008 | parent rarely/never (1-2) | weekly+ | 1777 | 0.089 | 0.075 | 0.103 |
| 2008 | parent rarely/never (1-2) | not weekly | 1777 | 0.911 | 0.897 | 0.925 |
| 2008 | parent rarely/never (1-2) | once/twice a year or never | 1777 | 0.767 | 0.746 | 0.788 |
| 2008 | parent rarely/never (1-2) | never | 1777 | 0.554 | 0.529 | 0.578 |
| 2015 | parent weekly+ | weekly+ | 2302 | 0.254 | 0.234 | 0.273 |
| 2015 | parent weekly+ | not weekly | 2302 | 0.746 | 0.727 | 0.766 |
| 2015 | parent weekly+ | once/twice a year or never | 2302 | 0.458 | 0.435 | 0.480 |
| 2015 | parent weekly+ | never | 2302 | 0.255 | 0.235 | 0.274 |
| 2015 | both parents weekly+ | weekly+ | 1170 | 0.300 | 0.272 | 0.328 |
| 2015 | both parents weekly+ | not weekly | 1170 | 0.700 | 0.672 | 0.728 |
| 2015 | both parents weekly+ | once/twice a year or never | 1170 | 0.395 | 0.365 | 0.425 |
| 2015 | both parents weekly+ | never | 1170 | 0.210 | 0.185 | 0.235 |
| 2015 | parent weekly+, partner not | weekly+ | 442 | 0.147 | 0.110 | 0.183 |
| 2015 | parent weekly+, partner not | not weekly | 442 | 0.853 | 0.817 | 0.890 |
| 2015 | parent weekly+, partner not | once/twice a year or never | 442 | 0.575 | 0.524 | 0.626 |
| 2015 | parent weekly+, partner not | never | 442 | 0.344 | 0.295 | 0.393 |
| 2015 | parent monthly-ish (3-5) | weekly+ | 2102 | 0.134 | 0.118 | 0.150 |
| 2015 | parent monthly-ish (3-5) | not weekly | 2102 | 0.866 | 0.850 | 0.882 |
| 2015 | parent monthly-ish (3-5) | once/twice a year or never | 2102 | 0.642 | 0.619 | 0.665 |
| 2015 | parent monthly-ish (3-5) | never | 2102 | 0.411 | 0.388 | 0.434 |
| 2015 | parent rarely/never (1-2) | weekly+ | 1700 | 0.101 | 0.086 | 0.117 |
| 2015 | parent rarely/never (1-2) | not weekly | 1700 | 0.899 | 0.883 | 0.914 |
| 2015 | parent rarely/never (1-2) | once/twice a year or never | 1700 | 0.749 | 0.727 | 0.771 |
| 2015 | parent rarely/never (1-2) | never | 1700 | 0.579 | 0.554 | 0.604 |

_Every 1th row of 60 shown; full file: [nlsy97_retention.csv](nlsy97_retention.csv)._

### `rls_retention.csv`

| base | cohort | outcome | n | share | lo | hi | se_rep | se_kish |
|---|---|---|---|---|---|---|---|---|
| weekly child | 1940s or earlier | unaffiliated | 4131 | 0.096 | 0.083 | 0.108 | 0.005 | 0.006 |
| weekly child | 1950s | not weekly, no religion | 5186 | 0.123 | 0.110 | 0.136 | 0.006 | 0.006 |
| weekly child | 1970s | unaffiliated | 2773 | 0.194 | 0.173 | 0.215 | 0.010 | 0.011 |
| weekly child | 1980s | not weekly, no religion | 2811 | 0.264 | 0.242 | 0.286 | 0.010 | 0.011 |
| weekly child | 2000s | unaffiliated | 545 | 0.273 | 0.226 | 0.319 | 0.021 | 0.024 |
| weekly child | 1980s-90s | not weekly, no religion | 4975 | 0.285 | 0.268 | 0.303 | 0.008 | 0.009 |
| weekly + devout home | 1950s | unaffiliated | 2982 | 0.080 | 0.067 | 0.094 | 0.006 | 0.007 |
| weekly + devout home | 1960s | not weekly, no religion | 2319 | 0.095 | 0.079 | 0.112 | 0.008 | 0.009 |
| weekly + devout home | 1980s | unaffiliated | 1845 | 0.197 | 0.172 | 0.222 | 0.011 | 0.013 |
| weekly + devout home | 1990s | not weekly, no religion | 1459 | 0.263 | 0.232 | 0.293 | 0.015 | 0.016 |
| weekly + devout home | 1980s-90s | unaffiliated | 3305 | 0.233 | 0.214 | 0.253 | 0.009 | 0.010 |
| more than weekly | 1940s or earlier | not weekly, no religion | 1187 | 0.061 | 0.041 | 0.080 | 0.008 | 0.010 |
| more than weekly | 1960s | unaffiliated | 1179 | 0.104 | 0.080 | 0.127 | 0.011 | 0.012 |
| more than weekly | 1970s | not weekly, no religion | 1032 | 0.166 | 0.135 | 0.197 | 0.014 | 0.016 |
| more than weekly | 1990s | unaffiliated | 893 | 0.251 | 0.213 | 0.289 | 0.018 | 0.019 |
| more than weekly | 2000s | not weekly, no religion | 197 | 0.253 | 0.176 | 0.330 | 0.034 | 0.039 |
| less than weekly | 1940s or earlier | unaffiliated | 1535 | 0.170 | 0.144 | 0.197 | 0.013 | 0.014 |
| less than weekly | 1950s | not weekly, no religion | 1977 | 0.211 | 0.184 | 0.238 | 0.012 | 0.014 |
| less than weekly | 1970s | unaffiliated | 1509 | 0.309 | 0.276 | 0.343 | 0.015 | 0.017 |
| less than weekly | 1980s | not weekly, no religion | 1662 | 0.350 | 0.318 | 0.381 | 0.014 | 0.016 |
| less than weekly | 2000s | unaffiliated | 375 | 0.392 | 0.330 | 0.453 | 0.027 | 0.031 |
| less than weekly | 1980s-90s | not weekly, no religion | 2993 | 0.394 | 0.369 | 0.418 | 0.011 | 0.012 |
| weekly, raised Catholic | 1950s | unaffiliated | 2124 | 0.147 | 0.125 | 0.169 | 0.009 | 0.011 |
| weekly, raised Catholic | 1960s | not weekly, no religion | 1538 | 0.156 | 0.130 | 0.181 | 0.012 | 0.013 |
| weekly, raised Catholic | 1980s | unaffiliated | 918 | 0.291 | 0.249 | 0.332 | 0.018 | 0.021 |
| weekly, raised Catholic | 1990s | not weekly, no religion | 642 | 0.378 | 0.328 | 0.428 | 0.024 | 0.026 |
| weekly, raised Catholic | 1980s-90s | unaffiliated | 1562 | 0.331 | 0.298 | 0.363 | 0.015 | 0.017 |
| weekly, raised Protestant | 1940s or earlier | not weekly, no religion | 2413 | 0.082 | 0.067 | 0.098 | 0.007 | 0.008 |
| weekly, raised Protestant | 1960s | unaffiliated | 2035 | 0.134 | 0.113 | 0.154 | 0.010 | 0.010 |
| weekly, raised Protestant | 1970s | not weekly, no religion | 1509 | 0.176 | 0.149 | 0.202 | 0.012 | 0.014 |
| weekly, raised Protestant | 1990s | unaffiliated | 1254 | 0.281 | 0.248 | 0.315 | 0.016 | 0.017 |
| weekly, raised Protestant | 2000s | not weekly, no religion | 284 | 0.289 | 0.223 | 0.355 | 0.029 | 0.034 |
| weekly, raised evangelical | 1940s or earlier | unaffiliated | 1082 | 0.028 | 0.015 | 0.042 | 0.006 | 0.007 |
| weekly, raised evangelical | 1950s | not weekly, no religion | 1321 | 0.040 | 0.025 | 0.054 | 0.006 | 0.007 |
| weekly, raised evangelical | 1970s | unaffiliated | 937 | 0.133 | 0.103 | 0.163 | 0.014 | 0.015 |
| weekly, raised evangelical | 1980s | not weekly, no religion | 977 | 0.176 | 0.144 | 0.208 | 0.015 | 0.016 |
| weekly, raised evangelical | 2000s | unaffiliated | 162 | 0.246 | 0.161 | 0.330 | 0.038 | 0.043 |
| weekly, raised evangelical | 1980s-90s | not weekly, no religion | 1735 | 0.185 | 0.161 | 0.210 | 0.011 | 0.013 |
| weekly, raised LDS | 1970s | unaffiliated | 121 | 0.242 | 0.133 | 0.350 | 0.045 | 0.055 |
| weekly, raised LDS | 1980s | not weekly, no religion | 113 | 0.329 | 0.226 | 0.432 | 0.053 | 0.053 |
| weekly, raised LDS | 1980s-90s | unaffiliated | 216 | 0.344 | 0.253 | 0.435 | 0.041 | 0.046 |

_Every 12th row of 488 shown; full file: [rls_retention.csv](rls_retention.csv)._

## Notes and caveats

# Caveats: who keeps weekly attendance

- **"Keeping the faith" here means attending services weekly or more as an adult.** It is a strict test. Many people who
  fail it still have a religion and pray: in Pew's 1980s-90s group, 45% pray daily.
- **Pew measures the child's attendance, not the parents'.** Adults recall how often they attended while growing up. That
  stands in for weekly-attending parents but is not the same thing, and recall can be colored by current belief.
- **NLSY97 measures the parents directly** (they reported their own attendance in 1997), but covers only people born
  1980-84, last asked about attendance in 2015 at about 30-35. "Partner" is the responding parent's spouse or partner,
  who is not always the child's other parent, and the partner's attendance was reported by the responding parent.
- **Birth decade is not pure generation.** All Pew groups were interviewed in 2023-24, so older groups have had longer to
  leave or return, and people who attend may live longer.
- **Birth decades only approximate generations.** Zennials cannot be separated in Pew's public file. People born in the
  2000s are in the results table but not on the chart, because they were at most in their early 20s.
- **Surveys overstate attendance**, so true weekly attendance is probably lower. Pew's question is about in-person
  attendance; people who only watch online count as not weekly.
- **Small group:** the Latter-day Saint bar rests on 217 people, so its interval is wide.
- **These are associations.** Evangelical or two-parent-weekly homes differ in many ways besides attendance.
- **Outside check:** the Institute for Family Studies report "Passing the Torch" (2026) predicts 26% weekly attendance in
  their 30s and 40s for children of weekly-attending parents; NLSY97 gives 25% here.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `rls_retention.py`

```python
"""Share of US adults raised attending weekly who did not keep the faith, by birth decade (Pew RLS 2023-24).

Run:  uv run --with pandas,pyreadstat python notebooks/keep_faith/rls_retention.py   -> rls_retention.csv
Headline definition: "keeping the faith" = attending weekly or more as an adult, like the parents; the headline
outcome is therefore "not weekly". The other outcomes are secondary.

Base: raised in a religion (FRMREL not unaffiliated/refused), CHATTEND = weekly or more when growing up. "Devout home"
additionally needs religion very important to the family (CHIMPREL_B = 1). Childhood attendance is the respondent's own,
recalled as an adult; it stands in for parents' attendance. Outcomes now: unaffiliated (CURREL); different religion
(CURREL differs from FRMREL, Protestant counted as one family); seldom/never attends in person; not weekly in person.
"Not weekly" is also split into people with no religion now and people who still have one; the two add up to it.
Data: Pew Religious Landscape Study 2023-24 public use file, 36,908 US adults, full-sample weight WEIGHT. Every figure
is a weighted share. 95% intervals use the 500 Rao-Wu bootstrap replicate weights (mean squared deviation from the
full-sample estimate), or the Kish effective-sample-size formula where that is wider. The public file gives birth
decade, not birth year, so Zennials (about 1993-98) fall inside "1990s" and cannot be separated.
"""
from pathlib import Path
import numpy as np, pandas as pd, pyreadstat
H = Path(__file__).resolve().parent
F = H.parent / "us_public_data/pew/rls/2023-24/2023-24 RLS Public Use File Feb 19.sav"
_, m = pyreadstat.read_sav(F, metadataonly=True)
rw = [c for c in m.column_names if c.startswith("REPWT")]
d, _ = pyreadstat.read_sav(F, usecols=["BIRTHDECADE", "CHATTEND", "CHIMPREL_B", "FRMREL", "CURREL", "ATTNDPERRLS", "PRAY", "RELTRAD", "CHBORNFINAL", "WEIGHT"] + rw)
W = d[["WEIGHT"] + rw].to_numpy(float)
dec = {1: "1940s or earlier", 2: "1950s", 3: "1960s", 4: "1970s", 5: "1980s", 6: "1990s", 7: "2000s"}
raised = ~d.FRMREL.isin([100000, 900000]) & d.FRMREL.notna()
wk = raised & d.CHATTEND.isin([1, 2])
bases = {"weekly child": wk, "weekly + devout home": wk & (d.CHIMPREL_B == 1), "more than weekly": raised & (d.CHATTEND == 1),
         "less than weekly": raised & d.CHATTEND.between(3, 6),
         "weekly, raised Catholic": wk & (d.FRMREL == 10000), "weekly, raised Protestant": wk & (d.FRMREL == 1000),
         "weekly, raised evangelical": wk & (d.FRMREL == 1000) & (d.CHBORNFINAL == 1), "weekly, raised LDS": wk & (d.FRMREL == 20000)}
known = ~d.CURREL.isin([900000]); att = d.ATTNDPERRLS < 90
outs = {"unaffiliated": (d.CURREL == 100000, known), "switched religion": ((d.CURREL != d.FRMREL) & (d.CURREL != 100000), known),
        "seldom/never attends": (d.ATTNDPERRLS.isin([5, 6]), att), "not weekly": (d.ATTNDPERRLS.between(3, 6), att),
        "not weekly, no religion": (d.ATTNDPERRLS.between(3, 6) & (d.CURREL == 100000), att & known),
        "not weekly, has a religion": (d.ATTNDPERRLS.between(3, 6) & (d.CURREL != 100000), att & known),
        "weekly": (d.ATTNDPERRLS.isin([1, 2]), att), "prays daily": (d.PRAY <= 2, d.PRAY < 90)}
coh = {v: d.BIRTHDECADE == k for k, v in dec.items()}
coh["1980s-90s"] = d.BIRTHDECADE.isin([5, 6])
R = len(rw); rows = []
for b, bm in bases.items():
    for c, cm in coh.items():
        for o, (y, ok) in outs.items():
            k = (bm & cm & ok).to_numpy()
            if k.sum() < 75: continue
            p = (W[k] * y.to_numpy()[k, None]).sum(0) / W[k].sum(0)
            n = W[k, 0].sum() ** 2 / (W[k, 0] ** 2).sum(); kish = (p[0] * (1 - p[0]) / n) ** .5
            se = max(np.sqrt(np.mean((p[1:] - p[0]) ** 2)), kish)
            rows.append((b, c, o, int(k.sum()), p[0], p[0] - 1.96 * se, p[0] + 1.96 * se, np.sqrt(np.mean((p[1:] - p[0]) ** 2)), kish))
t = pd.DataFrame(rows, columns="base cohort outcome n share lo hi se_rep se_kish".split()); t.to_csv(H / "rls_retention.csv", index=False)
print(R, "replicates; se ratio rep/kish", (t.se_rep / t.se_kish).median().round(2))
print((t.pivot_table(index=["base", "cohort"], columns="outcome", values="share", sort=False) * 100).round(0).join(t.groupby(["base", "cohort"]).n.max()).to_string())
print(t[(t.cohort.isin(["1980s", "1990s", "1980s-90s"])) & t.base.isin(["weekly child", "weekly + devout home"])].round(3).to_string())
```

### `extract_nlsy97.py`

```python
"""Pull parent attendance (1997, parent-reported) and child's adult attendance from the NLSY97 zip into
us_public_data/nlsy/nlsy97_religion_extract.parquet. Run: uv run --with pandas,pyarrow python extract_nlsy97.py"""
import re, subprocess
from pathlib import Path
import pyarrow as pa, pyarrow.csv as pc
N = Path(__file__).resolve().parents[1] / "us_public_data" / "nlsy"; STEM = "nlsy97_all_1997-2023"
cdb = subprocess.run(["unzip", "-p", str(N / f"{STEM}.zip"), f"{STEM}.cdb"], capture_output=True).stdout.decode("latin-1").splitlines()
cols = {"R0000100": "id", "R0536402": "byear", "R0552300": "pr_rel", "R0552400": "pr_att", "R0552200": "pr_raised", "R0555800": "sp_rel",
        "R0555900": "sp_att", "R0002100": "r_rel_1997", "R1235800": "sample", "R1236101": "w1997"}
title, show = "", []
for i, l in enumerate(cdb):
    m = re.match(r"^([A-Z])(\d{5})\.(\d{2})\s+\[(\S+)\]\s+Survey Year: (\S+)", l)
    if not m: continue
    k = m[1] + m[2] + m[3]
    if re.fullmatch(r"YSAQF?-282A", m[4]): cols[k] = f"att_{m[5]}"
    elif re.fullmatch(r"YSAQF?-282A2?~?\d*|YSAQF?-282[A-G]\d?", m[4]): cols[k] = f"{m[4]}_{m[5]}"
    elif m[4] in ("MORTADJ_SAMPWEIGHT", "SAMPLING_WEIGHT_CC"): cols[k] = f"{'wm' if m[4][0]=='M' else 'w'}{m[5]}"
    if k in ("R0552300", "R0552400", "R0555900", "U1030600", "R0002100") or "282" in m[4] and m[5] in ("2008", "2015"): show += cdb[i:i + 42]
print("\n".join(x for x in show if x.strip())[:9000]); print(cols)
src = subprocess.Popen(["unzip", "-p", str(N / f"{STEM}.zip"), f"{STEM}.csv"], stdout=subprocess.PIPE).stdout
df = pc.read_csv(src, read_options=pc.ReadOptions(block_size=256 << 20), convert_options=pc.ConvertOptions(
    include_columns=list(cols), column_types={c: pa.float64() for c in cols})).to_pandas().rename(columns=cols)
df.to_parquet(N / "nlsy97_religion_extract.parquet", index=False); print(df.shape); print(df.describe().T.to_string())
```

### `nlsy97_retention.py`

```python
"""Attendance at ages ~30-35 (2015) of NLSY97 children (born 1980-84) by their parent's own attendance in 1997.

Run extract_nlsy97.py first, then: uv run --with pandas,pyarrow python notebooks/keep_faith/nlsy97_retention.py
Headline definition: "keeping the faith" = attending weekly or more as an adult, like the parents; the headline
outcome is therefore "not weekly". The other outcomes are secondary.

The responding parent reported in 1997 how often they (R05524) and their spouse/partner (R05559) attended in the past
year. Child's own attendance is YSAQ-282A, 2000-2011 and 2015. Weekly = codes 6-8 (once a week or more). Weight
SAMPLING_WEIGHT_CC 2015. Intervals use the Kish effective sample size; siblings share households, so slightly narrow.
"""
from pathlib import Path
import numpy as np, pandas as pd
H = Path(__file__).resolve().parent
d = pd.read_parquet(H.parent / "us_public_data/nlsy/nlsy97_religion_extract.parquet")
print(d.pr_att.value_counts().sort_index().to_dict(), d.sp_att.value_counts().sort_index().to_dict(), d.att_2015.value_counts().sort_index().to_dict())
pr, sp = d.pr_att.where(d.pr_att.between(1, 8)), d.sp_att.where(d.sp_att.between(1, 8))
B = {"parent weekly+": pr >= 6, "both parents weekly+": (pr >= 6) & (sp >= 6), "parent weekly+, partner not": (pr >= 6) & (sp < 6),
     "parent monthly-ish (3-5)": pr.between(3, 5), "parent rarely/never (1-2)": pr <= 2}
rows = []
for yr in (2002, 2008, 2015):
    a, w = d[f"att_{yr}"], d[f"w{yr}"]
    for b, k in B.items():
        k = k & (a >= 1) & (w > 0); ww = w[k]; n = ww.sum() ** 2 / (ww ** 2).sum()
        for o, y in {"weekly+": a >= 6, "not weekly": a < 6, "once/twice a year or never": a <= 2, "never": a == 1}.items():
            p = np.average(y[k], weights=ww); e = 1.96 * (p * (1 - p) / n) ** .5; rows.append((yr, b, o, int(k.sum()), p, p - e, p + e))
t = pd.DataFrame(rows, columns="year parent outcome n share lo hi".split()); t.to_csv(H / "nlsy97_retention.csv", index=False)
print((t.pivot_table(index=["year", "parent", "n"], columns="outcome", values="share", sort=False) * 100).round(1).to_string())
print(t[(t.year == 2015) & t.parent.str.contains("weekly")].round(3).to_string())
```

### `keep_faith_chart.py`

```python
"""Chart: people raised attending religious services weekly who do not attend weekly as adults.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/keep_faith/keep_faith_chart.py
Data: rls_retention.csv (rls_retention.py, Pew Religious Landscape Study 2023-24) and nlsy97_retention.csv
  (extract_nlsy97.py then nlsy97_retention.py, National Longitudinal Survey of Youth 1997). Their docstrings hold the
  full method.
Panel A: by birth decade, the weighted share of adults raised in a religion and attending weekly or more as children who
  now attend less than weekly in person, split into those with no religion now and those who still have one.
Panel B: the same "not weekly" share by kind of upbringing. Pew rows pool people born in the 1980s and 1990s; NLSY97
  rows are people born 1980-84, asked in 2015, grouped by what the parent reported in 1997. Lines are 95% intervals.
Writes keep_faith_wm.png to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
NAME = "keep_faith"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
L = 0.055
r = pd.read_csv(HERE / "rls_retention.csv").set_index(["base", "cohort", "outcome"])
n = pd.read_csv(HERE / "nlsy97_retention.csv").set_index(["year", "parent", "outcome"])
fig = plt.figure(figsize=(12, 8))
fig.text(L, 0.945, "Seven in ten Millennials raised on weekly services don’t go weekly themselves", fontsize=20.5, fontweight="bold")
fig.text(L, 0.872, "That is barely higher than for people born in the 1960s. What changed is how they leave: far more now have no "
         "religion at all,\nwhile fewer keep the religion and skip the services.", fontsize=12, color=pb.INK2, linespacing=1.4)

ax = fig.add_axes([L, 0.2, 0.43, 0.56])
fig.text(L, 0.81, "A  Raised attending weekly, not weekly now, by birth decade", fontsize=12.5, fontweight="bold")
dec = ["1940s or earlier", "1950s", "1960s", "1970s", "1980s", "1990s"]
for i, c in enumerate(dec):
    none, rel = (r.loc[("weekly child", c, f"not weekly, {k}"), "share"] * 100 for k in ("no religion", "has a religion"))
    tot = r.loc[("weekly child", c, "not weekly"), "share"] * 100
    assert abs(none + rel - tot) < 0.5, (c, none + rel, tot)
    ax.bar(i, none, 0.66, color=pb.RED, zorder=2)
    ax.bar(i, rel - 0.5, 0.66, bottom=none + 0.5, color=pb.MUTE, zorder=2)
    ax.text(i, none / 2, f"{none:.0f}%", ha="center", va="center", color="white", fontweight="bold", fontsize=11)
    ax.text(i, none + rel / 2, f"{rel:.0f}%", ha="center", va="center", fontsize=11)
    ax.text(i, tot + 1.3, f"{tot:.0f}%", ha="center", va="bottom", fontweight="bold", fontsize=13)
ax.set_xticks(range(6), ["1940s\nor earlier"] + dec[1:], fontsize=11)
ax.set_ylim(0, 88); ax.set_yticks([]); ax.grid(False)
for x, col, t in ((0, pb.MUTE, "Still has a religion"), (0.4, pb.RED, "No religion now")):
    ax.add_patch(plt.Rectangle((x, 0.955), 0.022, 0.03, transform=ax.transAxes, color=col))
    ax.text(x + 0.034, 0.97, t, transform=ax.transAxes, va="center", fontsize=11, color=pb.INK2)

bx = fig.add_axes([0.715, 0.2, 0.25, 0.56])
fig.text(0.535, 0.81, "B  Not weekly now, by kind of upbringing", fontsize=12.5, fontweight="bold")
pew = [("Raised Catholic", "weekly, raised Catholic"), ("Raised Protestant", "weekly, raised Protestant"),
       ("Religion very important\nto the family", "weekly + devout home"), ("Raised evangelical", "weekly, raised evangelical"),
       ("Raised Latter-day Saint", "weekly, raised LDS")]
nl = [("One parent weekly,\npartner not", "parent weekly+, partner not"), ("Both parents weekly", "both parents weekly+")]
rows = [(a, r.loc[(b, "1980s-90s", "not weekly")]) for a, b in pew], [(a, n.loc[(2015, b, "not weekly")]) for a, b in nl]
y = 0
for head, rs in zip(("Attended weekly as a child, born 1980s–90s (Pew)", "Parents’ own 1997 reports, born 1980–84 (NLSY97)"), rows):
    bx.text(-0.72, y, head, transform=bx.get_yaxis_transform(), fontsize=10.5, color=pb.INK2, fontweight="medium", va="center")
    y += 1
    for lab, q in rs:
        bx.barh(y, q["share"] * 100, 0.62, color=pb.NAVY, zorder=2)
        bx.plot([q.lo * 100, q.hi * 100], [y, y], color=pb.GRAYS[0], lw=1.6, zorder=3, solid_capstyle="butt")
        bx.text(q.hi * 100 + 2, y, f"{q['share'] * 100:.0f}%", va="center", fontweight="bold", fontsize=12)
        bx.text(-0.03, y, lab, transform=bx.get_yaxis_transform(), ha="right", va="center", fontsize=11)
        y += 1
    y += 0.35
bx.set_ylim(y - 0.6, -0.5); bx.set_xlim(0, 100); bx.set_xticks([]); bx.set_yticks([]); bx.grid(False)

nA = int(sum(r.loc[("weekly child", c, "not weekly"), "n"] for c in dec))
fig.text(L, 0.03,
         f"Sources: Pew Religious Landscape Study 2023–24: adults raised in a religion who attended weekly or more growing up (n = {nA:,} in A, "
         f"{int(rows[0][0][1].n + rows[0][1][1].n):,} Catholics and Protestants in B).\nNational Longitudinal Survey of Youth 1997: parents reported their own and "
         f"their partner's attendance in 1997; children asked in 2015 at about 30–35 (n = {int(sum(q.n for _, q in rows[1])):,}).\n"
         "\"Not weekly\" means less than once a week; Pew asks about in-person services only. Pew's childhood attendance is recalled by the adult, not "
         "reported by parents. Weighted; lines in B are\n95% intervals. Groups in B overlap (evangelicals are also Protestants). "
         f"Latter-day Saints: n = {int(rows[0][4][1].n)}. Birth decades only approximate generations. Parts may not add up because of rounding.",
         fontsize=8.3, color=pb.MUTED, va="bottom", linespacing=1.45)
orig, wm = NOTES / "Unwatermarked graphs" / f"{NAME}.png", NOTES / f"{NAME}_wm.png"
fig.savefig(orig, dpi=200)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(orig), str(wm)], check=True)
```
