# Divorce risk by age at first marriage for weekly churchgoers vs others, and how selected they are (NLSY79, GSS)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-08.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/early-marriage-religion-divorce/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `nlsy79_extract.py`

```text
Extract NLSY79 columns for first-marriage dissolution by age at marriage, religiosity and personality.

Pulls from the full NLSY79 1979-2022 CSV (inside nlsy79_all_1979-2022.zip): ID, sex, race sample,
birth year, 1979 sample weight, religion raised / current / attendance (1979), Rotter (1979),
Rosenberg self-esteem (1980), AFQT (1981), the created first-marriage variables (AGE1M, YRBG1M,
MOBG1M, YREN1M, MOEN1M) from every survey year, marital status (MARSTAT-COL, MARSTAT-KEY with separated/divorced/widowed) every survey year,
and the TIPI ten items (2014; 2016 as fallback). Variable IDs are read from the codebook (.cdb).
Output: us_public_data/nlsy/nlsy79_marriage_extract.parquet
```

### `nlsy79_extract_ses.py`

```text
Extract NLSY79 SES columns for the selection profile of weekly churchgoers.

CASEID, mother's and father's highest grade (1979), total net family income (1979, 2000, 2004;
TNFI_TRUNC), urban/rural and region (1979), highest grade completed (2000, 2004).
Output: us_public_data/nlsy/nlsy79_ses_extract.parquet
```

### `nlsy79_early_marriage_divorce.py`

```text
Does the early-marriage divorce penalty vanish for the religious (and for conscientious, stable people)?

Data: NLSY79 (born 1957-64, followed 1979-2022), extract from nlsy79_extract.py.
First marriage: created variables AGE1M / YRBG1M / MOBG1M (start) and YREN1M / MOEN1M (end; -998 =
never ended), taking each person's latest non-missing report. How it ended: the first survey after
the marriage began where MARSTAT-KEY is separated (2), divorced (3) or widowed (6); widowhood is
treated as censoring, separation or divorce as dissolution.
Outcome: first marriage dissolved within 10 years (and 20 years), Kaplan-Meier with 1979 sample
weights; time = months from start to end, censored at the last interview.
Sample: first marriages beginning 1980 or later, so religiosity and the personality proxies below
are measured before marriage for nearly everyone; military subsample excluded (dropped after 1984).
Religiosity: 1979 attendance (ages 14-22): weekly or more / 1-3 times a month / rarely or never.
Personality: TIPI (2014-16, ages 49-59) conscientiousness = mean(dependable, 8 - disorganized),
emotional stability = mean(calm, 8 - anxious); measured decades after marriage, so divorce itself may
lower stability. Pre-marriage proxies: Rosenberg self-esteem (1980) and Rotter locus of control (1979).
Also a weighted logistic model of 10-year dissolution with age-at-marriage x religiosity interaction,
controlling for sex, race/ethnicity sample, AFQT and religion raised.
```

### `nlsy79_weekly_profile.py`

```text
Who were the weekly churchgoers of 1979? Selection profile in NLSY79.

Weekly+ = 1979 attendance (R_REL-3) once a week or more, at ages 14-22. Compared with everyone
else (weighted by the 1979 sample weight; military subsample excluded) on: family background
(mother's and father's highest grade, 1979 family income), cognitive and attitude scores measured
before most marriages (AFQT 1981, Rosenberg self-esteem 1980, Rotter locus of control 1979, flipped so
higher = more internal), TIPI Big Five (2014-16, ages 49-59; each trait = mean of its two items, one
reversed), and adult outcomes (highest grade 2004, family income 2004, ever married by 2022).
Standardized difference = (weekly mean - others mean) / pooled SD.
```

### `gss_weekly_attender_profile.py`

```text
How common are weekly churchgoers, and how do they differ on SES? (GSS 1972-2024)

ATTEND 7 (every week) or 8 (more than once a week) = weekly+. Profile sample: survey years 2010-2024,
ages 30-59. Compared on years of schooling (EDUC), BA or higher (DEGREE >= 3), family income
(REALINC, constant 1986 dollars, converted to 2024 dollars x 2.87), respondent income (CONRINC, same
conversion), occupational prestige (PRESTG10) and socioeconomic index (SEI10), and ever divorced
among the ever-married (DIVORCE, asked of the currently married, plus MARITAL = divorced).
Standardized difference = (weekly mean - others mean) / pooled SD. Weights WTSSPS (else WTSSALL).
```

### `early_marriage_religion_chart.py`

```text
Religious early marriers: divorce risk by age at first marriage, and how selected they are.

Method
------
Data: NLSY79 (born 1957-64, interviewed 1979-2022). Built by nlsy79_extract.py and
nlsy79_extract_ses.py; numbers from nlsy79_early_marriage_divorce.py and nlsy79_weekly_profile.py.
First marriages that began in 1980 or later (4,471), so religious attendance, measured in 1979 at
ages 14-22, comes before the marriage. Weekly churchgoers = attended religious services once a week or
more in 1979 (R_REL-3 5-6). Start and end of the first marriage from the created variables
AGE1M / YRBG1M / MOBG1M / YREN1M / MOEN1M (latest report); how it ended from the first later survey
showing separated, divorced or widowed (MARSTAT-KEY). Dissolution = separation or divorce; widowhood
and the last interview are censoring.
A, B. Weighted Kaplan-Meier share of first marriages dissolved within 10 and 20 years, by age at
first marriage, with bootstrap 95% intervals (200 resamples). 1979 sample weights; military
subsample excluded.
C. Among people who first married at 20-23: standardized difference between weekly churchgoers and
everyone else ((mean_weekly - mean_others) / pooled SD), bootstrap 95% intervals. Family background
and test scores measured 1979-81 (before marriage); TIPI Big Five measured 2014-16 (ages 49-59),
each trait the mean of its two items with one reversed; schooling and family income in 2004.
Population sizes: weekly share of 1979 NLSY79 youth from the same data; weekly share of adults today
from the GSS (ATTEND 7-8, ages 30-59, 2010-2024; gss_weekly_attender_profile.py).
```

### `weekly_vs_sipp_chart.py`

```text
Weekly churchgoers (NLSY79) vs all US first marriages (SIPP 2025): divorce within 10 years by age
at first marriage.

Method
------
Red line, weekly churchgoers: NLSY79, first marriages begun 1980 or later, respondents who attended
religious services once a week or more in 1979 (ages 14-22, before the marriage). Weighted
Kaplan-Meier share separated or divorced within 10 years, bootstrap 95% band; numbers from
nlsy79_early_marriage_divorce.py (nlsy79_dissolution_fine_age.csv, horizon 10, weekly+).
Navy line, all Americans: SIPP 2025 public-use file (panels 2022-2025), retrospective marital
histories, men and women whose first marriage began 1980-2014 (so 10 years are observed). Outcome:
first marriage ended in divorce (EWIDIV1 = 2) with the separation within 10 years of the wedding
(TSEP1_YR - TMAR1_YR <= 10). Age at marriage = TMAR1_YR - (2024 - age in Dec 2024), +/-1 year.
Weighted by WPFINWGT; 95% interval from the normal approximation with Kish effective n. Recomputed
here on the same age bins as the NLSY79 line (same method as notebooks/divorce/
divorce_by_marriage_age_data.py).
The two sources differ: NLSY79 counts separations that never became divorces, and covers one cohort
(born 1957-64); SIPP covers everyone alive in 2022-25 who first married 1980-2014. Points are plotted
at the mean age of each bin.
```

