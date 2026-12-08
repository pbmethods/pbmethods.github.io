# Is the teen-marriage divorce gap just who marries young? Selection checks in the NLSY79 (nested models, Gelbach decomposition, sibling fixed effects, Oster bounds)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-08.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/early-marriage-selection/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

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

### `nlsy79_extract_selection.py`

```text
Extract NLSY79 pre-marriage selection measures for the age-at-marriage selection analysis.

Pulls from the full NLSY79 1979-2022 CSV (inside nlsy79_all_1979-2022.zip), variable IDs read from the codebook
(.cdb), one row per respondent:
  - CASEID, HHID (1979 household; respondents sharing one are siblings, used for sibling fixed effects)
  - FAM-7 (who R lived with at age 14), FAM-RES (South at 14), FAM-6 (urban/rural at 14), POVSTATUS (1979: family
    in poverty in 1978)
  - DELIN-1..DELIN-20 (1980 self-reported illegal activity in the past year, counts), POLICE-1/2/3 (1980: ever
    stopped / charged / convicted, excluding minor traffic)
  - Q11-9 weight (1981, pounds) and HEALTH-HEIGHT (1981 and 1985, inches) for BMI
  - HGCREV00/02/04/06 (highest grade completed, revised), for the mediator model
  - C1DOB??~Y / ~M (2000-2022 rounds; date of birth of first child, created), to flag a birth before the wedding
Output: us_public_data/nlsy/nlsy79_selection_extract.parquet
```

### `nlsy79_selection_decomp.py`

```text
How much of the early-marriage divorce gap is selection? NLSY79 nested models, Gelbach decomposition, sibling
fixed effects and Oster bounds.

Run:  uv run --with pandas,pyarrow,numpy,statsmodels python notebooks/early_marriage_divorce/nlsy79_selection_decomp.py
Inputs (notebooks/us_public_data/nlsy/): nlsy79_marriage_extract.parquet (nlsy79_extract.py),
nlsy79_ses_extract.parquet (nlsy79_extract_ses.py), nlsy79_selection_extract.parquet (nlsy79_extract_selection.py).
Writes, next to this script: selection_nested.csv, selection_gelbach.csv, selection_adjusted_rates.csv,
selection_robustness.csv.

Sample (same rules as nlsy79_early_marriage_divorce.py): NLSY79 respondents (born 1957-64), military subsample
excluded, whose first marriage began in 1980 or later. Start and end of the first marriage from the created variables
AGE1M / YRBG1M / MOBG1M / YREN1M / MOEN1M (latest report); how it ended from the first later survey showing separated,
divorced or widowed (MARSTAT-KEY). Outcome: dissolved (separated or divorced) within 10 years of the wedding, among
marriages observed for 10 years or dissolved before that (widowhood counts as not dissolved). Weighted by the 1979
sample weight.

Age at first marriage, in bins: 19 or younger, 20-22, 23-25, 26-29 (reference), 30+.

Covariate groups, all measured in 1979-81 (before nearly all of these marriages):
  base        sex, birth year (dummies)
  race        NLSY79 race/ethnicity sample (Hispanic, Black, other)
  family      mother's and father's highest grade, log 1979 family income, family in poverty (1978), lived with both
              parents at 14, South and rural at 14, religion raised (none, Catholic, Baptist, other Protestant, other),
              1979 religious attendance
  cognition   AFQT percentile (1981), Rotter locus of control (1979), Rosenberg self-esteem (1980)
  behaviour   1980 delinquency index (number of 17 illegal activities done in the past year: property damage, fights,
              theft, shoplifting, force, assault, threats, marijuana, other drugs, selling drugs, cons, car theft,
              burglary, fencing, gambling), ever charged and ever convicted (1980), first child born before the wedding
              (created first-child birth date), pregnant at the wedding (first child born 0-7 months after it),
              1981 body-mass index (weight and height in 1981) and obese (BMI >= 30)
  mediator    highest grade completed by 2004 (reported separately: schooling partly follows from marrying young)
Missing covariates are filled with the weighted mean and flagged with a missing indicator, so every model uses the same
people.

Models: weighted linear probability models of 10-year dissolution on the age bins, adding the groups in order
(M0 base; M1 +race; M2 +family; M3 +cognition; M4 +behaviour; M5 +mediator), standard errors clustered by 1979
household (siblings share one).
Gelbach (2016) decomposition of the change in each age coefficient from M0 to M4: for every added covariate x, regress
x on the age bins and base controls (weighted) to get Gamma_x, and its contribution is Gamma_x * beta_x from M4;
contributions add up exactly to the change, and do not depend on the order groups are added.
Uncertainty: 300 bootstrap resamples of 1979 households; 90% intervals (5th-95th percentiles).
Adjusted rates: average M0 and M4 predictions with everyone set to each age bin (so the 26-29 rate is the reference
level and the other bins differ by their coefficients).
Unobservables:
  - Sibling fixed effects: M4 controls plus 1979-household dummies (LSDV, SEs clustered by household), among households with 2+ siblings in the
    sample; compares siblings who married at different ages. Family-level traits drop out; individual traits do not.
  - Oster (2019): with Rmax = 1.3, 2 and 3 x R2(M4), the bias-adjusted coefficient at delta = 1 and the delta needed
    to drive the coefficient to zero. R2 is low for a binary outcome, so 1.3x is a weak test; 2x and 3x are reported.
Robustness: marriages begun 1982 or later (all covariates measured before the wedding); women only; men only.
```

### `early_marriage_selection_chart.py`

```text
Is the teen-marriage divorce gap just "the kind of people who marry young"? NLSY79 selection checks, charted.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/early_marriage_divorce/early_marriage_selection_chart.py
Data: selection_adjusted_rates.csv, selection_nested.csv, selection_gelbach.csv and selection_robustness.csv, built by
nlsy79_selection_decomp.py (see its docstring for the full method). In short:
  - NLSY79 (born 1957-64), first marriages begun 1980+, observed 10 years or dissolved before (n = 4,295); outcome
    separated or divorced within 10 years; weighted by the 1979 sample weight.
  - Panel A: 10-year dissolution by age at first marriage. Gray: adjusted only for sex and birth year. Navy (red for the
    teen bin): average predicted rate if everyone had the same pre-marriage profile (race; parents' schooling, family
    income and poverty, intact family at 14, South/rural at 14, religion raised and 1979 attendance; AFQT, locus of
    control, self-esteem; 1980 delinquency, ever charged or convicted, birth before the wedding, pregnant at the
    wedding, 1981 BMI), from a weighted linear probability model.
  - Panel B: the teen gap (19 or younger vs 26-29, percentage points) under each check, with 95% intervals clustered by
    1979 household: raw; with the pre-marriage controls; plus schooling by 2004 (a mediator); within families (sibling
    fixed effects, 839 households); and Oster (2019) bias-adjusted values if unmeasured traits mattered as much as the
    measured ones (delta = 1), at Rmax = 1.3, 2 and 3 x the controlled R2 (no intervals).
  - Subtitle split of the explained part: Gelbach (2016) decomposition by covariate group.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to its Unwatermarked graphs/:
  early_marriage_selection.png
```

