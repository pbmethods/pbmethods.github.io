# What a US green card is worth to a Chinese professional

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-16.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/china-green-card/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `acs_us_side.py`

```text
US side: earnings of China-born workers in ACS 2022-2024 1-year PUMS, by degree and job family.

Data: notebooks/us_public_data/acs_full/persons/year=YYYY (Census ACS 1-year PUMS).
Sample: born in mainland China (POBP 207; Hong Kong and Taiwan excluded), ages 30-54,
full-time full-year (WKHP >= 35, WKWN >= 48), positive earnings (PERNP: wages + self-employment).
Dollars: ADJINC to survey-year dollars, then CPI-U annual average to 2024 USD.
Foreign-degree proxy: age at US entry (AGEP - (year - YOEP)) >= 25 for BA, >= 28 for MA/professional,
>= 30 for PhD, i.e. arrived after the degree would usually have been finished at home. The
"all China-born" rows include people educated in the US (positively selected for US earnings).
Job families: first two digits of SOCP (SOC major group).
Weights: PWGTP, weighted medians and means. Output: acs_us_side.csv.
```

### `pv_model.py`

```text
Lifetime value of US permanent residence to a Chinese national, by degree and job family.

Method
------
For each stratum s, the annual gain in year t (t = 0..T-1) after moving at age 32 is
    gain_t = net_US(h * Y_US_s) - net_CN(m * Y_CN_s * (1+g)^t) / P
in 2024 consumption-equivalent US dollars, and value = sum_t gain_t / (1+r)^t.

Inputs
- Y_US_s: weighted median annual earnings (wages + self-employment, 2024 USD) of full-time full-year
  workers aged 30-54 born in mainland China who arrived at 25+ (BA) / 28+ (MA, prof) / 30+ (PhD),
  from ACS 2022-24 (acs_us_side.py -> acs_us_side.csv). Same-stratum medians.
- h: selection haircut on US earnings. Observed migrants were positively selected (they got through
  H-1B / employer / family channels); an auction winner drawn from the wider pool would earn less.
  Lottery studies (McKenzie-Gibson-Stillman; Clemens 2013) find non-experimental gaps overstate gains;
  Hendricks-Schoellman find wage gains at migration of 2-3x falling with education. Triangular(0.65, 0.85, 1.0).
- Y_CN_s: China annual earnings in yuan (mid-career, urban formal sector), from NBS 2024 average wage
  tables (by position for above-designated-size enterprises; by industry for urban non-private units),
  given as a triangular (low, mode, high) per stratum. Degree strata have no NBS series; they are
  anchored on the NBS professional-technical mean (148,046) with the CHIP/CFPS college premium
  (Hanushek-Wang-Zhang 2025) and posting-based MA/PhD premia. See CN dict below.
- m: mean-to-median factor for NBS means (which are means of formal-sector employees). Triangular(0.75, 0.88, 1.0).
- P: yuan per consumption-equivalent dollar (World Bank private-consumption PPP, ~4.07 in 2021).
  Triangular(3.6, 3.9, 4.3). Market rate (~7.19) shown separately as a nominal-dollar view.
- g: extra real wage growth in China vs US (convergence). Triangular(0.0, 0.01, 0.025).
- r: real discount rate. Triangular(0.03, 0.05, 0.08). T = 33 working years (age 32 to 65; median
  arrival age of the foreign-degree ACS sample is 32).
- net_US: 2024 federal income tax (single, standard deduction), FICA (SS capped at $168,600),
  flat 5% state tax. net_CN: employee social insurance 10.5% plus 2024 IIT annual brackets with the
  60,000 yuan basic deduction. Housing fund contributions treated as the worker's own savings.

Not modeled: family members, children's earnings, non-wage amenities, homesickness, US immigration
and job-search costs, unemployment risk differences, US Social Security benefits, regional prices
within either country. Output: pv_results.csv (10th/50th/90th percentile of 20,000 draws per stratum).
```

### `rival_check.py`

```text
Rival-explanation check: is the low PhD / science median driven by young postdocs, and how many
foreign-degree China-born graduates aged 30-54 work full-time at all (employment risk)?
```

### `chart.py`