## Results

### `nlsy79_dissolution_fine_age.csv`

| relig2 | fine | n | pct | lo | hi | horizon |
|---|---|---|---|---|---|---|
| less than weekly | ≤19 | 266 | 43.400 | 36.600 | 50.000 | 10 |
| less than weekly | 20–21 | 386 | 36.400 | 30.100 | 41.800 | 10 |
| less than weekly | 22–23 | 509 | 29.400 | 25.200 | 33.800 | 10 |
| less than weekly | 24–25 | 416 | 20.200 | 15.700 | 25.000 | 10 |
| less than weekly | 26–27 | 304 | 17.700 | 13.000 | 22.700 | 10 |
| less than weekly | 28–29 | 244 | 28.600 | 23.200 | 35.500 | 10 |
| less than weekly | 30–32 | 204 | 19.400 | 13.000 | 26.200 | 10 |
| less than weekly | 33+ | 480 | 19.400 | 15.400 | 23.300 | 10 |
| weekly+ | ≤19 | 182 | 38.500 | 30.800 | 47.900 | 10 |
| weekly+ | 20–21 | 268 | 27.700 | 22.700 | 34.000 | 10 |
| weekly+ | 22–23 | 299 | 20.700 | 16.600 | 26.600 | 10 |
| weekly+ | 24–25 | 248 | 22.900 | 16.700 | 28.000 | 10 |
| weekly+ | 26–27 | 187 | 17.400 | 12.200 | 24.500 | 10 |
| weekly+ | 28–29 | 129 | 18.400 | 11.100 | 28.300 | 10 |
| weekly+ | 30–32 | 131 | 16.800 | 10.100 | 24.100 | 10 |
| weekly+ | 33+ | 212 | 17.000 | 11.300 | 23.200 | 10 |
| less than weekly | ≤19 | 266 | 61.900 | 54.100 | 69.200 | 20 |
| less than weekly | 20–21 | 386 | 50.800 | 45.600 | 57.800 | 20 |
| less than weekly | 22–23 | 509 | 39.800 | 35.200 | 45.100 | 20 |
| less than weekly | 24–25 | 416 | 34.900 | 30.100 | 40.200 | 20 |
| less than weekly | 26–27 | 304 | 32.800 | 27.400 | 38.600 | 20 |
| less than weekly | 28–29 | 244 | 40.300 | 32.700 | 47.500 | 20 |
| less than weekly | 30–32 | 204 | 36.000 | 29.000 | 41.200 | 20 |
| less than weekly | 33+ | 480 | 35.200 | 29.100 | 40.900 | 20 |
| weekly+ | ≤19 | 182 | 62.600 | 54.600 | 70.600 | 20 |
| weekly+ | 20–21 | 268 | 42.400 | 35.700 | 49.600 | 20 |
| weekly+ | 22–23 | 299 | 30.900 | 25.100 | 38.000 | 20 |
| weekly+ | 24–25 | 248 | 36.300 | 28.900 | 42.400 | 20 |
| weekly+ | 26–27 | 187 | 29.000 | 22.500 | 36.300 | 20 |
| weekly+ | 28–29 | 129 | 28.200 | 19.700 | 37.600 | 20 |
| weekly+ | 30–32 | 131 | 25.400 | 17.200 | 34.400 | 20 |
| weekly+ | 33+ | 212 | 29.800 | 23.500 | 37.800 | 20 |

### `nlsy79_weekly_profile.csv`

| var | label | weekly | others | std_diff | lo | hi | n_weekly | n_others | sample |
|---|---|---|---|---|---|---|---|---|---|
| hgc_parents | Parents' schooling (1979) | 11.760 | 11.600 | 0.053 | 0.009 | 0.093 | 3613 | 7374 | all |
| faminc79 | Family income (1979) | 21280.130 | 19015.040 | 0.161 | 0.114 | 0.220 | 2992 | 6128 | all |
| afqt | AFQT (1981) | 52468.630 | 48843.560 | 0.125 | 0.083 | 0.179 | 3539 | 7202 | all |
| rosen | Self-esteem (1980) | 482.310 | 480.820 | 0.018 | -0.037 | 0.059 | 3594 | 7320 | all |
| rotter | Internal locus of control (1979) | -8.470 | -8.530 | 0.027 | -0.018 | 0.067 | 3688 | 7566 | all |
| Conscientiousness | Conscientiousness | 5.780 | 5.710 | 0.054 | 0.006 | 0.108 | 2426 | 4696 | all |
| Emotional stability | Emotional stability | 5.180 | 5.040 | 0.100 | 0.050 | 0.153 | 2429 | 4700 | all |
| Agreeableness | Agreeableness | 5.310 | 5.190 | 0.102 | 0.042 | 0.162 | 2387 | 4602 | all |
| Extraversion | Extraversion | 4.560 | 4.490 | 0.046 | -0.014 | 0.098 | 2391 | 4636 | all |
| Openness | Openness | 4.940 | 4.950 | -0.012 | -0.070 | 0.045 | 2411 | 4664 | all |
| hgc04 | Own schooling (2004) | 14.120 | 13.360 | 0.299 | 0.240 | 0.354 | 2548 | 4947 | all |
| faminc04 | Family income (2004) | 80510.450 | 72704.420 | 0.107 | 0.054 | 0.167 | 2205 | 4282 | all |
| ever_married | Ever married (by 2022) | 0.850 | 0.820 | 0.089 | 0.046 | 0.137 | 3726 | 7663 | all |
| hgc_parents | Parents' schooling (1979) | 11.790 | 11.510 | 0.099 | 0.025 | 0.184 | 1059 | 1889 | married at 20-23 |
| faminc79 | Family income (1979) | 21073.900 | 19365.090 | 0.131 | 0.024 | 0.234 | 878 | 1570 | married at 20-23 |
| afqt | AFQT (1981) | 55273.540 | 49541.770 | 0.207 | 0.117 | 0.310 | 1028 | 1842 | married at 20-23 |
| rosen | Self-esteem (1980) | 492.290 | 485.220 | 0.087 | -0.013 | 0.183 | 1053 | 1876 | married at 20-23 |
| rotter | Internal locus of control (1979) | -8.290 | -8.520 | 0.096 | -0.012 | 0.172 | 1077 | 1932 | married at 20-23 |
| Conscientiousness | Conscientiousness | 5.860 | 5.880 | -0.017 | -0.127 | 0.078 | 703 | 1208 | married at 20-23 |
| Emotional stability | Emotional stability | 5.250 | 5.120 | 0.101 | -0.012 | 0.201 | 705 | 1206 | married at 20-23 |
| Agreeableness | Agreeableness | 5.350 | 5.150 | 0.164 | 0.064 | 0.302 | 697 | 1190 | married at 20-23 |
| Extraversion | Extraversion | 4.590 | 4.570 | 0.017 | -0.104 | 0.114 | 697 | 1195 | married at 20-23 |
| Openness | Openness | 4.900 | 4.990 | -0.073 | -0.168 | 0.045 | 698 | 1199 | married at 20-23 |
| hgc04 | Own schooling (2004) | 14.010 | 13.240 | 0.328 | 0.228 | 0.430 | 734 | 1273 | married at 20-23 |
| faminc04 | Family income (2004) | 86425.500 | 75774.640 | 0.145 | 0.006 | 0.268 | 634 | 1115 | married at 20-23 |
| ever_married | Ever married (by 2022) | 1.000 | 1.000 |  |  |  | 1086 | 1952 | married at 20-23 |