## Results

### `selection_adjusted_rates.csv`

| age | raw (sex, birth year) | pre-marriage controls | + schooling by 2004 |
|---|---|---|---|
| 19 or younger | 0.427 | 0.397 | 0.392 |
| 20-22 | 0.309 | 0.307 | 0.303 |
| 23-25 | 0.237 | 0.244 | 0.244 |
| 26-29 | 0.220 | 0.231 | 0.232 |
| 30+ | 0.174 | 0.172 | 0.177 |

### `selection_nested.csv`

| model | age | coef | lo | hi | r2 | n |
|---|---|---|---|---|---|---|
| M0 | 19 or younger | 0.207 | 0.140 | 0.274 | 0.034 | 4295 |
| M0 | 20-22 | 0.089 | 0.043 | 0.136 | 0.034 | 4295 |
| M0 | 23-25 | 0.018 | -0.025 | 0.060 | 0.034 | 4295 |
| M0 | 30+ | -0.046 | -0.089 | -0.003 | 0.034 | 4295 |
| M1 | 19 or younger | 0.213 | 0.146 | 0.280 | 0.037 | 4295 |
| M1 | 20-22 | 0.090 | 0.043 | 0.137 | 0.037 | 4295 |
| M1 | 23-25 | 0.019 | -0.024 | 0.062 | 0.037 | 4295 |
| M1 | 30+ | -0.048 | -0.091 | -0.005 | 0.037 | 4295 |
| M2 | 19 or younger | 0.190 | 0.122 | 0.258 | 0.052 | 4295 |
| M2 | 20-22 | 0.081 | 0.034 | 0.127 | 0.052 | 4295 |
| M2 | 23-25 | 0.015 | -0.028 | 0.058 | 0.052 | 4295 |
| M2 | 30+ | -0.052 | -0.095 | -0.009 | 0.052 | 4295 |
| M3 | 19 or younger | 0.175 | 0.106 | 0.243 | 0.058 | 4295 |
| M3 | 20-22 | 0.077 | 0.030 | 0.123 | 0.058 | 4295 |
| M3 | 23-25 | 0.012 | -0.031 | 0.055 | 0.058 | 4295 |
| M3 | 30+ | -0.056 | -0.099 | -0.013 | 0.058 | 4295 |
| M4 | 19 or younger | 0.166 | 0.098 | 0.234 | 0.072 | 4295 |
| M4 | 20-22 | 0.076 | 0.029 | 0.123 | 0.072 | 4295 |
| M4 | 23-25 | 0.013 | -0.029 | 0.055 | 0.072 | 4295 |
| M4 | 30+ | -0.059 | -0.102 | -0.016 | 0.072 | 4295 |
| M5 | 19 or younger | 0.159 | 0.091 | 0.228 | 0.074 | 4295 |
| M5 | 20-22 | 0.071 | 0.024 | 0.118 | 0.074 | 4295 |
| M5 | 23-25 | 0.012 | -0.030 | 0.055 | 0.074 | 4295 |
| M5 | 30+ | -0.056 | -0.099 | -0.012 | 0.074 | 4295 |

### `selection_gelbach.csv`

| age | raw | controlled | explained | share_explained | share_lo | share_hi | raw_lo | raw_hi | controlled_lo | controlled_hi | race | race_lo | race_hi | family | family_lo | family_hi | cognition | cognition_lo | cognition_hi | behaviour | behaviour_lo | behaviour_hi |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 19 or younger | 0.207 | 0.166 | 0.041 | 0.199 | 0.104 | 0.317 | 0.153 | 0.258 | 0.112 | 0.215 | -0.001 | -0.004 | 0.002 | 0.014 | 0.002 | 0.026 | 0.017 | 0.003 | 0.030 | 0.011 | -0.001 | 0.024 |
| 20-22 | 0.089 | 0.076 | 0.013 | 0.147 | 0.025 | 0.338 | 0.052 | 0.126 | 0.038 | 0.113 | -0.001 | -0.002 | 0.000 | 0.006 | -0.001 | 0.014 | 0.007 | -0.001 | 0.013 | 0.000 | -0.006 | 0.008 |
| 23-25 | 0.018 | 0.013 | 0.005 | 0.264 | -0.810 | 2.240 | -0.014 | 0.052 | -0.018 | 0.049 | 0.000 | -0.001 | 0.001 | 0.002 | -0.003 | 0.008 | 0.002 | -0.002 | 0.006 | -0.000 | -0.007 | 0.007 |
| 30+ | -0.046 | -0.059 | 0.013 | -0.291 | -1.338 | -0.013 | -0.081 | -0.007 | -0.093 | -0.020 | 0.000 | -0.002 | 0.002 | 0.004 | -0.002 | 0.009 | 0.005 | -0.001 | 0.011 | 0.005 | -0.003 | 0.014 |

### `selection_robustness.csv`