```text
Chart: lifetime value of US permanent residence to a Chinese national, by degree, job family and frontier-AI tier.

Reads pv_results.csv (from pv_model.py; see its docstring for the full method). Each row shows the
median (dot) and 10th-90th percentile (bar) of 20,000 Monte Carlo draws of the present value of the
after-tax, consumption-adjusted (PPP) lifetime earnings gain from moving China -> US at age ~32,
in 2024 US dollars. Log scale, because frontier-AI values are ~50x the others.
Writes the unwatermarked PNG to Substack Notes/Unwatermarked graphs/ and the watermarked copy
(house footer + methods link) to Substack Notes/.
```

## Results

### `acs_us_side.csv`

| group | label | n | wt_pop | median | p25 | p75 | mean |
|---|---|---|---|---|---|---|---|
| cn_foreign_deg | BA | 1681 | 158668 | 81220 | 50275 | 142135 | 117701 |
| cn_all | BA | 4186 | 405113 | 94463 | 55861 | 152288 | 124659 |
| us_born | BA | 451901 | 46619905 | 84909 | 57727 | 126906 | 111072 |
| cn_foreign_deg | MA | 1593 | 146020 | 125951 | 75128 | 203050 | 158633 |
| cn_all | MA | 5746 | 542046 | 135184 | 89378 | 204670 | 170940 |
| us_born | MA | 226249 | 22698863 | 94463 | 66124 | 137059 | 120900 |
| cn_foreign_deg | Prof | 122 | 12076 | 111723 | 79190 | 200471 | 172132 |
| cn_all | Prof | 550 | 52654 | 165486 | 100510 | 262397 | 215205 |
| us_born | Prof | 50343 | 4915390 | 139653 | 88165 | 251376 | 207309 |
| cn_foreign_deg | PhD | 765 | 72676 | 111677 | 68022 | 173182 | 147538 |
| cn_all | PhD | 3731 | 333705 | 138536 | 87116 | 208126 | 175871 |
| us_born | PhD | 34634 | 3345866 | 115455 | 81220 | 167584 | 150326 |
| cn_foreign_deg | Management | 686 | 62430 | 122895 | 69037 | 209918 | 163900 |
| cn_all | Management | 2090 | 199096 | 145239 | 89215 | 223445 | 188613 |
| cn_foreign_deg | Business & finance | 523 | 47974 | 100550 | 67034 | 152288 | 124286 |
| cn_all | Business & finance | 1917 | 176391 | 109647 | 78206 | 162440 | 137670 |
| cn_foreign_deg | Computer & math | 883 | 81260 | 167584 | 112306 | 233508 | 202242 |
| cn_all | Computer & math | 3302 | 308480 | 167934 | 120703 | 253812 | 208031 |
| cn_foreign_deg | Engineering | 308 | 26871 | 139653 | 104959 | 212273 | 182419 |
| cn_all | Engineering | 1243 | 114743 | 142135 | 104959 | 203050 | 178132 |
| cn_foreign_deg | Life & physical science | 357 | 35815 | 81220 | 60915 | 131982 | 105075 |
| cn_all | Life & physical science | 1295 | 117533 | 106136 | 65991 | 157438 | 130271 |
| cn_foreign_deg | Healthcare practitioners | 241 | 23227 | 121830 | 78206 | 201101 | 174021 |
| cn_all | Healthcare practitioners | 893 | 80534 | 129598 | 86026 | 223355 | 186968 |
| cn_foreign_deg | Education | 302 | 29058 | 62975 | 43572 | 101525 | 74411 |
| cn_all | Education | 1131 | 110084 | 89378 | 56854 | 131982 | 102571 |
| cn_foreign_deg | Sales | 240 | 23228 | 67174 | 35266 | 125951 | 113373 |
| cn_all | Sales | 587 | 58057 | 86296 | 46397 | 170033 | 145995 |
| cn_foreign_deg | Office & admin | 195 | 17217 | 53808 | 39103 | 76144 | 70221 |
| cn_all | Office & admin | 570 | 50905 | 67034 | 47231 | 100550 | 84092 |
| cn_foreign_deg | Food service | 38 | 3985 | 40610 | 26240 | 52793 | 44480 |
| cn_all | Food service | 87 | 8748 | 40610 | 24770 | 58096 | 52549 |
| cn_foreign_deg | Production | 37 | 3234 | 44242 | 33517 | 94463 | 76891 |
| cn_all | Production | 112 | 10871 | 62975 | 40220 | 115455 | 99583 |

### `pv_results.csv`