### `gss_weekly_profile.csv`

| var | weekly | others | std_diff | n_weekly | n_others |
|---|---|---|---|---|---|
| educ | 13.860 | 13.920 | -0.020 | 2179 | 9236 |
| ba | 0.340 | 0.320 | 0.040 | 2187 | 9261 |
| faminc | 117893.740 | 120448.000 | -0.020 | 2005 | 8627 |
| ownInc | 115694.490 | 121527.190 | -0.050 | 1554 | 6836 |
| prestg10 | 45.460 | 44.250 | 0.090 | 2106 | 8961 |
| sei10 | 48.310 | 47.730 | 0.030 | 2106 | 8961 |
| everdiv | 0.290 | 0.400 | -0.220 | 1659 | 6112 |

### `sipp_div10_same_bins.csv`

| label | pct | lo | hi | n |
|---|---|---|---|---|
| ≤19 | 50.547 | 46.144 | 54.951 | 722 |
| 20–21 | 42.832 | 39.327 | 46.338 | 1106 |
| 22–23 | 31.315 | 28.426 | 34.205 | 1395 |
| 24–25 | 24.965 | 22.340 | 27.591 | 1460 |
| 26–27 | 20.019 | 17.424 | 22.614 | 1317 |
| 28–29 | 15.464 | 12.808 | 18.120 | 1031 |
| 30–32 | 17.425 | 14.712 | 20.138 | 1038 |
| 33+ | 17.206 | 14.992 | 19.419 | 1629 |

## Notes and caveats

# Caveats: religious early marriers and divorce

- **Descriptive, not causal.** Weekly churchgoers who marry young differ in ways the data don't capture: they tend to marry within the faith, and they have family and congregational support and norms against divorce. These results don't show that encouraging other people to marry early would give them the same divorce rates.
- **Attendance at 14–22 reflects parents.** Church attendance was measured in 1979, when most respondents still lived with their parents, so it partly records the family's habits rather than the respondent's own commitment. Later changes in attendance are ignored.
- **One cohort.** The marriages are from people born 1957–64 and began between 1980 and the 2000s. Divorce rates for recent marriages are lower overall.
- **Small cells.** The finer age bins hold 130–510 marriages each, so differences of 5–8 points between neighbouring bins are within noise. The bump for less-religious people married at 28–29 is probably noise.
- **Personality measured late.** The TIPI was given in 2014–16, decades after marriage. Divorce may itself lower emotional stability, and only people still in the survey were measured.
- **Dates and widowhood.** The end of a marriage is the reported end date. How it ended is inferred from the next survey's marital status, so a few widowhoods may be misclassified.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `nlsy79_extract.py`

```python
"""Extract NLSY79 columns for first-marriage dissolution by age at marriage, religiosity and personality.

Pulls from the full NLSY79 1979-2022 CSV (inside nlsy79_all_1979-2022.zip): ID, sex, race sample,
birth year, 1979 sample weight, religion raised / current / attendance (1979), Rotter (1979),
Rosenberg self-esteem (1980), AFQT (1981), the created first-marriage variables (AGE1M, YRBG1M,
MOBG1M, YREN1M, MOEN1M) from every survey year, marital status (MARSTAT-COL, MARSTAT-KEY with separated/divorced/widowed) every survey year,
and the TIPI ten items (2014; 2016 as fallback). Variable IDs are read from the codebook (.cdb).
Output: us_public_data/nlsy/nlsy79_marriage_extract.parquet
"""
import re, subprocess, io
from pathlib import Path
import pandas as pd, pyarrow as pa, pyarrow.csv as pc

N = Path(__file__).resolve().parents[1] / "us_public_data" / "nlsy"
CDB = N / "nlsy79_meta" / "nlsy79_all_1979-2022.cdb"
want_tags = re.compile(r"^(CASEID|SAMPLE_SEX|SAMPLE_RACE|SAMPLE_ID|Q1-3_A~Y|R_REL-1|R_REL-2|R_REL-3|ROTTER_SCORE|"
                       r"ROSENBERG_IRT_SCORE|AFQT-3|AGE1M\d*|YRBG1M\d*|MOBG1M\d*|YREN1M\d*|MOEN1M\d*|MARSTAT-COL|MARSTAT-KEY|"
                       r"TIPI10~0000\d\d|SAMPWEIGHT)$")
cols, meta = [], []
for line in open(CDB, errors="replace"):
    m = re.match(r"^([A-Z])(\d{5})\.(\d{2})\s+\[(\S+)\]\s+Survey Year: (\S+)", line)
    if not m:
        continue
    vid, tag, yr = f"{m[1]}{m[2]}{m[3]}", m[4], m[5]
    if not want_tags.match(tag):
        continue
    if tag in ("SAMPWEIGHT", "R_REL-2", "R_REL-3", "Q1-3_A~Y") and yr != "1979":
        continue
    if tag.startswith("TIPI") and yr not in ("2014", "2016"):
        continue
    cols.append(vid); meta.append((vid, tag, yr))
meta = pd.DataFrame(meta, columns=["vid", "tag", "year"]).drop_duplicates("vid")
print(len(meta), "columns")
src = subprocess.Popen(["unzip", "-p", str(N / "nlsy79_all_1979-2022.zip"), "nlsy79_all_1979-2022.csv"],
                       stdout=subprocess.PIPE).stdout
tbl = pc.read_csv(src, read_options=pc.ReadOptions(block_size=256 << 20),
                  convert_options=pc.ConvertOptions(include_columns=list(meta.vid),
                                                    column_types={c: pa.int64() for c in meta.vid}))
df = tbl.to_pandas()
df.columns = [f"{t}|{y}" for t, y in meta.set_index("vid").loc[df.columns, ["tag", "year"]].itertuples(index=False)]
df.to_parquet(N / "nlsy79_marriage_extract.parquet", index=False)
print(df.shape)
```

### `nlsy79_extract_ses.py`