| check | age | coef | lo | hi | n | note |
|---|---|---|---|---|---|---|
| sibling FE (M4 controls) | 19 or younger | 0.155 | -0.044 | 0.354 | 1828 | 839 households, 663 with siblings in different age bins |
| sibling FE (M4 controls) | 20-22 | 0.025 | -0.096 | 0.147 | 1828 | 839 households, 663 with siblings in different age bins |
| sibling FE (M4 controls) | 23-25 | 0.049 | -0.069 | 0.168 | 1828 | 839 households, 663 with siblings in different age bins |
| sibling FE (M4 controls) | 30+ | -0.060 | -0.174 | 0.054 | 1828 | 839 households, 663 with siblings in different age bins |
| Oster beta at delta=1 (Rmax=1.3 R2) | 19 or younger | 0.142 |  |  | 4295 | delta for zero = 7.10; R2 0.034 -> 0.072 |
| Oster beta at delta=1 (Rmax=1.3 R2) | 20-22 | 0.069 |  |  | 4295 | delta for zero = 10.22; R2 0.034 -> 0.072 |
| Oster beta at delta=1 (Rmax=1.3 R2) | 23-25 | 0.010 |  |  | 4295 | delta for zero = 4.93; R2 0.034 -> 0.072 |
| Oster beta at delta=1 (Rmax=1.3 R2) | 30+ | -0.066 |  |  | 4295 | delta for zero = -7.83; R2 0.034 -> 0.072 |
| Oster beta at delta=1 (Rmax=2.0 R2) | 19 or younger | 0.088 |  |  | 4295 | delta for zero = 2.13; R2 0.034 -> 0.072 |
| Oster beta at delta=1 (Rmax=2.0 R2) | 20-22 | 0.051 |  |  | 4295 | delta for zero = 3.07; R2 0.034 -> 0.072 |
| Oster beta at delta=1 (Rmax=2.0 R2) | 23-25 | 0.004 |  |  | 4295 | delta for zero = 1.48; R2 0.034 -> 0.072 |
| Oster beta at delta=1 (Rmax=2.0 R2) | 30+ | -0.084 |  |  | 4295 | delta for zero = -2.35; R2 0.034 -> 0.072 |
| Oster beta at delta=1 (Rmax=3.0 R2) | 19 or younger | 0.010 |  |  | 4295 | delta for zero = 1.07; R2 0.034 -> 0.072 |
| Oster beta at delta=1 (Rmax=3.0 R2) | 20-22 | 0.026 |  |  | 4295 | delta for zero = 1.53; R2 0.034 -> 0.072 |
| Oster beta at delta=1 (Rmax=3.0 R2) | 23-25 | -0.004 |  |  | 4295 | delta for zero = 0.74; R2 0.034 -> 0.072 |
| Oster beta at delta=1 (Rmax=3.0 R2) | 30+ | -0.109 |  |  | 4295 | delta for zero = -1.17; R2 0.034 -> 0.072 |
| marriages begun 1982+ | 19 or younger | 0.158 |  |  | 3647 | raw 0.196; share explained 0.19 |
| marriages begun 1982+ | 20-22 | 0.070 |  |  | 3647 | raw 0.085; share explained 0.17 |
| marriages begun 1982+ | 23-25 | 0.015 |  |  | 3647 | raw 0.021; share explained 0.28 |
| marriages begun 1982+ | 30+ | -0.060 |  |  | 3647 | raw -0.046; share explained -0.31 |
| women | 19 or younger | 0.195 |  |  | 2198 | raw 0.211; share explained 0.08 |
| women | 20-22 | 0.112 |  |  | 2198 | raw 0.111; share explained -0.01 |
| women | 23-25 | 0.008 |  |  | 2198 | raw 0.009; share explained 0.09 |
| women | 30+ | -0.050 |  |  | 2198 | raw -0.037; share explained -0.37 |
| men | 19 or younger | 0.135 |  |  | 2097 | raw 0.209; share explained 0.36 |
| men | 20-22 | 0.038 |  |  | 2097 | raw 0.061; share explained 0.38 |
| men | 23-25 | 0.017 |  |  | 2097 | raw 0.025; share explained 0.33 |
| men | 30+ | -0.066 |  |  | 2097 | raw -0.054; share explained -0.23 |

## Notes and caveats

# Caveats: how much of the early-marriage divorce gap is selection?