| stratum | us_median_earn | cn_mode_yuan | cn_mode_usd_ppp | ratio_ppp | yr1_gain_p50 | yr1_gain_nominal_usd | pv_p10 | pv_p50 | pv_p90 |
|---|---|---|---|---|---|---|---|---|---|
| BA | 81220 | 125000 | 32051 | 2.400 | 28300.000 | 40500.000 | 279000.000 | 400000.000 | 531000.000 |
| MA | 125951 | 170000 | 43590 | 2.800 | 43800.000 | 60900.000 | 446000.000 | 628000.000 | 825000.000 |
| PhD | 111677 | 190000 | 48718 | 2.200 | 32300.000 | 51000.000 | 262000.000 | 437000.000 | 621000.000 |
| Computer & math | 167584 | 240000 | 61538 | 2.600 | 55800.000 | 76600.000 | 587000.000 | 802000.000 | 1037000.000 |
| Management | 122895 | 203000 | 52051 | 2.300 | 37100.000 | 56000.000 | 337000.000 | 511000.000 | 695000.000 |
| Business & finance | 100550 | 170000 | 43590 | 2.200 | 30600.000 | 46800.000 | 278000.000 | 419000.000 | 563000.000 |
| Engineering | 139653 | 145000 | 37179 | 3.600 | 56200.000 | 70900.000 | 654000.000 | 842000.000 | 1052000.000 |
| Life & physical science | 81220 | 170000 | 43590 | 1.800 | 21700.000 | 36100.000 | 161000.000 | 278000.000 | 396000.000 |
| Healthcare practitioners | 121830 | 140000 | 35897 | 3.300 | 48100.000 | 61600.000 | 548000.000 | 715000.000 | 899000.000 |
| Education | 62975 | 120000 | 30769 | 2.000 | 18400.000 | 30000.000 | 142000.000 | 242000.000 | 346000.000 |
| Sales | 67174 | 100000 | 25641 | 2.500 | 24200.000 | 34900.000 | 232000.000 | 342000.000 | 456000.000 |
| Office & admin | 53808 | 93000 | 23846 | 2.200 | 18200.000 | 27000.000 | 165000.000 | 250000.000 | 338000.000 |
| Production | 44242 | 78000 | 20000 | 2.100 | 15100.000 | 22500.000 | 137000.000 | 206000.000 | 280000.000 |
| Frontier AI researcher | 800000 | 1200000 | 307692 | 2.300 | 202800.000 | 291500.000 | 1075000.000 | 2005000.000 | 3230000.000 |
| Frontier AI star (senior) | 4500000 | 4000000 | 1025641 | 3.900 | 1757700.000 | 1793900.000 | 7750000.000 | 15154000.000 | 26575000.000 |

## Notes and caveats

# Caveats: what a US green card is worth to a Chinese professional

- **Values assume full-time work in both countries.** Only 53% (BA), 62% (MA) and 81% (PhD) of foreign-degree China-born graduates aged 30-54 in the ACS work full-time year-round. Many are trailing spouses. For a randomly drawn degree holder, the expected value is lower.
- **US earnings come from people who already got in.** They passed H-1B, employer and family channels, so they are positively selected. The model applies a 0.65-1.0 haircut, which is not China-specific.
- **China degree-level pay is assumed.** NBS publishes wages by position and industry, not by degree. The BA/MA/PhD figures are anchored on the NBS professional-technical mean and published college premia. CFPS microdata would replace this.
- **PhD and science values are pulled down by postdocs.** Foreign-degree China-born PhDs earn a median of $79k at 30-39 and $125k at 40-54. Using the older group would put the PhD value near the master's value.
- **The "foreign degree" group is a proxy.** It is defined as arriving at 25+ for a BA, 28+ for an MA and 30+ for a PhD. Some people in it earned the degree in the US.
- **Frontier AI pay comes from press reports and salary aggregators, not survey data.**
  - DeepSeek: published bands of about 0.84-1.54M yuan a year (14-month pay).
  - China LLM algorithm engineers: 51job reports an average of 650k yuan.
  - Zhipu and Moonshot: no reliable full-time figures were found. Equity at Zhipu, now listed in Hong Kong, may be large.
  - OpenAI/Anthropic: technical-staff medians of about $0.5-0.9M, with private equity counted at paper value. Senior "star" pay is $3-10M a year, per FT reporting.
  - The AI premium is assumed to last 5-20 years and then revert to the computer & math gain.
- **Not modeled:** children's earnings, family members, amenities, homesickness, political risk, deportation or visa risk, US Social Security benefits, and price differences within either country. Taxes are simplified (5% state; 10% for AI workers in California).
- **Policy limits:** US labs' willingness and ability to hire PRC nationals (security reviews, export-control "deemed export" licensing) is not modeled. This could make the AI numbers moot in practice.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `acs_us_side.py`