```python
"""Extract NLSY79 SES columns for the selection profile of weekly churchgoers.

CASEID, mother's and father's highest grade (1979), total net family income (1979, 2000, 2004;
TNFI_TRUNC), urban/rural and region (1979), highest grade completed (2000, 2004).
Output: us_public_data/nlsy/nlsy79_ses_extract.parquet
"""
import subprocess
from pathlib import Path
import pyarrow as pa, pyarrow.csv as pc

N = Path(__file__).resolve().parents[1] / "us_public_data" / "nlsy"
COLS = {"R0000100": "id", "R0006500": "hgc_mother", "R0007900": "hgc_father", "R0217900": "faminc79",
        "R0215100": "urban79", "R0216400": "region79", "R7006500": "faminc00", "R7007300": "hgc00",
        "R8496100": "faminc04", "R8497000": "hgc04"}
src = subprocess.Popen(["unzip", "-p", str(N / "nlsy79_all_1979-2022.zip"), "nlsy79_all_1979-2022.csv"],
                       stdout=subprocess.PIPE).stdout
t = pc.read_csv(src, read_options=pc.ReadOptions(block_size=256 << 20),
                convert_options=pc.ConvertOptions(include_columns=list(COLS),
                                                  column_types={c: pa.int64() for c in COLS}))
df = t.to_pandas().rename(columns=COLS)
df.to_parquet(N / "nlsy79_ses_extract.parquet", index=False)
print(df.shape)
```

### `nlsy79_early_marriage_divorce.py`

```python
"""Does the early-marriage divorce penalty vanish for the religious (and for conscientious, stable people)?

Data: NLSY79 (born 1957-64, followed 1979-2022), extract from nlsy79_extract.py.
First marriage: created variables AGE1M / YRBG1M / MOBG1M (start) and YREN1M / MOEN1M (end; -998 =
never ended), taking each person's latest non-missing report. How it ended: the first survey after
the marriage began where MARSTAT-KEY is separated (2), divorced (3) or widowed (6); widowhood is
treated as censoring, separation or divorce as dissolution.
Outcome: first marriage dissolved within 10 years (and 20 years), Kaplan-Meier with 1979 sample
weights; time = months from start to end, censored at the last interview.
Sample: first marriages beginning 1980 or later, so religiosity and the personality proxies below
are measured before marriage for nearly everyone; military subsample excluded (dropped after 1984).
Religiosity: 1979 attendance (ages 14-22): weekly or more / 1-3 times a month / rarely or never.
Personality: TIPI (2014-16, ages 49-59) conscientiousness = mean(dependable, 8 - disorganized),
emotional stability = mean(calm, 8 - anxious); measured decades after marriage, so divorce itself may
lower stability. Pre-marriage proxies: Rosenberg self-esteem (1980) and Rotter locus of control (1979).
Also a weighted logistic model of 10-year dissolution with age-at-marriage x religiosity interaction,
controlling for sex, race/ethnicity sample, AFQT and religion raised.
"""
import sys
from pathlib import Path
import numpy as np, pandas as pd

P = Path(__file__).resolve().parents[1] / "us_public_data/nlsy/nlsy79_marriage_extract.parquet"
d = pd.read_parquet(P)


def col(tag, yr=None):
    c = [k for k in d.columns if k.split("|")[0] == tag and (yr is None or k.split("|")[1] == yr)]
    return d[c[0]] if len(c) == 1 else c


def latest(prefix):
    cs = sorted([c for c in d.columns if c.split("|")[0].startswith(prefix) and c.split("|")[1].isdigit()],
                key=lambda c: int(c.split("|")[1]))
    m = d[cs].where(d[cs] > -900 if prefix != "YREN1M" and prefix != "MOEN1M" else d[cs] >= -998)
    m = d[cs].where(d[cs] >= -998)
    return m.ffill(axis=1).iloc[:, -1], cs


x = pd.DataFrame({"id": col("CASEID"), "sex": col("SAMPLE_SEX"), "sid": col("SAMPLE_ID"),
                  "race": col("SAMPLE_RACE"), "w": col("SAMPWEIGHT", "1979"),
                  "byr": col("Q1-3_A~Y", "1979"), "relraised": col("R_REL-1", "1979"),
                  "attend": col("R_REL-3", "1979"), "rotter": col("ROTTER_SCORE", "1979"),
                  "rosen": col("ROSENBERG_IRT_SCORE", "1980"), "afqt": col("AFQT-3", "1981")})
age1, _ = latest("AGE1M"); yb, _ = latest("YRBG1M"); mb, _ = latest("MOBG1M")
ye, _ = latest("YREN1M"); me, _ = latest("MOEN1M")
x["age1"], x["yb"], x["mb"], x["ye"], x["me"] = age1, yb, mb, ye, me
# marital status by survey year
ks = sorted([c for c in d.columns if c.startswith("MARSTAT-KEY|")], key=lambda c: int(c.split("|")[1]))
yrs = np.array([int(c.split("|")[1]) for c in ks])
st = d[ks].where(d[ks] >= 0).values
x["last_year"] = [yrs[np.where(~np.isnan(r))[0][-1]] if (~np.isnan(r)).any() else np.nan for r in st]


def end_type(i):
    if x.ye.iat[i] == -998 or pd.isna(x.ye.iat[i]) or x.ye.iat[i] < 0:
        return "none"
    r = st[i]
    for y, s in zip(yrs, r):
        if y >= x.yb.iat[i] and not np.isnan(s) and s in (2, 3, 6):
            return "widowed" if s == 6 else "dissolved"
    return "dissolved"


x = x[(x.age1 > 0) & (x.yb >= 1980) & (x.sid < 15) & (x.w > 0)].copy()
x["end"] = [end_type(i) for i in range(len(x))]
x["start_m"] = x.yb * 12 + x.mb.clip(lower=1) - 1
x["end_m"] = np.where(x.end != "none", x.ye * 12 + x.me.clip(lower=1) - 1, (x.last_year + 0.5) * 12)
x["t"] = (x.end_m - x.start_m).clip(lower=0) / 12
x["event"] = (x.end == "dissolved").astype(int)
x["agebin"] = pd.cut(x.age1, [0, 19, 22, 25, 29, 99], labels=["≤19", "20–22", "23–25", "26–29", "30+"])
x["relig"] = pd.cut(x.attend, [0, 2, 4, 6], labels=["rarely/never", "1–3×/month", "weekly+"])
tw = d.loc[x.index]


def tipi(k):
    a = [c for c in d.columns if c == f"TIPI10~0000{k:02d}|2014"]
    b = [c for c in d.columns if c == f"TIPI10~0000{k:02d}|2016"]
    v = tw[a[0]].where(tw[a[0]] > 0)
    return v.fillna(tw[b[0]].where(tw[b[0]] > 0)) if b else v


x["consc"] = (tipi(3) + 8 - tipi(8)) / 2
x["stable"] = (tipi(9) + 8 - tipi(4)) / 2


def km(q, horizon):
    """Weighted Kaplan-Meier probability of dissolution by `horizon` years."""
    t, e, w = q.t.values, q.event.values, q.w.values
    s = 1.0
    for u in np.sort(np.unique(t[(e == 1) & (t <= horizon)])):
        at_risk = w[t >= u].sum(); ev = w[(t == u) & (e == 1)].sum()
        s *= 1 - ev / at_risk
    return 100 * (1 - s)


def boot(q, horizon, B=200, rng=np.random.default_rng(0)):
    vals = [km(q.iloc[rng.integers(0, len(q), len(q))], horizon) for _ in range(B)]
    return np.percentile(vals, [2.5, 97.5])


def grid(q, by, horizon=10, ci=True):
    rows = []
    for k, g in q.groupby(by, observed=True):
        r = dict(zip(by, k if isinstance(k, tuple) else (k,)), n=len(g), pct=round(km(g, horizon), 1))
        if ci:
            lo, hi = boot(g, horizon); r["lo"], r["hi"] = round(lo, 1), round(hi, 1)
        rows.append(r)
    return pd.DataFrame(rows)


pd.set_option("display.width", 220)
print(len(x), "first marriages from 1980;", x.event.sum(), "dissolved;", (x.end == "widowed").sum(), "widowed")
print("\n== 10-yr dissolution % by age at marriage"); print(grid(x, ["agebin"]).to_string(index=False))
r10 = grid(x[x.relig.notna()], ["relig", "agebin"])
print("\n== 10-yr dissolution % by 1979 attendance x age at marriage"); print(r10.to_string(index=False))
print("\n== 20-yr"); print(grid(x[x.relig.notna()], ["relig", "agebin"], 20, ci=False).pivot(index="agebin", columns="relig", values="pct"))
r10.to_csv(Path(__file__).parent / "nlsy79_dissolution_by_relig_age.csv", index=False)

# personality terciles (TIPI) and pre-marriage proxies
for v in ["consc", "stable", "rosen", "rotter"]:
    q = x[x[v].notna()].copy()
    if v == "rotter":  # higher Rotter = more external control; flip so "high" = internal
        q[v] = -q[v]
    q["terc"] = pd.qcut(q[v].rank(method="first"), 3, labels=["low", "mid", "high"])
    print(f"\n== 10-yr dissolution % by {v} tercile x age at marriage")
    print(grid(q, ["terc", "agebin"], ci=False).pivot(index="agebin", columns="terc", values="pct"))
good = x[x.consc.notna() & x.stable.notna()].copy()
good["both_high"] = (good.consc >= good.consc.quantile(0.5)) & (good.stable >= good.stable.quantile(0.5))
print("\n== conscientious AND stable (both above median, TIPI) x age at marriage")
print(grid(good, ["both_high", "agebin"]).to_string(index=False))
print("\n== weekly attenders who are also C and ES above median")
print(grid(good[good.relig == "weekly+"], ["both_high", "agebin"], ci=False).to_string(index=False))

# logistic model, 10-year dissolution among marriages observable 10 years (or dissolved by then)
import statsmodels.api as sm
m = x[x.relig.notna() & x.afqt.ge(0) & ((x.t >= 10) | (x.event == 1))].copy()
m["y"] = ((m.event == 1) & (m.t <= 10)).astype(int)
m["early"] = (m.age1 <= 22).astype(int)
m["teen"] = (m.age1 <= 19).astype(int)
m["weekly"] = (m.relig == "weekly+").astype(int)
m["female"] = (m.sex == 2).astype(int)
X = pd.get_dummies(m[["early", "teen", "weekly", "female"]].assign(
    early_x_weekly=m.early * m.weekly, teen_x_weekly=m.teen * m.weekly, afqt=m.afqt / 1e5,
    race=m.race.astype(str)), columns=["race"], drop_first=True).astype(float)
fit = sm.GLM(m.y, sm.add_constant(X), family=sm.families.Binomial(), freq_weights=m.w / m.w.mean()).fit(cov_type="HC1")
print("\n== logit 10-yr dissolution (n=%d)" % len(m)); print(fit.summary2().tables[1].round(3))

# finer age curve by religiosity (10- and 20-year dissolution, bootstrap 95% CIs)
FINE = [0, 19, 21, 23, 25, 27, 29, 32, 99]
FLAB = ["≤19", "20–21", "22–23", "24–25", "26–27", "28–29", "30–32", "33+"]
x["fine"] = pd.cut(x.age1, FINE, labels=FLAB)
x["relig2"] = np.where(x.relig == "weekly+", "weekly+", np.where(x.relig.notna(), "less than weekly", None))
fine = []
for h in (10, 20):
    g = grid(x[x.relig2.notna()], ["relig2", "fine"], h).assign(horizon=h)
    fine.append(g)
    print(f"\n== {h}-yr dissolution % by finer age at marriage, weekly+ vs less")
    print(g.to_string(index=False))
pd.concat(fine).to_csv(Path(__file__).parent / "nlsy79_dissolution_fine_age.csv", index=False)
```