- **"Explained" means explained by the traits measured here.** These include race, family background (parents'
  schooling, family income and poverty, intact family, region, religion and attendance), AFQT, locus of control,
  self-esteem, 1980 delinquency and police record, a birth before the wedding or a pregnancy at it, and 1981 BMI. They
  account for about a fifth of the teen gap. Traits the NLSY79 did not measure before marriage (impulsivity,
  conscientiousness, infidelity-proneness, the spouse's own traits) could explain much more.
- **The measured traits explain little of divorce overall** (R² rises from 0.03 to 0.07), so the Oster bounds hinge on
  how much an ideal set of controls could explain (Rmax). At 1.3× and 2× the R² with controls, a large teen gap
  survives (14 and 9 points). At 3×, it shrinks to about 1 point. The data can't pick between these.
- **Within families the estimates are noisy.** Comparing siblings who married at different ages (839 households) gives
  a teen gap of 15.5 points, but the 95% interval runs from −4 to +35. For 20–22 the sibling gap is 2.5 points
  (−10 to +15), much smaller than the 7.6 points after controls. That suggests family-level selection for that group,
  but the intervals overlap.
- **Timing of measures.** Covariates come from 1979–81. Marriages begun in 1980–81 can predate a few of them; a
  1982+ robustness cut gives the same answer (19% explained).
- **Schooling is a mediator, not a control.** Marrying young cuts schooling short, so adding years of school completed
  by 2004 would partly control away the effect itself. It is shown separately and changes little (16.6 → 15.9).
- **Dissolution = separation or divorce** within 10 years; widowhood counts as intact. One cohort (born 1957–64),
  weddings 1980–2012; divorce is lower for recent marriages.
- **Men and women differ:** the measured traits explain 8% of the teen gap for women and 36% for men.
- **Delinquency is measured at ages 15–23** in 1980. Older respondents had aged out of some items, which adds noise.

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

### `nlsy79_extract_selection.py`

```python
"""Extract NLSY79 pre-marriage selection measures for the age-at-marriage selection analysis.

Pulls from the full NLSY79 1979-2022 CSV (inside nlsy79_all_1979-2022.zip), variable IDs read from the codebook
(.cdb), one row per respondent:
  - CASEID, HHID (1979 household; respondents sharing one are siblings, used for sibling fixed effects)
  - FAM-7 (who R lived with at age 14), FAM-RES (South at 14), FAM-6 (urban/rural at 14), POVSTATUS (1979: family
    in poverty in 1978)
  - DELIN-1..DELIN-20 (1980 self-reported illegal activity in the past year, counts), POLICE-1/2/3 (1980: ever
    stopped / charged / convicted, excluding minor traffic)
  - Q11-9 weight (1981, pounds) and HEALTH-HEIGHT (1981 and 1985, inches) for BMI
  - HGCREV00/02/04/06 (highest grade completed, revised), for the mediator model
  - C1DOB??~Y / ~M (2000-2022 rounds; date of birth of first child, created), to flag a birth before the wedding
Output: us_public_data/nlsy/nlsy79_selection_extract.parquet
"""
import re
import subprocess
from pathlib import Path

import pandas as pd
import pyarrow as pa
import pyarrow.csv as pc

N = Path(__file__).resolve().parents[1] / "us_public_data" / "nlsy"
CDB = N / "nlsy79_meta" / "nlsy79_all_1979-2022.cdb"
TAGS = re.compile(r"^(CASEID|HHID|FAM-7|FAM-RES|FAM-6|POVSTATUS|DELIN-\d+|POLICE-[123]|Q11-9|HEALTH-HEIGHT|"
                  r"HGCREV0[0246]|C1DOB\d\d~[YM])$")
YEARS = {"CASEID": {"1979"}, "HHID": {"1979"}, "FAM-7": {"1979"}, "FAM-RES": {"1979"}, "FAM-6": {"1979"},
         "POVSTATUS": {"1979"}, "Q11-9": {"1981"}, "HEALTH-HEIGHT": {"1981", "1985"}}

meta = []
for line in open(CDB, errors="replace"):
    m = re.match(r"^([A-Z])(\d{5})\.(\d{2})\s+\[(\S+)\]\s+Survey Year: (\S+)", line)
    if not m or not TAGS.match(m[4]):
        continue
    tag, yr = m[4], m[5]
    if tag in YEARS and yr not in YEARS[tag]:
        continue
    if tag.startswith(("DELIN", "POLICE")) and yr != "1980":
        continue
    meta.append((f"{m[1]}{m[2]}{m[3]}", tag, yr))
meta = pd.DataFrame(meta, columns=["vid", "tag", "year"]).drop_duplicates("vid")
print(len(meta), "columns:", sorted(meta.tag.unique()))
src = subprocess.Popen(["unzip", "-p", str(N / "nlsy79_all_1979-2022.zip"), "nlsy79_all_1979-2022.csv"],
                       stdout=subprocess.PIPE).stdout
tbl = pc.read_csv(src, read_options=pc.ReadOptions(block_size=256 << 20),
                  convert_options=pc.ConvertOptions(include_columns=list(meta.vid),
                                                    column_types={c: pa.int64() for c in meta.vid}))
df = tbl.to_pandas()
df.columns = [f"{t}|{y}" for t, y in meta.set_index("vid").loc[df.columns, ["tag", "year"]].itertuples(index=False)]
df.to_parquet(N / "nlsy79_selection_extract.parquet", index=False)
print(df.shape)
```

### `nlsy79_selection_decomp.py`

```python
"""How much of the early-marriage divorce gap is selection? NLSY79 nested models, Gelbach decomposition, sibling
fixed effects and Oster bounds.

Run:  uv run --with pandas,pyarrow,numpy,statsmodels python notebooks/early_marriage_divorce/nlsy79_selection_decomp.py
Inputs (notebooks/us_public_data/nlsy/): nlsy79_marriage_extract.parquet (nlsy79_extract.py),
nlsy79_ses_extract.parquet (nlsy79_extract_ses.py), nlsy79_selection_extract.parquet (nlsy79_extract_selection.py).
Writes, next to this script: selection_nested.csv, selection_gelbach.csv, selection_adjusted_rates.csv,
selection_robustness.csv.

Sample (same rules as nlsy79_early_marriage_divorce.py): NLSY79 respondents (born 1957-64), military subsample
excluded, whose first marriage began in 1980 or later. Start and end of the first marriage from the created variables
AGE1M / YRBG1M / MOBG1M / YREN1M / MOEN1M (latest report); how it ended from the first later survey showing separated,
divorced or widowed (MARSTAT-KEY). Outcome: dissolved (separated or divorced) within 10 years of the wedding, among
marriages observed for 10 years or dissolved before that (widowhood counts as not dissolved). Weighted by the 1979
sample weight.

Age at first marriage, in bins: 19 or younger, 20-22, 23-25, 26-29 (reference), 30+.

Covariate groups, all measured in 1979-81 (before nearly all of these marriages):
  base        sex, birth year (dummies)
  race        NLSY79 race/ethnicity sample (Hispanic, Black, other)
  family      mother's and father's highest grade, log 1979 family income, family in poverty (1978), lived with both
              parents at 14, South and rural at 14, religion raised (none, Catholic, Baptist, other Protestant, other),
              1979 religious attendance
  cognition   AFQT percentile (1981), Rotter locus of control (1979), Rosenberg self-esteem (1980)
  behaviour   1980 delinquency index (number of 17 illegal activities done in the past year: property damage, fights,
              theft, shoplifting, force, assault, threats, marijuana, other drugs, selling drugs, cons, car theft,
              burglary, fencing, gambling), ever charged and ever convicted (1980), first child born before the wedding
              (created first-child birth date), pregnant at the wedding (first child born 0-7 months after it),
              1981 body-mass index (weight and height in 1981) and obese (BMI >= 30)
  mediator    highest grade completed by 2004 (reported separately: schooling partly follows from marrying young)
Missing covariates are filled with the weighted mean and flagged with a missing indicator, so every model uses the same
people.

Models: weighted linear probability models of 10-year dissolution on the age bins, adding the groups in order
(M0 base; M1 +race; M2 +family; M3 +cognition; M4 +behaviour; M5 +mediator), standard errors clustered by 1979
household (siblings share one).
Gelbach (2016) decomposition of the change in each age coefficient from M0 to M4: for every added covariate x, regress
x on the age bins and base controls (weighted) to get Gamma_x, and its contribution is Gamma_x * beta_x from M4;
contributions add up exactly to the change, and do not depend on the order groups are added.
Uncertainty: 300 bootstrap resamples of 1979 households; 90% intervals (5th-95th percentiles).
Adjusted rates: average M0 and M4 predictions with everyone set to each age bin (so the 26-29 rate is the reference
level and the other bins differ by their coefficients).
Unobservables:
  - Sibling fixed effects: M4 controls plus 1979-household dummies (LSDV, SEs clustered by household), among households with 2+ siblings in the
    sample; compares siblings who married at different ages. Family-level traits drop out; individual traits do not.
  - Oster (2019): with Rmax = 1.3, 2 and 3 x R2(M4), the bias-adjusted coefficient at delta = 1 and the delta needed
    to drive the coefficient to zero. R2 is low for a binary outcome, so 1.3x is a weak test; 2x and 3x are reported.
Robustness: marriages begun 1982 or later (all covariates measured before the wedding); women only; men only.
"""
from pathlib import Path

import warnings

import numpy as np
import pandas as pd
import statsmodels.api as sm

HERE = Path(__file__).resolve().parent
NL = HERE.parents[0] / "us_public_data" / "nlsy"
AGE_BINS = [0, 19, 22, 25, 29, 99]
AGE_LAB = ["19 or younger", "20-22", "23-25", "26-29", "30+"]
REF = "26-29"
HORIZON = 10
DELIN_ITEMS = range(4, 21)
B = 300
RNG = np.random.default_rng(20261208)
warnings.filterwarnings("ignore")


# ---------- sample: same build as nlsy79_early_marriage_divorce.py ----------
def build():
    d = pd.read_parquet(NL / "nlsy79_marriage_extract.parquet")

    def col(tag, yr=None):
        c = [k for k in d.columns if k.split("|")[0] == tag and (yr is None or k.split("|")[1] == yr)]
        return d[c[0]]

    def latest(prefix):
        cs = sorted([c for c in d.columns if c.split("|")[0].startswith(prefix) and c.split("|")[1].isdigit()],
                    key=lambda c: int(c.split("|")[1]))
        return d[cs].where(d[cs] >= -998).ffill(axis=1).iloc[:, -1]

    x = pd.DataFrame({"id": col("CASEID"), "sex": col("SAMPLE_SEX"), "sid": col("SAMPLE_ID"),
                      "race": col("SAMPLE_RACE"), "w": col("SAMPWEIGHT", "1979"), "byr": col("Q1-3_A~Y", "1979"),
                      "relraised": col("R_REL-1", "1979"), "attend": col("R_REL-3", "1979"),
                      "rotter": col("ROTTER_SCORE", "1979"), "rosen": col("ROSENBERG_IRT_SCORE", "1980"),
                      "afqt": col("AFQT-3", "1981")})
    x["age1"], x["yb"], x["mb"] = latest("AGE1M"), latest("YRBG1M"), latest("MOBG1M")
    x["ye"], x["me"] = latest("YREN1M"), latest("MOEN1M")
    ks = sorted([c for c in d.columns if c.startswith("MARSTAT-KEY|")], key=lambda c: int(c.split("|")[1]))
    yrs = np.array([int(c.split("|")[1]) for c in ks])
    st = d[ks].where(d[ks] >= 0).values
    x["last_year"] = [yrs[np.where(~np.isnan(r))[0][-1]] if (~np.isnan(r)).any() else np.nan for r in st]
    keep = (x.age1 > 0) & (x.yb >= 1980) & (x.sid < 15) & (x.w > 0)
    st = st[keep.to_numpy()]
    x = x[keep].copy()

    def end_type(i):
        if pd.isna(x.ye.iat[i]) or x.ye.iat[i] < 0:
            return "none"
        for y, s in zip(yrs, st[i]):
            if y >= x.yb.iat[i] and not np.isnan(s) and s in (2, 3, 6):
                return "widowed" if s == 6 else "dissolved"
        return "dissolved"

    x["end"] = [end_type(i) for i in range(len(x))]
    x["start_m"] = x.yb * 12 + x.mb.clip(lower=1) - 1
    x["end_m"] = np.where(x.end != "none", x.ye * 12 + x.me.clip(lower=1) - 1, (x.last_year + 0.5) * 12)
    x["t"] = (x.end_m - x.start_m).clip(lower=0) / 12
    x["event"] = (x.end == "dissolved").astype(int)
    return x


def add_covariates(x):
    ses = pd.read_parquet(NL / "nlsy79_ses_extract.parquet").set_index("id")
    sel = pd.read_parquet(NL / "nlsy79_selection_extract.parquet")
    sel = sel.set_index("CASEID|1979")
    g = lambda s, c: s[c].reindex(x.id).to_numpy()  # noqa: E731
    pos = lambda v: np.where(v >= 0, v, np.nan).astype(float)  # noqa: E731
    x["hhid"] = g(sel, "HHID|1979")
    x["mom_ed"] = pos(g(ses, "hgc_mother"))
    x["dad_ed"] = pos(g(ses, "hgc_father"))
    inc = pos(g(ses, "faminc79"))
    x["log_inc79"] = np.log1p(inc)
    x["poor79"] = pos(g(sel, "POVSTATUS|1979"))
    fam7 = g(sel, "FAM-7|1979")
    x["both_parents14"] = np.where(fam7 > 0, (fam7 == 11).astype(float), np.nan)
    x["south14"] = pos(g(sel, "FAM-RES|1979"))
    f6 = g(sel, "FAM-6|1979")
    x["rural14"] = np.where(f6 > 0, (f6 >= 2).astype(float), np.nan)
    rr = x.relraised.where(x.relraised >= 0)
    x["rel_raised"] = np.select([rr == 0, rr == 1, rr == 2, rr.between(3, 7)], ["none", "catholic", "baptist",
                                                                              "protestant"], "other")
    x.loc[rr.isna(), "rel_raised"] = "missing"
    x["attend79"] = x.attend.where(x.attend > 0).astype(float)
    x["afqt_pct"] = x.afqt.where(x.afqt >= 0) / 1000
    x["rotter_s"] = x.rotter.where(x.rotter > 0).astype(float)
    x["rosen_s"] = x.rosen.where(x.rosen > 0).astype(float)
    items = np.column_stack([g(sel, f"DELIN-{k}|1980") for k in DELIN_ITEMS]).astype(float)
    answered = (items >= 0).sum(axis=1)
    x["delin_index"] = np.where(answered >= 10, (items > 0).sum(axis=1), np.nan)
    x["charged"] = pos(g(sel, "POLICE-2|1980"))
    x["convicted"] = pos(g(sel, "POLICE-3|1980"))
    wt = pos(g(sel, "Q11-9|1981"))
    h = g(sel, "HEALTH-HEIGHT|1981").astype(float)
    h = np.where(h > 0, (h // 100) * 12 + h % 100, np.nan)
    bmi = 703 * wt / h ** 2
    x["bmi81"] = np.where((bmi > 12) & (bmi < 70), bmi, np.nan)
    x["obese81"] = np.where(np.isnan(x.bmi81), np.nan, (x.bmi81 >= 30).astype(float))
    # first child's birth date: latest valid report across rounds
    yc = sorted([c for c in sel.columns if c.startswith("C1DOB") and "~Y" in c], key=lambda c: int(c.split("|")[1]))
    mc = [c.replace("~Y", "~M") for c in yc]
    cy = sel[yc].where(sel[yc] > 1900).ffill(axis=1).iloc[:, -1].reindex(x.id).to_numpy()
    cm = sel[mc].where(sel[mc] > 0).ffill(axis=1).iloc[:, -1].reindex(x.id).fillna(6).to_numpy()
    child_m = cy * 12 + cm - 1
    # a valid "no children" answer shows as negative codes in every round; treat NaN child date as no birth before
    x["birth_before"] = np.where(np.isnan(child_m), 0.0, (child_m < x.start_m.to_numpy()).astype(float))
    gap = child_m - x.start_m.to_numpy()
    x["pregnant_at_wedding"] = np.where(np.isnan(child_m), 0.0, ((gap >= 0) & (gap <= 7)).astype(float))
    hg = [c for c in ["HGCREV04|2004", "HGCREV06|2006", "HGCREV02|2002", "HGCREV00|2000"]]
    x["grade04"] = sel[hg].where(sel[hg] >= 0).bfill(axis=1).iloc[:, 0].reindex(x.id).to_numpy()
    return x


GROUPS = {
    "race": ["race_hisp", "race_black"],
    "family": ["mom_ed", "dad_ed", "log_inc79", "poor79", "both_parents14", "south14", "rural14", "attend79",
               "rel_catholic", "rel_baptist", "rel_protestant", "rel_other", "rel_missing"],
    "cognition": ["afqt_pct", "rotter_s", "rosen_s"],
    "behaviour": ["delin_index", "charged", "convicted", "birth_before", "pregnant_at_wedding", "bmi81", "obese81"],
    "mediator": ["grade04"],
}
ORDER = ["race", "family", "cognition", "behaviour", "mediator"]


def design(x):
    """Numeric design: age dummies, base controls, covariates (mean-filled) with missing flags."""
    X = pd.DataFrame(index=x.index)
    ab = pd.cut(x.age1, AGE_BINS, labels=AGE_LAB)
    x["agebin"] = ab
    ages = [a for a in AGE_LAB if a != REF]
    for a in ages:
        X[f"age_{a}"] = (ab == a).astype(float)
    X["female"] = (x.sex == 2).astype(float)
    for y in sorted(x.byr.dropna().unique())[1:]:
        X[f"byr_{int(y)}"] = (x.byr == y).astype(float)
    x["race_hisp"] = (x.race == 1).astype(float)
    x["race_black"] = (x.race == 2).astype(float)
    for r in ["catholic", "baptist", "protestant", "other", "missing"]:
        x[f"rel_{r}"] = (x.rel_raised == r).astype(float)
    flags = {}
    for grp, cols in GROUPS.items():
        flags[grp] = []
        for c in cols:
            v = x[c].astype(float)
            if v.isna().any():
                m = v.isna().astype(float)
                fill = np.average(v[~v.isna()], weights=x.w[~v.isna()])
                v = v.fillna(fill)
                X[f"{c}_miss"] = m
                flags[grp].append(f"{c}_miss")
            X[c] = v
    groups = {g: GROUPS[g] + flags[g] for g in GROUPS}
    base = ["female"] + [c for c in X.columns if c.startswith("byr_")]
    return X, [f"age_{a}" for a in ages], base, groups


def wls(y, X, w, cluster=None):
    m = sm.WLS(y, sm.add_constant(X, has_constant="add"), weights=w)
    return m.fit(cov_type="cluster", cov_kwds={"groups": cluster}) if cluster is not None else m.fit()


def nested(y, X, ages, base, groups, w, cluster=None):
    """Coefficients of the age dummies for M0..M5 and R2; returns dict model -> (params, bse, r2)."""
    out, cols = {}, ages + base
    out["M0"] = wls(y, X[cols], w, cluster)
    for i, g in enumerate(ORDER, start=1):
        cols = cols + groups[g]
        out[f"M{i}"] = wls(y, X[cols], w, cluster)
    return out


def gelbach(y, X, ages, base, groups, w):
    """Contribution of each group (race..behaviour) to the change in each age coefficient from M0 to M4."""
    added = [c for g in ORDER[:4] for c in groups[g]]
    full = wls(y, X[ages + base + added], w)
    short = wls(y, X[ages + base], w)
    Z = sm.add_constant(X[ages + base], has_constant="add")
    W = np.sqrt(w.to_numpy())[:, None]
    gam = np.linalg.lstsq(Z.to_numpy() * W, X[added].to_numpy() * W, rcond=None)[0]  # rows: Z cols; cols: added
    gam = pd.DataFrame(gam, index=Z.columns, columns=added).loc[ages]
    contrib = {g: (gam[groups[g]] * full.params[groups[g]]).sum(axis=1) for g in ORDER[:4]}
    res = pd.DataFrame(contrib)
    res["total_explained"] = short.params[ages] - full.params[ages]
    res["raw"] = short.params[ages]
    res["controlled"] = full.params[ages]
    assert np.allclose(res[ORDER[:4]].sum(axis=1), res.total_explained, atol=1e-10)
    return res


def oster(y, X, ages, base, groups, w, var, mult=1.3):
    added = [c for g in ORDER[:4] for c in groups[g]]
    s = wls(y, X[ages + base], w)
    f = wls(y, X[ages + base + added], w)
    bd, bt, rd, rt = s.params[var], f.params[var], s.rsquared, f.rsquared
    rmax = min(mult * rt, 1.0)
    bstar = bt - (bd - bt) * (rmax - rt) / (rt - rd)
    delta0 = bt * (rt - rd) / ((bd - bt) * (rmax - rt))
    return dict(var=var, beta_short=bd, beta_full=bt, r2_short=rd, r2_full=rt, rmax=rmax, beta_delta1=bstar,
                delta_for_zero=delta0)


def sibling_fe(y, X, ages, base, groups, w, hh):
    added = [c for g in ORDER[:4] for c in groups[g]]
    keep = hh.map(hh.value_counts()) >= 2
    cols = ages + base + added
    ys, ws, hs = y[keep], w[keep], hh[keep]
    # household dummies (LSDV), so the clustered SEs account for the absorbed fixed effects
    D = pd.get_dummies(hs.astype(int), prefix="hh", drop_first=True, dtype=float)
    Z = pd.concat([X.loc[keep, cols], D], axis=1)
    Z = Z.loc[:, Z.std() > 0]
    f = sm.WLS(ys, sm.add_constant(Z), weights=ws).fit(cov_type="cluster", cov_kwds={"groups": hs})
    # how many sibling households have siblings in different age bins
    disc = X.loc[keep, ages].idxmax(axis=1).where(X.loc[keep, ages].sum(axis=1) > 0, "ref").groupby(hs).nunique()
    return f, int(keep.sum()), int(hs.nunique()), int((disc > 1).sum())


def adjusted_rates(fit, X, cols, ages, w):
    rows = {}
    for a in AGE_LAB:
        Xa = X[cols].copy()
        for c in ages:
            Xa[c] = 0.0
        if a != REF:
            Xa[f"age_{a}"] = 1.0
        rows[a] = np.average(fit.predict(sm.add_constant(Xa, has_constant="add")), weights=w)
    return rows


def main():
    x = add_covariates(build())
    obs = (x.t >= HORIZON) | (x.event == 1)
    x = x[obs & x.age1.between(14, 45)].copy()
    x["y"] = ((x.event == 1) & (x.t <= HORIZON)).astype(float)
    X, ages, base, groups = design(x)
    y, w, hh = x.y, x.w / x.w.mean(), x.hhid
    print(f"{len(x)} first marriages begun 1980+, observed 10 years or dissolved; {int(x.y.sum())} dissolved in 10 yrs")
    print("missing shares:", {c: round(x[c].isna().mean(), 3) for g in ORDER for c in GROUPS[g] if c in x and x[c].isna().any()})
    print("raw weighted 10-yr dissolution by age bin:",
          x.groupby("agebin", observed=True).apply(lambda g: round(np.average(g.y, weights=g.w) * 100, 1)).to_dict())

    fits = nested(y, X, ages, base, groups, w, hh)
    rows = []
    for m, f in fits.items():
        ci = f.conf_int()
        for a in ages:
            rows.append(dict(model=m, age=a.replace("age_", ""), coef=f.params[a], lo=ci.loc[a, 0], hi=ci.loc[a, 1],
                             r2=f.rsquared, n=int(f.nobs)))
    nest = pd.DataFrame(rows)
    nest.to_csv(HERE / "selection_nested.csv", index=False, float_format="%.4f")
    print(nest.pivot(index="age", columns="model", values="coef").mul(100).round(1).to_string())

    g = gelbach(y, X, ages, base, groups, w)
    # bootstrap by household
    hh_ids = hh.unique()
    idx_by = {h: np.where(hh.to_numpy() == h)[0] for h in hh_ids}
    boots = []
    for _ in range(B):
        pick = np.concatenate([idx_by[h] for h in RNG.choice(hh_ids, len(hh_ids))])
        xb = x.iloc[pick].copy().reset_index(drop=True)
        Xb, _, _, gb_groups = design(xb)
        for c in X.columns:  # keep identical columns
            if c not in Xb:
                Xb[c] = 0.0
        Xb = Xb[X.columns]
        Xb = Xb.loc[:, Xb.std() > 0]
        gg = {k: [c for c in v if c in Xb] for k, v in groups.items()}
        bb = [c for c in base if c in Xb]
        try:
            boots.append(gelbach(xb.y, Xb, ages, bb, gg, xb.w / xb.w.mean()))
        except Exception:
            continue
    print(f"{len(boots)} bootstrap reps")
    out = []
    for a in ages:
        r = g.loc[a]
        bs = pd.DataFrame([b.loc[a] for b in boots])
        share = bs.total_explained / bs.raw
        row = dict(age=a.replace("age_", ""), raw=r.raw, controlled=r.controlled, explained=r.total_explained,
                   share_explained=r.total_explained / r.raw, share_lo=share.quantile(0.05),
                   share_hi=share.quantile(0.95), raw_lo=bs.raw.quantile(0.05), raw_hi=bs.raw.quantile(0.95),
                   controlled_lo=bs.controlled.quantile(0.05), controlled_hi=bs.controlled.quantile(0.95))
        for k in ORDER[:4]:
            row[k] = r[k]
            row[f"{k}_lo"], row[f"{k}_hi"] = bs[k].quantile(0.05), bs[k].quantile(0.95)
        out.append(row)
    gel = pd.DataFrame(out)
    gel.to_csv(HERE / "selection_gelbach.csv", index=False, float_format="%.4f")
    print(gel.round(3).T.to_string())

    m0_cols = ages + base
    m4_cols = ages + base + [c for k in ORDER[:4] for c in groups[k]]
    m5_cols = m4_cols + groups["mediator"]
    adj = pd.DataFrame({"raw (sex, birth year)": adjusted_rates(fits["M0"], X, m0_cols, ages, w),
                        "pre-marriage controls": adjusted_rates(fits["M4"], X, m4_cols, ages, w),
                        "+ schooling by 2004": adjusted_rates(fits["M5"], X, m5_cols, ages, w)})
    adj.index.name = "age"
    adj.to_csv(HERE / "selection_adjusted_rates.csv", float_format="%.4f")
    print(adj.mul(100).round(1).to_string())

    rob = []
    fe, n_fe, n_hh, n_disc = sibling_fe(y, X, ages, base, groups, w, hh)
    ci = fe.conf_int()
    for a in ages:
        rob.append(dict(check="sibling FE (M4 controls)", age=a.replace("age_", ""), coef=fe.params.get(a, np.nan),
                        lo=ci.loc[a, 0] if a in ci.index else np.nan, hi=ci.loc[a, 1] if a in ci.index else np.nan,
                        n=n_fe, note=f"{n_hh} households, {n_disc} with siblings in different age bins"))
    for mult in (1.3, 2.0, 3.0):
        for a in ages:
            o = oster(y, X, ages, base, groups, w, a, mult)
            rob.append(dict(check=f"Oster beta at delta=1 (Rmax={mult} R2)", age=a.replace("age_", ""),
                            coef=o["beta_delta1"], lo=np.nan, hi=np.nan, n=len(x),
                            note=f"delta for zero = {o['delta_for_zero']:.2f}; R2 {o['r2_short']:.3f} -> "
                            f"{o['r2_full']:.3f}"))
    for name, mask in [("marriages begun 1982+", x.yb >= 1982), ("women", x.sex == 2), ("men", x.sex == 1)]:
        xs = x[mask].copy()
        Xs, ag, bs_, gs = design(xs)
        gr = gelbach(xs.y, Xs, ag, bs_, gs, xs.w / xs.w.mean())
        for a in ag:
            rob.append(dict(check=name, age=a.replace("age_", ""), coef=gr.loc[a, "controlled"], lo=np.nan, hi=np.nan,
                            n=len(xs), note=f"raw {gr.loc[a, 'raw']:.3f}; share explained "
                            f"{gr.loc[a, 'total_explained'] / gr.loc[a, 'raw']:.2f}"))
    rob = pd.DataFrame(rob)
    rob.to_csv(HERE / "selection_robustness.csv", index=False, float_format="%.4f")
    print(rob.to_string(index=False))


if __name__ == "__main__":
    main()
```

### `early_marriage_selection_chart.py`

```python
"""Is the teen-marriage divorce gap just "the kind of people who marry young"? NLSY79 selection checks, charted.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/early_marriage_divorce/early_marriage_selection_chart.py
Data: selection_adjusted_rates.csv, selection_nested.csv, selection_gelbach.csv and selection_robustness.csv, built by
nlsy79_selection_decomp.py (see its docstring for the full method). In short:
  - NLSY79 (born 1957-64), first marriages begun 1980+, observed 10 years or dissolved before (n = 4,295); outcome
    separated or divorced within 10 years; weighted by the 1979 sample weight.
  - Panel A: 10-year dissolution by age at first marriage. Gray: adjusted only for sex and birth year. Navy (red for the
    teen bin): average predicted rate if everyone had the same pre-marriage profile (race; parents' schooling, family
    income and poverty, intact family at 14, South/rural at 14, religion raised and 1979 attendance; AFQT, locus of
    control, self-esteem; 1980 delinquency, ever charged or convicted, birth before the wedding, pregnant at the
    wedding, 1981 BMI), from a weighted linear probability model.
  - Panel B: the teen gap (19 or younger vs 26-29, percentage points) under each check, with 95% intervals clustered by
    1979 household: raw; with the pre-marriage controls; plus schooling by 2004 (a mediator); within families (sibling
    fixed effects, 839 households); and Oster (2019) bias-adjusted values if unmeasured traits mattered as much as the
    measured ones (delta = 1), at Rmax = 1.3, 2 and 3 x the controlled R2 (no intervals).
  - Subtitle split of the explained part: Gelbach (2016) decomposition by covariate group.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to its Unwatermarked graphs/:
  early_marriage_selection.png
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
NAME = "early_marriage_selection"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED = pb.INK, pb.INK2, pb.MUTED
TEEN = "19 or younger"
AGE_LABELS = {"19 or younger": "19 or\nyounger", "20-22": "20–22", "23-25": "23–25", "26-29": "26–29", "30+": "30+"}

FOOTNOTE = (
    "Source: NLSY79 (born 1957–64), first marriages begun 1980 or later and followed 10 years (n = 4,295), weighted. "
    "Divorce = separated or divorced within 10 years. Pre-marriage profile (1979–81): race, parents'\nschooling, family "
    "income and poverty, intact family at 14, region, religion and attendance, AFQT, locus of control, self-esteem, "
    "delinquency, police record, birth before or pregnancy at the wedding, BMI. Linear probability\nmodels; whiskers: 95% "
    "intervals clustered by household. Oster bounds assume unmeasured traits matter as much as measured ones, with "
    "an ideal model explaining 1.3–3× the R² of this one."
)


def main():
    adj = pd.read_csv(HERE / "selection_adjusted_rates.csv").set_index("age")
    nest = pd.read_csv(HERE / "selection_nested.csv")
    gel = pd.read_csv(HERE / "selection_gelbach.csv").set_index("age")
    rob = pd.read_csv(HERE / "selection_robustness.csv")
    nt = nest[nest.age == TEEN].set_index("model")
    g = gel.loc[TEEN]
    fe = rob[(rob.check.str.startswith("sibling")) & (rob.age == TEEN)].iloc[0]
    osters = rob[(rob.check.str.startswith("Oster")) & (rob.age == TEEN)]

    fig = plt.figure(figsize=(13, 7.6))
    gs = fig.add_gridspec(1, 2, left=0.055, right=0.975, top=0.78, bottom=0.2, wspace=0.42, width_ratios=[1, 1.05])
    a, b = fig.add_subplot(gs[0]), fig.add_subplot(gs[1])
    share = g.share_explained * 100
    fig.text(0.055, 0.945, f"Who marries young explains only about a fifth of the teen-marriage divorce gap",
             fontsize=19, fontweight="bold", ha="left")
    fig.text(0.055, 0.875, f"Teen marriers really are poorer, score lower on tests and come from less intact families. "
             f"But holding all of that fixed, the 10-year divorce gap vs marrying at 26–29\nshrinks only from "
             f"{g.raw * 100:.0f} to {g.controlled * 100:.0f} points ({share:.0f}% explained: test scores and attitudes "
             f"{g.cognition * 100:.1f}, family background {g.family * 100:.1f}, behaviour {g.behaviour * 100:.1f}). "
             f"Unmeasured traits could still explain more.", fontsize=11.5, color=INK2, ha="left", linespacing=1.4)

    # A: grouped bars
    ages = list(AGE_LABELS)
    x = np.arange(len(ages))
    raw = adj.loc[ages, "raw (sex, birth year)"].to_numpy() * 100
    ctl = adj.loc[ages, "pre-marriage controls"].to_numpy() * 100
    bw = 0.38
    a.bar(x - bw / 2, raw, width=bw - 0.03, color=pb.MUTE, zorder=2)
    a.bar(x + bw / 2, ctl, width=bw - 0.03, color=[pb.RED if k == TEEN else pb.NAVY for k in ages], zorder=2)
    for xi, r, c in zip(x, raw, ctl):
        a.text(xi - bw / 2, r + 0.8, f"{r:.0f}%", ha="center", va="bottom", fontsize=9.5, color=INK2)
        a.text(xi + bw / 2, c + 0.8, f"{c:.0f}%", ha="center", va="bottom", fontsize=10, fontweight="bold", color=INK)
    a.text(x[1] + 0.1, 40, "Gray: as observed\nColor: same pre-marriage profile", fontsize=10, color=INK2, va="top",
           linespacing=1.3)
    a.set_xticks(x)
    a.set_xticklabels([AGE_LABELS[k] for k in ages], fontsize=10)
    a.set_xlabel("Age at first marriage", color=INK2)
    a.set_ylim(0, 50)
    a.set_yticks(range(0, 51, 10))
    a.set_yticklabels([f"{v}%" for v in range(0, 51, 10)])
    a.grid(axis="x", visible=False)
    a.set_title("A  Divorced within 10 years", loc="left", fontsize=12.5, fontweight="bold", pad=10)

    # B: teen gap under each check
    rows = [("As observed", nt.loc["M0"], pb.GRAYS[0], True),
            ("Same pre-marriage profile", nt.loc["M4"], pb.RED, True),
            ("…plus schooling by 2004", nt.loc["M5"], pb.NAVY, True),
            ("Siblings in the same family", fe, pb.NAVY, True)]
    for _, r in osters.iterrows():
        mult = r.check.split("Rmax=")[1].split(" ")[0]
        rows.append((f"If unmeasured traits matter as much\n(ideal model explains {mult}× as much)", r, pb.GRAYS[1],
                     False))
    yy = np.arange(len(rows))[::-1]
    for yi, (lab, r, col, has_ci) in zip(yy, rows):
        v = r.coef * 100
        if has_ci:
            b.plot([r.lo * 100, r.hi * 100], [yi, yi], color=col, lw=2, solid_capstyle="round", zorder=2)
        b.plot(v, yi, "o", color=col, ms=9, mec=pb.SURFACE, mew=1.5, zorder=3)
        b.text((r.hi * 100 if has_ci else v) + 1.5, yi, f"{v:+.0f}", va="center", ha="left", fontsize=10.5,
               fontweight="bold", color=INK)
    b.axvline(0, color=INK2, lw=1, zorder=1)
    b.set_yticks(yy)
    b.set_yticklabels([r[0] for r in rows], fontsize=10, linespacing=1.1)
    b.set_xlim(-8, 42)
    b.set_xticks(range(0, 41, 10))
    b.set_xticklabels([f"+{v}" if v else "0" for v in range(0, 41, 10)])
    b.set_xlabel("Extra divorce risk for teen marriers vs 26–29, percentage points", color=INK2)
    b.grid(axis="y", visible=False)
    b.set_title("B  The teen gap under each check", loc="left", fontsize=12.5, fontweight="bold", pad=10)

    fig.text(0.055, 0.025, FOOTNOTE, fontsize=8.3, color=MUTED, ha="left", va="bottom", linespacing=1.45)
    orig = NOTES / "Unwatermarked graphs" / f"{NAME}.png"
    wm = NOTES / f"{NAME}_wm.png"
    orig.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(orig, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(orig), str(wm)], check=True)
    print("wrote", orig, "and", wm)


if __name__ == "__main__":
    main()
```