```python
"""US side: earnings of China-born workers in ACS 2022-2024 1-year PUMS, by degree and job family.

Data: notebooks/us_public_data/acs_full/persons/year=YYYY (Census ACS 1-year PUMS).
Sample: born in mainland China (POBP 207; Hong Kong and Taiwan excluded), ages 30-54,
full-time full-year (WKHP >= 35, WKWN >= 48), positive earnings (PERNP: wages + self-employment).
Dollars: ADJINC to survey-year dollars, then CPI-U annual average to 2024 USD.
Foreign-degree proxy: age at US entry (AGEP - (year - YOEP)) >= 25 for BA, >= 28 for MA/professional,
>= 30 for PhD, i.e. arrived after the degree would usually have been finished at home. The
"all China-born" rows include people educated in the US (positively selected for US earnings).
Job families: first two digits of SOCP (SOC major group).
Weights: PWGTP, weighted medians and means. Output: acs_us_side.csv.
"""
import glob
import numpy as np
import pandas as pd

ROOT = "~/src/revimg/notebooks/us_public_data/acs_full/persons"
CPI = {2022: 292.655, 2023: 304.702, 2024: 313.689}  # CPI-U annual averages (BLS)
COLS = ["POBP", "AGEP", "YOEP", "SCHL", "PERNP", "ADJINC", "WKHP", "WKWN", "PWGTP", "SOCP", "SEX"]

frames = []
for yr in (2022, 2023, 2024):
    for f in glob.glob(f"{ROOT}/year={yr}/*.parquet"):
        d = pd.read_parquet(f, columns=COLS)
        for c in COLS:
            if c != "SOCP":
                d[c] = pd.to_numeric(d[c], errors="coerce")
        d = d[(d.AGEP.between(30, 54)) & (d.WKHP >= 35) & (d.WKWN >= 48) & (d.PERNP > 0)]
        d = d[d.SCHL >= 21]
        d["year"] = yr
        frames.append(d)
d = pd.concat(frames, ignore_index=True)
d["earn"] = d.PERNP * d.ADJINC / 1e6 * CPI[2024] / d.year.map(CPI)
d["arr_age"] = d.AGEP - (d.year - d.YOEP)
d["deg"] = d.SCHL.map({21: "BA", 22: "MA", 23: "Prof", 24: "PhD"})
d["soc2"] = d.SOCP.astype(str).str[:2]
cn = d[d.POBP == 207].copy()
usb = d[d.POBP <= 56]  # US-born (states)
thr = {"BA": 25, "MA": 28, "Prof": 28, "PhD": 30}
cn["foreign_deg"] = cn.arr_age >= cn.deg.map(thr)

FAM = {"11": "Management", "13": "Business & finance", "15": "Computer & math", "17": "Engineering",
       "19": "Life & physical science", "29": "Healthcare practitioners", "25": "Education",
       "41": "Sales", "43": "Office & admin", "35": "Food service", "51": "Production"}


def wq(x, w, q=0.5):
    o = np.argsort(x.values); x, w = x.values[o], w.values[o]
    c = np.cumsum(w); return float(x[np.searchsorted(c, q * c[-1])])


def summ(g, label, grp):
    return {"group": grp, "label": label, "n": len(g), "wt_pop": int(g.PWGTP.sum()),
            "median": round(wq(g.earn, g.PWGTP)), "p25": round(wq(g.earn, g.PWGTP, .25)),
            "p75": round(wq(g.earn, g.PWGTP, .75)), "mean": round(np.average(g.earn, weights=g.PWGTP))}


rows = []
for deg in ["BA", "MA", "Prof", "PhD"]:
    rows.append(summ(cn[(cn.deg == deg) & cn.foreign_deg], deg, "cn_foreign_deg"))
    rows.append(summ(cn[cn.deg == deg], deg, "cn_all"))
    rows.append(summ(usb[usb.deg == deg], deg, "us_born"))
fd = cn[cn.foreign_deg]
for k, v in FAM.items():
    for grp, g in (("cn_foreign_deg", fd[fd.soc2 == k]), ("cn_all", cn[cn.soc2 == k])):
        if len(g) >= 30:
            rows.append(summ(g, v, grp))
out = pd.DataFrame(rows)
out.to_csv("acs_us_side.csv", index=False)
print(out.to_string(index=False))
print("foreign-degree share of China-born grads:", round(np.average(cn.foreign_deg, weights=cn.PWGTP), 3))
print("median arrival age, foreign-deg:", wq(fd.arr_age, fd.PWGTP), " median age:", wq(fd.AGEP, fd.PWGTP))
```