### `nlsy79_weekly_profile.py`

```python
"""Who were the weekly churchgoers of 1979? Selection profile in NLSY79.

Weekly+ = 1979 attendance (R_REL-3) once a week or more, at ages 14-22. Compared with everyone
else (weighted by the 1979 sample weight; military subsample excluded) on: family background
(mother's and father's highest grade, 1979 family income), cognitive and attitude scores measured
before most marriages (AFQT 1981, Rosenberg self-esteem 1980, Rotter locus of control 1979, flipped so
higher = more internal), TIPI Big Five (2014-16, ages 49-59; each trait = mean of its two items, one
reversed), and adult outcomes (highest grade 2004, family income 2004, ever married by 2022).
Standardized difference = (weekly mean - others mean) / pooled SD.
"""
from pathlib import Path
import numpy as np, pandas as pd

N = Path(__file__).resolve().parents[1] / "us_public_data/nlsy"
d = pd.read_parquet(N / "nlsy79_marriage_extract.parquet")
s = pd.read_parquet(N / "nlsy79_ses_extract.parquet")
c = lambda t: d[[k for k in d.columns if k == t][0]]
x = pd.DataFrame({"id": c("CASEID|1979"), "sid": c("SAMPLE_ID|1979"), "race": c("SAMPLE_RACE|78SCRN"),
                  "w": c("SAMPWEIGHT|1979"), "attend": c("R_REL-3|1979"), "afqt": c("AFQT-3|1981"),
                  "rosen": c("ROSENBERG_IRT_SCORE|1980"), "rotter": -c("ROTTER_SCORE|1979")})


def tipi(k):
    a = d[f"TIPI10~0000{k:02d}|2014"].where(lambda v: v > 0)
    return a.fillna(d[f"TIPI10~0000{k:02d}|2016"].where(lambda v: v > 0))


x["Extraversion"] = (tipi(1) + 8 - tipi(6)) / 2
x["Agreeableness"] = (tipi(7) + 8 - tipi(2)) / 2
x["Conscientiousness"] = (tipi(3) + 8 - tipi(8)) / 2
x["Emotional stability"] = (tipi(9) + 8 - tipi(4)) / 2
x["Openness"] = (tipi(5) + 8 - tipi(10)) / 2
ages = [k for k in d.columns if k.startswith("AGE1M") and k.split("|")[1].isdigit()]
x["ever_married"] = (d[ages].max(axis=1) > 0).astype(float)
x["age1"] = d[sorted(ages, key=lambda k: int(k.split("|")[1]))].where(lambda v: v > 0).ffill(axis=1).iloc[:, -1]
x = x.merge(s, on="id")
for v in ["hgc_mother", "hgc_father", "faminc79", "faminc04", "hgc04", "afqt", "rosen"]:
    x[v] = x[v].where(x[v] >= 0)
x.loc[x.rotter > 0, "rotter"] = np.nan
x["hgc_parents"] = x[["hgc_mother", "hgc_father"]].mean(axis=1)
x = x[(x.sid < 15) & (x.w > 0) & x.attend.gt(0)]
x["weekly"] = x.attend >= 5
print("weekly+ share in 1979 (ages 14-22):", round(100 * np.average(x.weekly, weights=x.w), 1))
LAB = {"hgc_parents": "Parents' schooling (1979)", "faminc79": "Family income (1979)",
       "afqt": "AFQT (1981)", "rosen": "Self-esteem (1980)", "rotter": "Internal locus of control (1979)",
       "Conscientiousness": "Conscientiousness", "Emotional stability": "Emotional stability",
       "Agreeableness": "Agreeableness", "Extraversion": "Extraversion", "Openness": "Openness",
       "hgc04": "Own schooling (2004)", "faminc04": "Family income (2004)", "ever_married": "Ever married (by 2022)"}


def profile(x, tag):
  rows = []
  for v, lab in LAB.items():
    q = x[x[v].notna()]
    a, b = q[q.weekly], q[~q.weekly]
    ma, mb = np.average(a[v], weights=a.w), np.average(b[v], weights=b.w)
    sd = np.sqrt((np.average((a[v] - ma) ** 2, weights=a.w) + np.average((b[v] - mb) ** 2, weights=b.w)) / 2)
    # bootstrap CI on the standardized difference
    rng = np.random.default_rng(0); bs = []
    for _ in range(200):
        qa, qb = a.sample(len(a), replace=True, random_state=rng.integers(1e9)), b.sample(len(b), replace=True, random_state=rng.integers(1e9))
        bs.append((np.average(qa[v], weights=qa.w) - np.average(qb[v], weights=qb.w)) / sd)
    lo, hi = np.percentile(bs, [2.5, 97.5])
    rows.append(dict(var=v, label=lab, weekly=round(ma, 2), others=round(mb, 2), std_diff=round((ma - mb) / sd, 3),
                     lo=round(lo, 3), hi=round(hi, 3), n_weekly=len(a), n_others=len(b)))
  out = pd.DataFrame(rows).assign(sample=tag)
  pd.set_option("display.width", 200); print(f"\n== {tag}"); print(out.drop(columns="sample").to_string(index=False))
  return out


early = x[x.age1.between(20, 23)]
print("share of cohort that was weekly+ in 1979 AND first married at 20-23:",
      round(100 * x.w[x.weekly & x.age1.between(20, 23)].sum() / x.w.sum(), 1))
res = pd.concat([profile(x, "all"), profile(early, "married at 20-23")])
res.to_csv(Path(__file__).parent / "nlsy79_weekly_profile.csv", index=False)
```