### `pv_model.py`

```python
"""Lifetime value of US permanent residence to a Chinese national, by degree and job family.

Method
------
For each stratum s, the annual gain in year t (t = 0..T-1) after moving at age 32 is
    gain_t = net_US(h * Y_US_s) - net_CN(m * Y_CN_s * (1+g)^t) / P
in 2024 consumption-equivalent US dollars, and value = sum_t gain_t / (1+r)^t.

Inputs
- Y_US_s: weighted median annual earnings (wages + self-employment, 2024 USD) of full-time full-year
  workers aged 30-54 born in mainland China who arrived at 25+ (BA) / 28+ (MA, prof) / 30+ (PhD),
  from ACS 2022-24 (acs_us_side.py -> acs_us_side.csv). Same-stratum medians.
- h: selection haircut on US earnings. Observed migrants were positively selected (they got through
  H-1B / employer / family channels); an auction winner drawn from the wider pool would earn less.
  Lottery studies (McKenzie-Gibson-Stillman; Clemens 2013) find non-experimental gaps overstate gains;
  Hendricks-Schoellman find wage gains at migration of 2-3x falling with education. Triangular(0.65, 0.85, 1.0).
- Y_CN_s: China annual earnings in yuan (mid-career, urban formal sector), from NBS 2024 average wage
  tables (by position for above-designated-size enterprises; by industry for urban non-private units),
  given as a triangular (low, mode, high) per stratum. Degree strata have no NBS series; they are
  anchored on the NBS professional-technical mean (148,046) with the CHIP/CFPS college premium
  (Hanushek-Wang-Zhang 2025) and posting-based MA/PhD premia. See CN dict below.
- m: mean-to-median factor for NBS means (which are means of formal-sector employees). Triangular(0.75, 0.88, 1.0).
- P: yuan per consumption-equivalent dollar (World Bank private-consumption PPP, ~4.07 in 2021).
  Triangular(3.6, 3.9, 4.3). Market rate (~7.19) shown separately as a nominal-dollar view.
- g: extra real wage growth in China vs US (convergence). Triangular(0.0, 0.01, 0.025).
- r: real discount rate. Triangular(0.03, 0.05, 0.08). T = 33 working years (age 32 to 65; median
  arrival age of the foreign-degree ACS sample is 32).
- net_US: 2024 federal income tax (single, standard deduction), FICA (SS capped at $168,600),
  flat 5% state tax. net_CN: employee social insurance 10.5% plus 2024 IIT annual brackets with the
  60,000 yuan basic deduction. Housing fund contributions treated as the worker's own savings.

Not modeled: family members, children's earnings, non-wage amenities, homesickness, US immigration
and job-search costs, unemployment risk differences, US Social Security benefits, regional prices
within either country. Output: pv_results.csv (10th/50th/90th percentile of 20,000 draws per stratum).
"""
import numpy as np
import pandas as pd

rng = np.random.default_rng(20261216)
N, T, FX = 20_000, 33, 7.19

us = pd.read_csv("acs_us_side.csv")
us = us[us.group == "cn_foreign_deg"].set_index("label")["median"]

# China earnings, yuan: (low, mode, high). Sources: NBS 2024 tables (see notebook.md / claims.md).
CN = {
    "BA": (95_000, 125_000, 160_000),
    "MA": (130_000, 170_000, 230_000),
    "PhD": (140_000, 190_000, 260_000),
    "Computer & math": (190_000, 240_000, 270_000),   # IT industry: non-private 238,966; professional 266,974
    "Management": (160_000, 203_000, 250_000),        # managers, above-designated 203,014
    "Business & finance": (146_000, 170_000, 202_000),  # business-services professional 146,240; finance 201,883
    "Engineering": (120_000, 145_000, 180_000),       # manufacturing professional 140,536; all professional 148,046
    "Life & physical science": (140_000, 170_000, 180_000),  # sci. research professional 169,318; industry 175,425
    "Healthcare practitioners": (110_000, 140_000, 170_000),  # health professional 112,032; non-private 143,173
    "Education": (100_000, 120_000, 145_000),         # education professional 117,794; non-private 126,185
    "Sales": (80_000, 100_000, 136_000),              # services staff 77,584; wholesale/retail professional 136,449
    "Office & admin": (75_000, 93_000, 110_000),      # clerical 93,189
    "Production": (65_000, 78_000, 90_000),           # production 78,561
}


def us_net(y, state=0.05):
    y = np.asarray(y, float)
    ti = np.maximum(y - 14_600, 0)
    br = [(11_600, .10), (47_150, .12), (100_525, .22), (191_950, .24), (243_725, .32), (609_350, .35), (np.inf, .37)]
    fed, lo = np.zeros_like(ti), 0.0
    for hi, rate in br:
        fed += np.clip(ti - lo, 0, hi - lo) * rate; lo = hi
    fica = np.minimum(y, 168_600) * .062 + y * .0145
    return y - fed - fica - state * ti


def cn_net(y):
    y = np.asarray(y, float)
    si = 0.105 * np.minimum(y, 3 * 124_110)
    ti = np.maximum(y - si - 60_000, 0)
    br = [(36_000, .03), (144_000, .10), (300_000, .20), (420_000, .25), (660_000, .30), (960_000, .35), (np.inf, .45)]
    tax, lo = np.zeros_like(ti), 0.0
    for hi, rate in br:
        tax += np.clip(ti - lo, 0, hi - lo) * rate; lo = hi
    return y - si - tax


tri = lambda a, b, c: rng.triangular(a, b, c, N)
h, m, P, g, r = tri(.65, .85, 1.0), tri(.75, .88, 1.0), tri(3.6, 3.9, 4.3), tri(0, .01, .025), tri(.03, .05, .08)
t = np.arange(T)[:, None]


def pv(y_us, cn_lo, cn_mode, cn_hi, h=h, m=m, P=P, g=g, r=r):
    ycn = tri(cn_lo, cn_mode, cn_hi) * m
    gain = us_net(h * y_us)[None, :] - cn_net(ycn[None, :] * (1 + g) ** t) / P
    return (gain / (1 + r) ** t).sum(0), gain[0]


# limiting-case checks
z = np.zeros(N)
assert abs(us_net(np.array([0.0]))[0]) < 1e-9 and abs(cn_net(np.array([0.0]))[0]) < 1e-9
v0, _ = pv(0.0, 1, 1.0001, 1.0002, h=np.ones(N), m=np.ones(N), P=np.full(N, 1e12), g=z, r=z)
assert np.allclose(v0, 0, atol=1e-3), "zero earnings on both sides must give PV 0"
vT, _ = pv(100_000, 1, 1.0001, 1.0002, h=np.ones(N), m=np.ones(N), P=np.full(N, 1e12), g=z, r=z)
assert np.allclose(vT, T * us_net(np.array([100_000.]))[0], rtol=1e-6), "r=0 PV must equal T x annual gain"

rows = []
for s, (lo, mo, hi) in CN.items():
    v, g0 = pv(us[s], lo, mo, hi)
    cn_nom = cn_net(np.array([mo * .88]))[0] / FX
    rows.append({"stratum": s, "us_median_earn": int(us[s]), "cn_mode_yuan": mo,
                 "cn_mode_usd_ppp": round(mo / 3.9), "ratio_ppp": round(us[s] * .85 / (mo * .88 / 3.9), 1),
                 "yr1_gain_p50": round(np.median(g0), -2),
                 "yr1_gain_nominal_usd": round(us_net(np.array([us[s] * .85]))[0] - cn_nom, -2),
                 "pv_p10": round(np.percentile(v, 10), -3), "pv_p50": round(np.median(v), -3),
                 "pv_p90": round(np.percentile(v, 90), -3)})
# Frontier AI strata. Chinese side = DeepSeek / Zhipu (z.ai) / Moonshot (Kimi) staff; US side = OpenAI / Anthropic.
# Pay inputs are total annual compensation from press reports and aggregators (claims.md C12-C15), not survey data.
# The AI premium lasts H years (Triangular 5, 10, 20), then the gain falls back to the Computer & math stratum's gain.
# California state tax ~10% effective at these incomes; no mean-to-median factor (inputs are already typical values).
AI = {
    "Frontier AI researcher": ((500_000, 800_000, 1_300_000), (650_000, 1_200_000, 1_800_000)),
    "Frontier AI star (senior)": ((3_000_000, 4_500_000, 10_000_000), (2_000_000, 4_000_000, 10_000_000)),
}
H = np.round(tri(5, 10, 20)).astype(int)
ha = tri(.7, .9, 1.0)
cm_lo, cm_mo, cm_hi = CN["Computer & math"]
v_cm_gain = us_net(h * us["Computer & math"])[None, :] - cn_net(tri(cm_lo, cm_mo, cm_hi)[None, :] * m * (1 + g) ** t) / P
for s, (us_t, cn_t) in AI.items():
    yus, ycn = tri(*us_t), tri(*cn_t)
    ai_gain = us_net(ha * yus, state=0.10)[None, :] - cn_net(ycn[None, :] * (1 + g) ** t) / P
    gain = np.where(t < H[None, :], ai_gain, v_cm_gain)
    v = (gain / (1 + r) ** t).sum(0)
    rows.append({"stratum": s, "us_median_earn": us_t[1], "cn_mode_yuan": cn_t[1],
                 "cn_mode_usd_ppp": round(cn_t[1] / 3.9), "ratio_ppp": round(us_t[1] * .9 / (cn_t[1] / 3.9), 1),
                 "yr1_gain_p50": round(np.median(gain[0]), -2),
                 "yr1_gain_nominal_usd": round(us_net(np.array([us_t[1] * .9]), .10)[0] - cn_net(np.array([cn_t[1]]))[0] / FX, -2),
                 "pv_p10": round(np.percentile(v, 10), -3), "pv_p50": round(np.median(v), -3),
                 "pv_p90": round(np.percentile(v, 90), -3)})

out = pd.DataFrame(rows)
out.to_csv("pv_results.csv", index=False)
pd.set_option("display.width", 200)
print(out.to_string(index=False))
```

### `rival_check.py`

```python
"""Rival-explanation check: is the low PhD / science median driven by young postdocs, and how many
foreign-degree China-born graduates aged 30-54 work full-time at all (employment risk)?"""
import glob, numpy as np, pandas as pd
ROOT="~/src/revimg/notebooks/us_public_data/acs_full/persons"
CPI={2022:292.655,2023:304.702,2024:313.689}
C=["POBP","AGEP","YOEP","SCHL","PERNP","ADJINC","WKHP","WKWN","PWGTP","SOCP"]
fr=[]
for y in (2022,2023,2024):
    for f in glob.glob(f"{ROOT}/year={y}/*.parquet"):
        d=pd.read_parquet(f,columns=C)
        for c in C:
            if c!="SOCP": d[c]=pd.to_numeric(d[c],errors="coerce")
        d=d[(d.POBP==207)&d.AGEP.between(30,54)&(d.SCHL>=21)]; d["year"]=y; fr.append(d)
d=pd.concat(fr); d["arr"]=d.AGEP-(d.year-d.YOEP)
thr=d.SCHL.map({21:25,22:28,23:28,24:30}); d=d[d.arr>=thr]
d["ft"]=(d.WKHP>=35)&(d.WKWN>=48)&(d.PERNP>0)
d["earn"]=d.PERNP*d.ADJINC/1e6*CPI[2024]/d.year.map(CPI)
def wq(x,w):
    o=np.argsort(x.values);c=np.cumsum(w.values[o]);return round(float(x.values[o][np.searchsorted(c,c[-1]/2)]))
for s,lab in ((21,"BA"),(22,"MA"),(24,"PhD")):
    g=d[d.SCHL==s]; print(lab,"full-time share:",round(np.average(g.ft,weights=g.PWGTP),2))
p=d[(d.SCHL==24)&d.ft]
for lo,hi in ((30,39),(40,54)):
    q=p[p.AGEP.between(lo,hi)]; print(f"PhD FT age {lo}-{hi}: n={len(q)} median={wq(q.earn,q.PWGTP)}")
q=p[p.SOCP.astype(str).str[:2]=="19"]; print("PhD in science occs: n",len(q),"median",wq(q.earn,q.PWGTP))
q=p[p.SOCP.astype(str).str[:2]!="19"]; print("PhD outside science: n",len(q),"median",wq(q.earn,q.PWGTP))
```