### `gss_weekly_attender_profile.py`

```python
"""How common are weekly churchgoers, and how do they differ on SES? (GSS 1972-2024)

ATTEND 7 (every week) or 8 (more than once a week) = weekly+. Profile sample: survey years 2010-2024,
ages 30-59. Compared on years of schooling (EDUC), BA or higher (DEGREE >= 3), family income
(REALINC, constant 1986 dollars, converted to 2024 dollars x 2.87), respondent income (CONRINC, same
conversion), occupational prestige (PRESTG10) and socioeconomic index (SEI10), and ever divorced
among the ever-married (DIVORCE, asked of the currently married, plus MARITAL = divorced).
Standardized difference = (weekly mean - others mean) / pooled SD. Weights WTSSPS (else WTSSALL).
"""
from pathlib import Path
import numpy as np, pandas as pd

g = pd.read_stata(Path(__file__).resolve().parents[1] / "us_public_data/gss7224_r2.dta",
                  columns=["year", "attend", "age", "educ", "degree", "realinc", "conrinc", "prestg10",
                           "sei10", "marital", "divorce", "wtssps", "wtssall"], convert_categoricals=False)
g["w"] = g.wtssps.fillna(g.wtssall)
g = g[(g.w > 0) & g.attend.notna()]
g["weekly"] = g.attend >= 7
g["dec"] = g.year // 10 * 10
print("== share weekly+ by decade (all adults)")
print((100 * g.groupby("dec").apply(lambda q: np.average(q.weekly, weights=q.w))).round(1).to_string())
r = g[(g.year >= 2010) & g.age.between(30, 59)].copy()
print("2010-24 ages 30-59 weekly+ share:", round(100 * np.average(r.weekly, weights=r.w), 1))
r["ba"] = (r.degree >= 3).astype(float)
r["faminc"] = r.realinc * 2.87; r["ownInc"] = r.conrinc * 2.87
em = r.marital.isin([1, 2, 3, 4])
r["everdiv"] = np.where(r.marital == 3, 1.0, np.where((r.marital == 1) & r.divorce.notna(), (r.divorce == 1).astype(float), np.nan))
rows = []
for v in ["educ", "ba", "faminc", "ownInc", "prestg10", "sei10", "everdiv"]:
    q = r[r[v].notna()]
    a, b = q[q.weekly], q[~q.weekly]
    ma, mb = np.average(a[v], weights=a.w), np.average(b[v], weights=b.w)
    sd = np.sqrt((np.average((a[v] - ma) ** 2, weights=a.w) + np.average((b[v] - mb) ** 2, weights=b.w)) / 2)
    rows.append(dict(var=v, weekly=round(ma, 2), others=round(mb, 2), std_diff=round((ma - mb) / sd, 2),
                     n_weekly=len(a), n_others=len(b)))
out = pd.DataFrame(rows); print(out.to_string(index=False))
out.to_csv(Path(__file__).parent / "gss_weekly_profile.csv", index=False)
```

### `early_marriage_religion_chart.py`