### `chart.py`

```python
"""Chart: lifetime value of US permanent residence to a Chinese national, by degree, job family and frontier-AI tier.

Reads pv_results.csv (from pv_model.py; see its docstring for the full method). Each row shows the
median (dot) and 10th-90th percentile (bar) of 20,000 Monte Carlo draws of the present value of the
after-tax, consumption-adjusted (PPP) lifetime earnings gain from moving China -> US at age ~32,
in 2024 US dollars. Log scale, because frontier-AI values are ~50x the others.
Writes the unwatermarked PNG to Substack Notes/Unwatermarked graphs/ and the watermarked copy
(house footer + methods link) to Substack Notes/.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
OUTDIR = Path.home() / "Desktop/Recent Projects/Substack Notes"
RAW = OUTDIR / "Unwatermarked graphs/china_us_residence_value.png"
WM = OUTDIR / "china_us_residence_value_wm.png"

pal = pb.apply()
d = pd.read_csv(HERE / "pv_results.csv").set_index("stratum")
LABEL = {"BA": "Bachelor's", "MA": "Master's", "PhD": "PhD",
         "Frontier AI researcher": "Frontier AI researcher\n(DeepSeek / Zhipu / Moonshot → OpenAI / Anthropic)",
         "Frontier AI star (senior)": "Frontier AI star, senior researcher"}
groups = [("BY DEGREE", ["BA", "MA", "PhD"]),
          ("BY JOB FAMILY", d.drop(["BA", "MA", "PhD", "Frontier AI researcher", "Frontier AI star (senior)"])
           .sort_values("pv_p50", ascending=False).index.tolist()),
          ("FRONTIER AI", ["Frontier AI researcher", "Frontier AI star (senior)"])]

rows, y, ticks = [], 0, []
for head, names in groups:
    ticks.append((y, head, True)); y += 1
    for n in names:
        rows.append((y, n)); ticks.append((y, LABEL.get(n, n), False)); y += 1
    y += 0.6

fig, ax = plt.subplots(figsize=(10, 9.2))
for yy, n in rows:
    r = d.loc[n]; ai = n.startswith("Frontier")
    c = pb.RED if ai else (pb.NAVY if n in ("BA", "MA", "PhD") else pb.GRAYS[1])
    ax.plot([r.pv_p10, r.pv_p90], [yy, yy], color=c, lw=5, alpha=.28, solid_capstyle="round")
    ax.plot(r.pv_p50, yy, "o", color=c, ms=8)
    v = r.pv_p50
    txt = f"${v/1e6:.1f}M" if v >= 1e6 else f"${v/1e3:.0f}k"
    ax.text(r.pv_p90 * 1.12, yy, txt, va="center", fontsize=10.5, fontweight="bold", color=pal["INK"] if "INK" in pal else "#0b0b0b")

ax.set_yticks([t[0] for t in ticks])
ax.set_yticklabels([t[1] for t in ticks], fontsize=10)
for lab, (_, _, head) in zip(ax.get_yticklabels(), ticks):
    if head:
        lab.set_fontweight("bold"); lab.set_fontsize(9); lab.set_color("#8a8984")
ax.invert_yaxis()
ax.set_xscale("log")
ax.set_xlim(1e5, 6e7)
ax.set_xticks([1e5, 3e5, 1e6, 3e6, 1e7, 3e7])
ax.set_xticklabels(["$100k", "$300k", "$1M", "$3M", "$10M", "$30M"])
ax.grid(axis="x", color="#e4e3df", lw=.8); ax.grid(axis="y", visible=False)
ax.tick_params(axis="y", length=0)
for s in ax.spines.values():
    s.set_visible(False)

fig.text(0.02, 0.975, "What a US green card is worth to a Chinese professional",
         fontsize=17, fontweight="bold", ha="left", va="top")
fig.text(0.02, 0.938, "Lifetime gain in after-tax, cost-of-living-adjusted pay from moving China → US at ~32, "
         "discounted to today (2024 $).\nDot = median, bar = 10th–90th percentile of 20,000 simulations. Log scale.",
         fontsize=10.5, color="#52514e", ha="left", va="top")
fig.text(0.02, 0.012, "US pay: ACS 2022–24, China-born full-time workers 30–54 who arrived after finishing their degree. "
         "China pay: NBS 2024 wage tables.\nFrontier AI pay: press reports and Levels.fyi-type aggregators (assumed, not survey data). "
         "Excludes family, children, amenities and unemployment risk.", fontsize=8.5, color="#8a8984", ha="left", va="bottom")
fig.subplots_adjust(left=0.36, right=0.95, top=0.87, bottom=0.10)
RAW.parent.mkdir(parents=True, exist_ok=True)
fig.savefig(RAW, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(RAW), str(WM)], check=True)
print("wrote", RAW, WM)
```