```python
"""Religious early marriers: divorce risk by age at first marriage, and how selected they are.

Method
------
Data: NLSY79 (born 1957-64, interviewed 1979-2022). Built by nlsy79_extract.py and
nlsy79_extract_ses.py; numbers from nlsy79_early_marriage_divorce.py and nlsy79_weekly_profile.py.
First marriages that began in 1980 or later (4,471), so religious attendance, measured in 1979 at
ages 14-22, comes before the marriage. Weekly churchgoers = attended religious services once a week or
more in 1979 (R_REL-3 5-6). Start and end of the first marriage from the created variables
AGE1M / YRBG1M / MOBG1M / YREN1M / MOEN1M (latest report); how it ended from the first later survey
showing separated, divorced or widowed (MARSTAT-KEY). Dissolution = separation or divorce; widowhood
and the last interview are censoring.
A, B. Weighted Kaplan-Meier share of first marriages dissolved within 10 and 20 years, by age at
first marriage, with bootstrap 95% intervals (200 resamples). 1979 sample weights; military
subsample excluded.
C. Among people who first married at 20-23: standardized difference between weekly churchgoers and
everyone else ((mean_weekly - mean_others) / pooled SD), bootstrap 95% intervals. Family background
and test scores measured 1979-81 (before marriage); TIPI Big Five measured 2014-16 (ages 49-59),
each trait the mean of its two items with one reversed; schooling and family income in 2004.
Population sizes: weekly share of 1979 NLSY79 youth from the same data; weekly share of adults today
from the GSS (ATTEND 7-8, ages 30-59, 2010-2024; gss_weekly_attender_profile.py).
"""
import subprocess, sys
from pathlib import Path
import numpy as np, pandas as pd
import matplotlib.pyplot as plt

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
SUBDIR = "Divorce"


def main():
    fine = pd.read_csv(HERE / "nlsy79_dissolution_fine_age.csv")
    prof = pd.read_csv(HERE / "nlsy79_weekly_profile.csv")
    gss = pd.read_csv(HERE / "gss_weekly_profile.csv")
    pal = pb.apply()
    INK, INK2, MUTED, GRID = pal["INK"], pal["INK2"], pal["MUTED"], pal["GRID"]
    fig, axes = plt.subplots(1, 3, figsize=(15.5, 6.9), gridspec_kw=dict(width_ratios=[1, 1, 1.05]))
    fig.subplots_adjust(left=0.045, right=0.975, top=0.73, bottom=0.2, wspace=0.33)
    labs = ["≤19", "20–21", "22–23", "24–25", "26–27", "28–29", "30–32", "33+"]
    col = {"weekly+": pb.RED, "less than weekly": pb.NAVY}
    name = {"weekly+": "Weekly churchgoers", "less than weekly": "Everyone else"}
    for ax, h, ttl, ylim in [(axes[0], 10, "A   Dissolved within 10 years (%)", (0, 55)),
                             (axes[1], 20, "B   Dissolved within 20 years (%)", (0, 75))]:
        ax.axvspan(1.5, 3.5, color="#f0efec", lw=0, zorder=0)
        for g in ["less than weekly", "weekly+"]:
            d = fine[(fine.horizon == h) & (fine.relig2 == g)].set_index("fine").loc[labs]
            xs = np.arange(len(labs)) + (0.06 if g == "weekly+" else -0.06)
            ax.fill_between(xs, d.lo, d.hi, color=col[g], alpha=0.12, lw=0)
            ax.plot(xs, d.pct, color=col[g], lw=2.4, marker="o", ms=4.5)
        ax.set_xticks(range(len(labs))); ax.set_xticklabels(labs, fontsize=9.3)
        ax.set_xlabel("Age at first marriage", fontsize=9.5, color=INK2)
        ax.set_ylim(*ylim); ax.set_xlim(-0.4, 7.4)
        ax.set_title(ttl, loc="left", fontsize=11.5, fontweight="bold", color=INK, pad=10)
        ax.text(2.5, ylim[1] * 0.97, "Ages 22–25", ha="center", va="top", fontsize=8.6, color=MUTED)
    # direct labels on A
    a = fine[fine.horizon == 10]
    w20 = a[(a.relig2 == "weekly+") & (a.fine == "20–21")].pct.iat[0]
    o20 = a[(a.relig2 == "less than weekly") & (a.fine == "20–21")].pct.iat[0]
    axes[0].text(1.25, o20 + 3.5, name["less than weekly"], fontsize=10, fontweight="bold", color=INK, ha="left")
    axes[0].text(0.15, 12.5, name["weekly+"], fontsize=10, fontweight="bold", color=INK, ha="left")

    # C: selection among people married at 20-23
    ax = axes[2]
    p = prof[prof["sample"] == "married at 20-23"].dropna(subset=["std_diff"])
    order = ["Parents' schooling (1979)", "Family income (1979)", "AFQT (1981)", "Self-esteem (1980)",
             "Internal locus of control (1979)", "Conscientiousness", "Emotional stability", "Agreeableness",
             "Extraversion", "Openness", "Own schooling (2004)", "Family income (2004)"]
    p = p.set_index("label").loc[order]
    ys = np.arange(len(order))[::-1]
    ax.axvspan(-0.2, 0.2, color="#f0efec", lw=0, zorder=0)
    ax.axvline(0, color=INK2, lw=1)
    ax.hlines(ys, p.lo, p.hi, color=pb.RED, lw=1.6, alpha=0.6)
    ax.scatter(p.std_diff, ys, color=pb.RED, s=34, zorder=3)
    ax.set_yticks(ys); ax.set_yticklabels([o.replace(" (", "\n(") if len(o) > 24 else o for o in order], fontsize=8.8)
    ax.set_xlim(-0.5, 0.75); ax.yaxis.grid(False); ax.xaxis.grid(True, color=GRID, lw=0.8)
    for yv, txt in [(ys[0] + 0.55, "Before marriage"), (ys[5] + 0.3, "Big Five, ages 49–59"), (ys[10] + 0.3, "Adult outcomes")]:
        ax.text(0.74, yv, txt, fontsize=8.4, color=MUTED, ha="right", va="center", style="italic")
    for yv in (ys[4] - 0.5, ys[9] - 0.5):
        ax.axhline(yv, color=GRID, lw=0.8)
    ax.text(0.22, -1.0, "← shaded: small (under 0.2 SD)", fontsize=8.4, color=MUTED, ha="left", va="center")
    ax.set_xlabel("Weekly churchgoers vs others (standard deviations)", fontsize=9.5, color=INK2)
    ax.set_ylim(-1.6, len(order) - 0.4)
    ax.set_title("C   How different are religious early marriers?", loc="left", fontsize=11.5,
                 fontweight="bold", color=INK, pad=10)

    allp = prof[prof["sample"] == "all"].set_index("var")
    fig.text(0.03, 0.93, "Weekly churchgoers who marry at 22–23 divorce about as often as those who wait",
             fontsize=17.5, fontweight="bold", color=INK)
    fig.text(0.03, 0.895,
             "Among Americans born 1957–64, divorce risk for weekly churchgoers bottoms out by 22–23 and stays flat; for everyone "
             "else it takes until 24–25. Teen marriages stay\nrisky for both. Religious early marriers are only mildly selected: "
             "a little smarter, more schooled and more agreeable, about as conscientious. "
             "About 1 in 5 adults attends weekly today.",
             fontsize=11, color=INK2, va="top")
    foot = ("Source: NLSY79, 4,471 first marriages begun 1980 or later; church attendance measured in 1979 at ages 14–22, "
            "before the marriage (weekly or more: 32% of the cohort then; 10% were\nweekly churchgoers who first married at "
            "20–23). Dissolution = separation or divorce; widowhood censored. Weighted Kaplan–Meier, bootstrap 95% bands. "
            "C: people first married at 20–23;\nBig Five from the TIPI, measured decades after marriage. Today's weekly share "
            "(about 20% of adults 30–59, 18% in the 2020s) from the General Social Survey. Descriptive, not causal.")
    fig.text(0.03, 0.035, foot, fontsize=7.8, color=MUTED, linespacing=1.55)

    out = NOTES / "Unwatermarked graphs" / SUBDIR / "early_marriage_religion_divorce.png"
    out.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(out, dpi=200, facecolor=pal["SURFACE"])
    plt.close(fig)
    wm = NOTES / SUBDIR / (out.stem + "_wm.png")
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)],
                   check=True)
    print(out, wm, sep="\n")


if __name__ == "__main__":
    main()
```

### `weekly_vs_sipp_chart.py`

```python
"""Weekly churchgoers (NLSY79) vs all US first marriages (SIPP 2025): divorce within 10 years by age
at first marriage.

Method
------
Red line, weekly churchgoers: NLSY79, first marriages begun 1980 or later, respondents who attended
religious services once a week or more in 1979 (ages 14-22, before the marriage). Weighted
Kaplan-Meier share separated or divorced within 10 years, bootstrap 95% band; numbers from
nlsy79_early_marriage_divorce.py (nlsy79_dissolution_fine_age.csv, horizon 10, weekly+).
Navy line, all Americans: SIPP 2025 public-use file (panels 2022-2025), retrospective marital
histories, men and women whose first marriage began 1980-2014 (so 10 years are observed). Outcome:
first marriage ended in divorce (EWIDIV1 = 2) with the separation within 10 years of the wedding
(TSEP1_YR - TMAR1_YR <= 10). Age at marriage = TMAR1_YR - (2024 - age in Dec 2024), +/-1 year.
Weighted by WPFINWGT; 95% interval from the normal approximation with Kish effective n. Recomputed
here on the same age bins as the NLSY79 line (same method as notebooks/divorce/
divorce_by_marriage_age_data.py).
The two sources differ: NLSY79 counts separations that never became divorces, and covers one cohort
(born 1957-64); SIPP covers everyone alive in 2022-25 who first married 1980-2014. Points are plotted
at the mean age of each bin.
"""
import subprocess, sys
from pathlib import Path
import numpy as np, pandas as pd
import matplotlib.pyplot as plt

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

HERE = Path(__file__).resolve().parent
SIPP = HERE.parent / "us_public_data" / "sipp" / "sipp2025_marhist.parquet"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
BINS = [("≤19", 16, 19), ("20–21", 20, 21), ("22–23", 22, 23), ("24–25", 24, 25), ("26–27", 26, 27),
        ("28–29", 28, 29), ("30–32", 30, 32), ("33+", 33, 45)]
XPOS = {"≤19": 18.6, "20–21": 20.5, "22–23": 22.5, "24–25": 24.5, "26–27": 26.5, "28–29": 28.5,
        "30–32": 31, "33+": 35.5}


def sipp_bins():
    d = pd.read_parquet(SIPP)
    d = d[(d.MONTHCODE == 12) & d.TMAR1_YR.between(1980, 2014)].copy()
    d["mar_age"] = d.TMAR1_YR - (2024 - d.TAGE)
    d = d[d.mar_age.between(16, 45)]
    d["div10"] = ((d.EWIDIV1 == 2) & ((d.TSEP1_YR - d.TMAR1_YR) <= 10)).astype(float)
    rows = []
    for lab, a0, a1 in BINS:
        g = d[d.mar_age.between(a0, a1)]
        w = g.WPFINWGT.values; p = (w * g.div10.values).sum() / w.sum()
        neff = w.sum() ** 2 / (w ** 2).sum(); se = np.sqrt(p * (1 - p) / neff)
        rows.append(dict(label=lab, pct=100 * p, lo=100 * (p - 1.96 * se), hi=100 * (p + 1.96 * se), n=len(g)))
    out = pd.DataFrame(rows)
    out.to_csv(HERE / "sipp_div10_same_bins.csv", index=False)
    return out, len(d)


def main():
    s, n_sipp = sipp_bins()
    f = pd.read_csv(HERE / "nlsy79_dissolution_fine_age.csv")
    wk = f[(f.horizon == 10) & (f.relig2 == "weekly+")].set_index("fine").loc[[b[0] for b in BINS]].reset_index()
    print(s.round(1).to_string(index=False)); print(wk[["fine", "pct", "lo", "hi", "n"]].to_string(index=False))
    pal = pb.apply()
    INK, INK2, MUTED, GRID = pal["INK"], pal["INK2"], pal["MUTED"], pal["GRID"]
    fig, ax = plt.subplots(figsize=(11, 7))
    fig.subplots_adjust(left=0.07, right=0.96, top=0.76, bottom=0.2)
    xs = [XPOS[b[0]] for b in BINS]
    ax.fill_between(xs, s.lo, s.hi, color=pb.NAVY, alpha=0.12, lw=0)
    ax.plot(xs, s.pct, color=pb.NAVY, lw=2.4, marker="o", ms=5)
    ax.fill_between(xs, wk.lo, wk.hi, color=pb.RED, alpha=0.14, lw=0)
    ax.plot(xs, wk.pct, color=pb.RED, lw=2.8, marker="o", ms=5.5)
    for x0, r, n in zip(xs, wk.pct, s.pct):
        red_up = r >= n
        ax.text(x0, r + (2.0 if red_up else -3.2), f"{r:.0f}%", ha="center", va="bottom" if red_up else "top",
                fontsize=9.5, fontweight="bold", color=INK)
        ax.text(x0, n + (-3.2 if red_up else 2.0), f"{n:.0f}%", ha="center", va="top" if red_up else "bottom",
                fontsize=9.5, color=INK2)
    ax.text(21.3, 46.5, "All US first marriages", fontsize=11, fontweight="bold", color=INK, va="center")
    ax.text(17.8, 16.5, "Weekly churchgoers", fontsize=11, fontweight="bold", color=INK, va="center")
    ax.set_xticks(xs); ax.set_xticklabels([b[0] for b in BINS], fontsize=10)
    ax.set_xlim(17.6, 36.4); ax.set_ylim(0, 60)
    ax.set_yticks(range(0, 61, 10)); ax.set_yticklabels([f"{v}%" for v in range(0, 61, 10)], fontsize=10)
    ax.set_xlabel("Age at first marriage", fontsize=10.5, color=INK2)
    ax.set_title("Divorced or separated within 10 years of the wedding", loc="left", fontsize=12, fontweight="bold",
                 color=INK, pad=10)
    w22 = wk.set_index("fine").pct["22–23"]
    s_match = s.set_index("label").pct
    fig.text(0.04, 0.93, "Churchgoers who marry at 22 do about as well as other Americans who wait until 26",
             fontsize=17, fontweight="bold", color=INK)
    fig.text(0.04, 0.893,
             f"Weekly churchgoers who first married at 22–23 saw {w22:.0f}% of those marriages end within 10 years, "
             f"about the rate for all Americans\nwho married at 26–27 ({s_match['26–27']:.0f}%). "
             "From the mid-20s on the two lines meet. Teen marriages are risky for everyone.",
             fontsize=11, color=INK2, va="top")
    foot = ("Sources: red, NLSY79 (born 1957–64), 1,656 first marriages begun 1980 or later by people who attended religious "
            "services weekly or more in 1979, at ages 14–22; separated or divorced,\nweighted Kaplan–Meier. Navy, Census "
            f"SIPP 2025, {n_sipp:,} first marriages begun 1980–2014, all adults; divorced, with the separation within 10 years, "
            "weighted. Bands: 95% intervals. The sources differ\nin cohort and in counting separations that never became "
            "divorces, so compare shapes more than exact levels. Descriptive, not causal: churchgoers who marry young are a "
            "selected group.")
    fig.text(0.04, 0.035, foot, fontsize=7.8, color=MUTED, linespacing=1.55)
    out = NOTES / "Unwatermarked graphs" / "churchgoers_vs_all_divorce_by_marriage_age.png"
    out.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(out, dpi=200, facecolor=pal["SURFACE"])
    plt.close(fig)
    wm = NOTES / (out.stem + "_wm.png")
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)],
                   check=True)
    print(out, wm, sep="\n")


if __name__ == "__main__":
    main()
```
