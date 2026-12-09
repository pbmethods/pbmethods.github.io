# Parenting vs genes: what adoptive families, shared homes, school levers and genes explain about how kids turn out

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-09.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/parenting-genes/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `parenting_vs_genes_chart.py`

```text
Parenting and schooling levers explain a few percent of how kids turn out; genes explain 40-75%.

What it shows. Every column is a share of the variation (variance) in an outcome among adults or older children,
from 0 to 80%, so the levers parents pull and the genes they pass on are on one scale. Four groups:

1. Adoption: what the adoptive family explains (navy). Sacerdote (2004), NBER WP 10894, "What Happens When We
   Randomly Assign Children to Families?", Appendix 3: R-squared from regressing Korean American adoptees' adult
   outcomes on the adoptive family's observables (mother's and father's education, college status, smoking and
   drinking, number of children, family income, parents' height, weight and obesity). Adoptees were assigned to
   families by a queue, so these are causal effects of the family environment that was measured. In-sample R-squared
   with about 15 regressors, so if anything biased up. Household income shows the family-income and log-income rows
   (6.9% and 11.3%).
2. Twins: shared family environment (c2) (light navy). The part of twin similarity not explained by genes, which includes
   everything twins raised together share (parents, home, schools, neighbourhood). Cognitive ability, personality
   and depression: Falconer c2 = 2 rDZ - rMZ from the weighted twin correlations in Polderman et al. (2015), Nature
   Genetics 47:702-709, Table 2 (cognitive domain rMZ .646, rDZ .371; temperament and personality functions .470,
   .234, a slightly negative c2 shown as 0; depressive episode .454, .253). Lifetime earnings: Hyytinen et al.
   (2019), J Econ Inequality 17:319-335, Finnish register twins, shared environment "explains very little" (ACE
   estimates negative, shown as 0). Educational attainment: Branigan, McCallum & Freese (2013), Social Forces
   92(1):109-140, meta-analytic grand mean c2 = .361, which twin designs inflate when spouses match on education.
3. School and neighbourhood levers (gray), as reviewed in Caplan's "Stop Pretending That Intensive Parenting..."
   (Bet On It). Effects are converted to a share of variance with standard formulas, assuming half of children
   get the lever (the split that maximizes it): for an effect of d SD, d^2/4 / (1 + d^2/4); for a p-point change in a
   binary outcome with base rate q, p^2/4 / (q(1-q)); for a continuous lever (per SD) with an earnings effect b in
   log points, (b / sigma)^2 with sigma = 0.8, a typical SD of US log earnings.
     - Teacher value-added: 1 SD better teacher for a year, +1.3% earnings (Chetty, Friedman & Rockoff 2014, AER).
     - Small classes, Project STAR: earnings effect not detectable at age 27 (Chetty et al. 2011, QJE). Shown at 0.
     - Boston universal pre-K lottery: +6 points high-school graduation (q .6-.8), +5.9 points ever attending a
       four-year college (q ~.5) (Gray-Lobe, Pathak & Walters 2023, QJE).
     - Getting your first-choice school: +.07 SD test scores (Abdulkadiroglu, Pathak, Schellenberg & Walters 2020,
       AER).
     - Premium SAT prep: +30-40 points, about .14-.19 SD of the combined score (Buchmann, Condron & Roscigno 2010).
     - Intensive math tutoring: +.16 to +.37 SD, short-run test scores (Guryan et al. 2023, AER).
     - Neighbourhood: each childhood year in a 1 SD better county +0.5% adult income for low-income children
       (Chetty & Hendren 2018, QJE); 20 years gives +10% per SD of county quality.
4. Genes: heritability (h2) (red, the point of the chart). Falconer h2 = 2 (rMZ - rDZ) from Polderman et al. (2015) Table 2 (cognitive
   .55, temperament and personality .47, depressive episode .40, weight maintenance .75, height .73, alcohol use
   disorders .44); educational attainment .40 (Branigan et al. 2013 grand mean); lifetime earnings .39 women to
   .54 men (Hyytinen et al. 2019).

Writes the original to ~/Desktop/Recent Projects/Substack Notes/Unwatermarked graphs/Parenting/ and the _wm copy to
~/Desktop/Recent Projects/Substack Notes/Parenting/, and the plotted values to parenting_vs_genes.csv next to this
script. Run with:
    uv run --with matplotlib,pillow,fonttools,pandas python notebooks/parenting/parenting_vs_genes_chart.py
```

### `parenting_vs_genes_alt_chart.py`

```text
ALT VERSION of parenting_vs_genes_chart.py: lollipop columns, a source under every column, and twin and
GWAS heritability side by side for each trait (twin gray, GWAS red). Same data as the original plus the GWAS rows.

Parenting and schooling levers explain a few percent of how kids turn out; genes explain 40-75%.

What it shows. Every column is a share of the variation (variance) in an outcome among adults or older children,
from 0 to 80%, so the levers parents pull and the genes they pass on are on one scale. Five groups:

1. Adoption: what the adoptive family explains (navy). Sacerdote (2004), NBER WP 10894, "What Happens When We
   Randomly Assign Children to Families?", Appendix 3: R-squared from regressing Korean American adoptees' adult
   outcomes on the adoptive family's observables (mother's and father's education, college status, smoking and
   drinking, number of children, family income, parents' height, weight and obesity). Adoptees were assigned to
   families by a queue, so these are causal effects of the family environment that was measured. In-sample R-squared
   with about 15 regressors, so if anything biased up. Household income shows the family-income and log-income rows
   (6.9% and 11.3%).
2. Twins: shared family environment (c2) (light navy). The part of twin similarity not explained by genes, which includes
   everything twins raised together share (parents, home, schools, neighbourhood). Cognitive ability, personality
   and depression: Falconer c2 = 2 rDZ - rMZ from the weighted twin correlations in Polderman et al. (2015), Nature
   Genetics 47:702-709, Table 2 (cognitive domain rMZ .646, rDZ .371; temperament and personality functions .470,
   .234, a slightly negative c2 shown as 0; depressive episode .454, .253). Lifetime earnings: Hyytinen et al.
   (2019), J Econ Inequality 17:319-335, Finnish register twins, shared environment "explains very little" (ACE
   estimates negative, shown as 0). Educational attainment: Branigan, McCallum & Freese (2013), Social Forces
   92(1):109-140, meta-analytic grand mean c2 = .361, which twin designs inflate when spouses match on education.
3. School and neighbourhood levers (gray), as reviewed in Caplan's "Stop Pretending That Intensive Parenting..."
   (Bet On It). Effects are converted to a share of variance with standard formulas, assuming half of children
   get the lever (the split that maximizes it): for an effect of d SD, d^2/4 / (1 + d^2/4); for a p-point change in a
   binary outcome with base rate q, p^2/4 / (q(1-q)); for a continuous lever (per SD) with an earnings effect b in
   log points, (b / sigma)^2 with sigma = 0.8, a typical SD of US log earnings.
     - Teacher value-added: 1 SD better teacher for a year, +1.3% earnings (Chetty, Friedman & Rockoff 2014, AER).
     - Small classes, Project STAR: earnings effect not detectable at age 27 (Chetty et al. 2011, QJE). Shown at 0.
     - Boston universal pre-K lottery: +6 points high-school graduation (q .6-.8), +5.9 points ever attending a
       four-year college (q ~.5) (Gray-Lobe, Pathak & Walters 2023, QJE).
     - Getting your first-choice school: +.07 SD test scores (Abdulkadiroglu, Pathak, Schellenberg & Walters 2020,
       AER).
     - Premium SAT prep: +30-40 points, about .14-.19 SD of the combined score (Buchmann, Condron & Roscigno 2010).
     - Intensive math tutoring: +.16 to +.37 SD, short-run test scores (Guryan et al. 2023, AER).
     - Neighbourhood: each childhood year in a 1 SD better county +0.5% adult income for low-income children
       (Chetty & Hendren 2018, QJE); 20 years gives +10% per SD of county quality.
4. Genes: heritability (h2) (red, the point of the chart). Falconer h2 = 2 (rMZ - rDZ) from Polderman et al. (2015) Table 2 (cognitive
   .55, temperament and personality .47, depressive episode .40, weight maintenance .75, height .73, alcohol use
   disorders .44); educational attainment .40 (Branigan et al. 2013 grand mean); lifetime earnings .39 women to
   .54 men (Hyytinen et al. 2019).
5. Genes measured in DNA: SNP heritability from GWAS (red, paired with each twin estimate in gray). The share of variance captured by measured
   genetic variants in unrelated people, so no twin assumptions. Where two estimates differ by method, the row shows
   the range (lower: common SNPs by LD score regression or GREML; upper: a second method or whole-genome sequence).
     - Weight (BMI) .24 common SNPs to .30 whole-genome; height .48 to .68 (Wainschtein et al. 2022, Nat Genet
       54:263-273, TOPMed, 25,465 unrelated Europeans).
     - Cognitive ability .19 (Savage et al. 2018, Nat Genet 50:912-919, LDSC, n = 269,867).
     - Household income .074 LDSC (Hill et al. 2019, Nat Commun 10:5741) to .11 GREML (Hill et al. 2016, Curr Biol
       26:3083-3089), UK Biobank. Household, not lifetime personal, earnings.
     - Personality: neuroticism, the best-measured Big Five trait, .10 LDSC (Nagel et al. 2018, Nat Genet
       50:920-927, n = 449,484) to .15 GREML (Power & Pluess 2015, Transl Psychiatry 5:e604).
     - Alcohol dependence .09, liability scale (Walters et al. 2018, Nat Neurosci 21:1656-1669).
     - Educational attainment .12 LDSC (Lee et al. 2018, Nat Genet 50:1112-1121, n = 1.1 million; Reporting
       Summary).
     - Major depression .087, liability scale, lifetime risk .15 (Wray et al. 2018, Nat Genet 50:668-681).
   GWAS estimates miss rare variants and imperfectly tagged ones, so they are lower bounds on the genetic share; for
   education and income they also carry some indirect (parental) and population-structure signal, which pushes up.

Writes the original to ~/Desktop/Recent Projects/Substack Notes/Unwatermarked graphs/Parenting/ and the _wm copy to
~/Desktop/Recent Projects/Substack Notes/Parenting/, and the plotted values to parenting_vs_genes_alt.csv next to this
script. Run with:
    uv run --with matplotlib,pillow,fonttools,pandas python notebooks/parenting/parenting_vs_genes_alt_chart.py
```

## Results

### `parenting_vs_genes.csv`

| group | outcome | lo | hi | source |
|---|---|---|---|---|
| adopt | College degree | 0.060 | 0.060 | Sacerdote 2004 |
| adopt | Household income (level, log) | 0.069 | 0.113 | Sacerdote 2004 |
| adopt | Smoking | 0.024 | 0.024 | Sacerdote 2004 |
| adopt | Height | 0.016 | 0.016 | Sacerdote 2004 |
| adopt | Body mass index | 0.012 | 0.012 | Sacerdote 2004 |
| adopt | Years of education | 0.053 | 0.053 | Sacerdote 2004 |
| twin_c | Educational attainment | 0.361 | 0.361 | Branigan et al. 2013 |
| twin_c | Cognitive ability | 0.096 | 0.096 | Polderman et al. 2015 |
| twin_c | Personality | 0.000 | 0.000 | Polderman et al. 2015 |
| twin_c | Depression | 0.052 | 0.052 | Polderman et al. 2015 |
| twin_c | Lifetime earnings | 0.000 | 0.000 | Hyytinen et al. 2019 |
| lever | Neighbourhood: 1 SD better county for all of childhood, adult income | 0.016 | 0.016 | Chetty & Hendren 2018 |
| lever | Intensive math tutoring, short-run test scores | 0.006 | 0.033 | Guryan et al. 2023 |
| lever | Premium SAT prep, SAT score | 0.005 | 0.009 | Buchmann et al. 2010 |
| lever | Universal pre-K, high-school graduation | 0.004 | 0.006 | Gray-Lobe et al. 2023 |
| lever | Universal pre-K, ever attends 4-year college | 0.004 | 0.004 | Gray-Lobe et al. 2023 |
| lever | First-choice school, test scores | 0.001 | 0.001 | Abdulkadiroglu et al. 2020 |
| lever | 1 SD better teacher for one year, adult earnings | 0.000 | 0.000 | Chetty, Friedman & Rockoff 2014 |
| lever | Small classes (Project STAR), earnings at 27 (not detectable) | 0.000 | 0.000 | Chetty et al. 2011 |
| gene | Weight | 0.746 | 0.746 | Polderman et al. 2015 |
| gene | Height | 0.730 | 0.730 | Polderman et al. 2015 |
| gene | Cognitive ability | 0.550 | 0.550 | Polderman et al. 2015 |
| gene | Lifetime earnings (women, men) | 0.390 | 0.540 | Hyytinen et al. 2019 |
| gene | Personality | 0.472 | 0.472 | Polderman et al. 2015 |
| gene | Alcohol use disorders | 0.442 | 0.442 | Polderman et al. 2015 |
| gene | Educational attainment | 0.400 | 0.400 | Branigan et al. 2013 |
| gene | Depression | 0.402 | 0.402 | Polderman et al. 2015 |

### `parenting_vs_genes_alt.csv`

| group | outcome | lo | hi | source |
|---|---|---|---|---|
| adopt | College degree | 0.060 | 0.060 | Sacerdote 2004 |
| adopt | Household income (level, log) | 0.069 | 0.113 | Sacerdote 2004 |
| adopt | Smoking | 0.024 | 0.024 | Sacerdote 2004 |
| adopt | Height | 0.016 | 0.016 | Sacerdote 2004 |
| adopt | Body mass index | 0.012 | 0.012 | Sacerdote 2004 |
| adopt | Years of education | 0.053 | 0.053 | Sacerdote 2004 |
| twin_c | Educational attainment | 0.361 | 0.361 | Branigan et al. 2013 |
| twin_c | Cognitive ability | 0.096 | 0.096 | Polderman et al. 2015 |
| twin_c | Personality | 0.000 | 0.000 | Polderman et al. 2015 |
| twin_c | Depression | 0.052 | 0.052 | Polderman et al. 2015 |
| twin_c | Lifetime earnings | 0.000 | 0.000 | Hyytinen et al. 2019 |
| lever | Neighbourhood: 1 SD better county for all of childhood, adult income | 0.016 | 0.016 | Chetty & Hendren 2018 |
| lever | Intensive math tutoring, short-run test scores | 0.006 | 0.033 | Guryan et al. 2023 |
| lever | Premium SAT prep, SAT score | 0.005 | 0.009 | Buchmann et al. 2010 |
| lever | Universal pre-K, high-school graduation | 0.004 | 0.006 | Gray-Lobe et al. 2023 |
| lever | Universal pre-K, ever attends 4-year college | 0.004 | 0.004 | Gray-Lobe et al. 2023 |
| lever | First-choice school, test scores | 0.001 | 0.001 | Abdulkadiroglu et al. 2020 |
| lever | 1 SD better teacher for one year, adult earnings | 0.000 | 0.000 | Chetty, Friedman & Rockoff 2014 |
| lever | Small classes (Project STAR), earnings at 27 (not detectable) | 0.000 | 0.000 | Chetty et al. 2011 |
| gene_twin | Weight / BMI | 0.746 | 0.746 | Polderman et al. 2015 |
| gene_gwas | Weight / BMI | 0.240 | 0.300 | Wainschtein et al. 2022 (common SNPs to whole genome) |
| gene_twin | Height | 0.730 | 0.730 | Polderman et al. 2015 |
| gene_gwas | Height | 0.480 | 0.680 | Wainschtein et al. 2022 (common SNPs to whole genome) |
| gene_twin | Cognitive ability | 0.550 | 0.550 | Polderman et al. 2015 |
| gene_gwas | Cognitive ability | 0.190 | 0.190 | Savage et al. 2018 |
| gene_twin | Lifetime earnings (twins, women-men) / household income (GWAS) | 0.390 | 0.540 | Hyytinen et al. 2019 |
| gene_gwas | Lifetime earnings (twins, women-men) / household income (GWAS) | 0.074 | 0.110 | Hill et al. 2019; 2016 |
| gene_twin | Personality (GWAS: neuroticism) | 0.472 | 0.472 | Polderman et al. 2015 |
| gene_gwas | Personality (GWAS: neuroticism) | 0.100 | 0.150 | Nagel et al. 2018; Power & Pluess 2015 |
| gene_twin | Alcohol use disorders / dependence | 0.442 | 0.442 | Polderman et al. 2015 |
| gene_gwas | Alcohol use disorders / dependence | 0.090 | 0.090 | Walters et al. 2018 |
| gene_twin | Educational attainment | 0.400 | 0.400 | Branigan et al. 2013 |
| gene_gwas | Educational attainment | 0.122 | 0.122 | Lee et al. 2018 |
| gene_twin | Depression | 0.402 | 0.402 | Polderman et al. 2015 |
| gene_gwas | Depression | 0.087 | 0.087 | Wray et al. 2018 |

## Notes and caveats

# Caveats: parenting vs genes

- **"Share of variance" is not "how much one child could change."** A lever can matter for a child and still
  explain little variance in the population. The chart compares how much of the differences between people each
  source accounts for.
- **The school and neighbourhood rows are conversions, not reported numbers.** Each study's effect is converted
  to a share of variance assuming half of children get the lever, which is the split that makes the share largest.
  Earnings effects use 0.8 as the SD of US log earnings. Tutoring and SAT prep are short-run test scores, not adult
  outcomes, and the neighbourhood effect is for low-income children over a whole childhood.
- **Adoption R² values come from in-sample regressions with about 15 family variables** on roughly 1,000 adoptees
  (Sacerdote 2004 working paper, Appendix 3), so they are biased up if anything. They capture only the measured
  family traits. Adoptive families were screened (income at least 125% of the poverty line), which narrows the
  range of family environments; this is Hilger's main objection.
- **Twin shared environment is an upper bound on parenting in one sense and a lower bound in another.** It includes
  everything twins share (schools, neighbourhood, parents' income), not just parenting. But it misses parenting
  that treats siblings differently, which twin designs count as unique environment.
- **Education is the exception.** Twin studies put shared environment for educational attainment at 0.36, as large
  as heritability (Branigan et al. 2013). Some of that is inflated by assortative mating, which raises fraternal
  twins' similarity, and the adoption estimate is near 5%, but the twin number is shown as reported.
- **Heritability is computed from Polderman's twin correlations with Falconer's formulas**, h² = 2(rMZ − rDZ) and
  c² = 2rDZ − rMZ. Across all traits this gives a higher h² (0.59) than the average of model-fitted estimates
  Polderman reports (0.49). Heritability describes these populations and environments, mostly rich countries in
  the 20th century; it is not fixed.
- **Within-family genomic estimates of heritability are lower** for education and earnings (about 0.15–0.2 for
  education's direct genetic effect). The gap between twin and DNA-based estimates for social outcomes is unresolved.
- **The GWAS panel is a floor on the genetic share, not a rival estimate.** SNP heritability counts only the
  variants a genotyping array tags, so it misses most rare variants; whole-genome data lift height from 0.48 to
  0.68 and BMI from 0.24 to 0.30 (Wainschtein et al. 2022). For education and income it also picks up some
  indirect (parental) and population-structure signal, so those two are not clean direct effects. Income is
  household income in UK Biobank, not lifetime personal earnings; personality is neuroticism only; alcohol and
  depression are disorder diagnoses on the liability scale, whose value depends on the assumed prevalence.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `parenting_vs_genes_chart.py`

```python
"""Parenting and schooling levers explain a few percent of how kids turn out; genes explain 40-75%.

What it shows. Every column is a share of the variation (variance) in an outcome among adults or older children,
from 0 to 80%, so the levers parents pull and the genes they pass on are on one scale. Four groups:

1. Adoption: what the adoptive family explains (navy). Sacerdote (2004), NBER WP 10894, "What Happens When We
   Randomly Assign Children to Families?", Appendix 3: R-squared from regressing Korean American adoptees' adult
   outcomes on the adoptive family's observables (mother's and father's education, college status, smoking and
   drinking, number of children, family income, parents' height, weight and obesity). Adoptees were assigned to
   families by a queue, so these are causal effects of the family environment that was measured. In-sample R-squared
   with about 15 regressors, so if anything biased up. Household income shows the family-income and log-income rows
   (6.9% and 11.3%).
2. Twins: shared family environment (c2) (light navy). The part of twin similarity not explained by genes, which includes
   everything twins raised together share (parents, home, schools, neighbourhood). Cognitive ability, personality
   and depression: Falconer c2 = 2 rDZ - rMZ from the weighted twin correlations in Polderman et al. (2015), Nature
   Genetics 47:702-709, Table 2 (cognitive domain rMZ .646, rDZ .371; temperament and personality functions .470,
   .234, a slightly negative c2 shown as 0; depressive episode .454, .253). Lifetime earnings: Hyytinen et al.
   (2019), J Econ Inequality 17:319-335, Finnish register twins, shared environment "explains very little" (ACE
   estimates negative, shown as 0). Educational attainment: Branigan, McCallum & Freese (2013), Social Forces
   92(1):109-140, meta-analytic grand mean c2 = .361, which twin designs inflate when spouses match on education.
3. School and neighbourhood levers (gray), as reviewed in Caplan's "Stop Pretending That Intensive Parenting..."
   (Bet On It). Effects are converted to a share of variance with standard formulas, assuming half of children
   get the lever (the split that maximizes it): for an effect of d SD, d^2/4 / (1 + d^2/4); for a p-point change in a
   binary outcome with base rate q, p^2/4 / (q(1-q)); for a continuous lever (per SD) with an earnings effect b in
   log points, (b / sigma)^2 with sigma = 0.8, a typical SD of US log earnings.
     - Teacher value-added: 1 SD better teacher for a year, +1.3% earnings (Chetty, Friedman & Rockoff 2014, AER).
     - Small classes, Project STAR: earnings effect not detectable at age 27 (Chetty et al. 2011, QJE). Shown at 0.
     - Boston universal pre-K lottery: +6 points high-school graduation (q .6-.8), +5.9 points ever attending a
       four-year college (q ~.5) (Gray-Lobe, Pathak & Walters 2023, QJE).
     - Getting your first-choice school: +.07 SD test scores (Abdulkadiroglu, Pathak, Schellenberg & Walters 2020,
       AER).
     - Premium SAT prep: +30-40 points, about .14-.19 SD of the combined score (Buchmann, Condron & Roscigno 2010).
     - Intensive math tutoring: +.16 to +.37 SD, short-run test scores (Guryan et al. 2023, AER).
     - Neighbourhood: each childhood year in a 1 SD better county +0.5% adult income for low-income children
       (Chetty & Hendren 2018, QJE); 20 years gives +10% per SD of county quality.
4. Genes: heritability (h2) (red, the point of the chart). Falconer h2 = 2 (rMZ - rDZ) from Polderman et al. (2015) Table 2 (cognitive
   .55, temperament and personality .47, depressive episode .40, weight maintenance .75, height .73, alcohol use
   disorders .44); educational attainment .40 (Branigan et al. 2013 grand mean); lifetime earnings .39 women to
   .54 men (Hyytinen et al. 2019).

Writes the original to ~/Desktop/Recent Projects/Substack Notes/Unwatermarked graphs/Parenting/ and the _wm copy to
~/Desktop/Recent Projects/Substack Notes/Parenting/, and the plotted values to parenting_vs_genes.csv next to this
script. Run with:
    uv run --with matplotlib,pillow,fonttools,pandas python notebooks/parenting/parenting_vs_genes_chart.py
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
SUBDIR = "Parenting"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED, GRID, SURFACE = pb.INK, pb.INK2, pb.MUTED, pb.GRID, pb.SURFACE
SIG_LNEARN = 0.8


def d2var(d):  # effect of d SD, half of children treated
    return (d * d / 4) / (1 + d * d / 4)


def pp2var(p, q):  # p-point change in a binary outcome with base rate q, half treated
    return (p * p / 4) / (q * (1 - q))


def fal(rmz, rdz):
    return max(2 * (rmz - rdz), 0), max(2 * rdz - rmz, 0)


cog, per, dep = fal(.646, .371), fal(.470, .234), fal(.454, .253)
weight, height, alc = fal(.810, .437), fal(.908, .543), fal(.630, .409)

# group, short label (chart), full outcome (csv), lo, hi, source; † marks a footnoted exception
ROWS = [
    ("adopt", "College", "College degree", .060, .060, "Sacerdote 2004"),
    ("adopt", "Income", "Household income (level, log)", .069, .113, "Sacerdote 2004"),
    ("adopt", "Smoking", "Smoking", .024, .024, "Sacerdote 2004"),
    ("adopt", "Height", "Height", .016, .016, "Sacerdote 2004"),
    ("adopt", "Weight\n(BMI)", "Body mass index", .012, .012, "Sacerdote 2004"),
    ("adopt", "Educa-\ntion", "Years of education", .053, .053, "Sacerdote 2004"),
    ("twin_c", "Educa-\ntion†", "Educational attainment", .361, .361, "Branigan et al. 2013"),
    ("twin_c", "IQ", "Cognitive ability", cog[1], cog[1], "Polderman et al. 2015"),
    ("twin_c", "Person-\nality", "Personality", per[1], per[1], "Polderman et al. 2015"),
    ("twin_c", "Depres-\nsion", "Depression", dep[1], dep[1], "Polderman et al. 2015"),
    ("twin_c", "Earn-\nings", "Lifetime earnings", 0, 0, "Hyytinen et al. 2019"),
    ("lever", "Better\nneighbor-\nhood", "Neighbourhood: 1 SD better county for all of childhood, adult income",
     (0.10 / SIG_LNEARN) ** 2, (0.10 / SIG_LNEARN) ** 2, "Chetty & Hendren 2018"),
    ("lever", "Tutoring", "Intensive math tutoring, short-run test scores", d2var(.16), d2var(.37),
     "Guryan et al. 2023"),
    ("lever", "SAT\nprep", "Premium SAT prep, SAT score", d2var(.14), d2var(.19), "Buchmann et al. 2010"),
    ("lever", "Pre-K:\ngrad", "Universal pre-K, high-school graduation", pp2var(.06, .6), pp2var(.06, .8),
     "Gray-Lobe et al. 2023"),
    ("lever", "Pre-K:\ncollege", "Universal pre-K, ever attends 4-year college", pp2var(.059, .5),
     pp2var(.059, .5), "Gray-Lobe et al. 2023"),
    ("lever", "Choice\nschool", "First-choice school, test scores", d2var(.07), d2var(.07),
     "Abdulkadiroglu et al. 2020"),
    ("lever", "Great\nteacher", "1 SD better teacher for one year, adult earnings", (0.013 / SIG_LNEARN) ** 2,
     (0.013 / SIG_LNEARN) ** 2, "Chetty, Friedman & Rockoff 2014"),
    ("lever", "Small\nclasses", "Small classes (Project STAR), earnings at 27 (not detectable)", 0, 0,
     "Chetty et al. 2011"),
    ("gene", "Weight", "Weight", weight[0], weight[0], "Polderman et al. 2015"),
    ("gene", "Height", "Height", height[0], height[0], "Polderman et al. 2015"),
    ("gene", "IQ", "Cognitive ability", cog[0], cog[0], "Polderman et al. 2015"),
    ("gene", "Earn-\nings", "Lifetime earnings (women, men)", .39, .54, "Hyytinen et al. 2019"),
    ("gene", "Person-\nality", "Personality", per[0], per[0], "Polderman et al. 2015"),
    ("gene", "Alcohol", "Alcohol use disorders", alc[0], alc[0], "Polderman et al. 2015"),
    ("gene", "Educa-\ntion", "Educational attainment", .400, .400, "Branigan et al. 2013"),
    ("gene", "Depres-\nsion", "Depression", dep[0], dep[0], "Polderman et al. 2015"),
]
# group -> mark color, band tint, section title (superscript = footnote)
GROUPS = {
    "adopt": (pb.NAVY, "#eef1f6", "The family that\nadopted them¹"),
    "twin_c": ("#4a6ea3", "#f1f4f9", "Growing up in\nthe same home²"),
    "lever": (pb.GRAYS[1], "#f3f2ef", "Schools, programs,\nneighborhoods³"),
    "gene": (pb.RED, "#fcefee", "Genes⁴"),
}


def pct(v):
    if v == 0:
        return "0"
    if v < 0.01:
        return "<1"
    return f"{v * 100:.0f}"


def label(lo, hi):
    a, b = pct(lo), pct(hi)
    if a == b:
        return f"{a}%"
    return f"≤{b}%" if a == "<1" else f"{a}–{b}%"


FOOTNOTE = (
    "Each bar: the share of the variation between people in that outcome explained by the source. A lighter top "
    "shows a range of estimates.\n"
    "1. Korean American adoptees placed with US families by waiting list (Sacerdote 2004, NBER WP 10894): adult "
    "outcomes explained by the adoptive family's education, income, size, habits and body size.\n"
    "2. Twins raised together: shared family environment, c² = 2rDZ − rMZ (Polderman et al. 2015; earnings: Hyytinen "
    "et al. 2019; education: Branigan et al. 2013). †Spouses who match on education make fraternal twins more alike, which twin models count as shared home; "
    "adoption, which has no such bias, puts it near 5%.\n"
    "3. Effects reviewed by Bryan Caplan, converted to a share of variance as if half of children got each one; "
    "tutoring and SAT prep are short-run test scores.   4. Heritability, h² = 2(rMZ − rDZ), from the same twin studies."
)


def main():
    df = pd.DataFrame(ROWS, columns=["group", "short", "outcome", "lo", "hi", "source"])
    df.drop(columns="short").to_csv(HERE / "parenting_vs_genes.csv", index=False, float_format="%.4f")

    fig, ax = plt.subplots(figsize=(19.5, 8.8))
    fig.subplots_adjust(left=0.04, right=0.99, top=0.835, bottom=0.2)
    GAP, TOP, PAD = 0.7, 0.86, 0.25
    x, xs, spans = 0.0, [], {}
    for g in df.group:
        if spans and g not in spans:
            x += GAP + 2 * PAD
        spans.setdefault(g, [x, x])[1] = x
        xs.append(x)
        x += 1
    df["x"] = xs

    for g, (x0, x1) in spans.items():
        col, tint, title = GROUPS[g]
        ax.add_patch(plt.Rectangle((x0 - 0.5 - PAD, 0), x1 - x0 + 1 + 2 * PAD, TOP, facecolor=tint, edgecolor=col,
                                   linewidth=1.1, zorder=0))
        ax.text(x0 - 0.5, TOP - 0.02, title, ha="left", va="top", fontsize=12.5, fontweight="bold", color=INK,
                linespacing=1.15, zorder=5)

    for r in df.itertuples():
        col = GROUPS[r.group][0]
        big = r.group == "gene"
        ax.bar(r.x, r.lo, width=1.0, color=col, edgecolor=SURFACE, linewidth=1.5, zorder=3)
        if r.hi > r.lo:  # range: lighter cap from the low to the high estimate
            ax.bar(r.x, r.hi - r.lo, bottom=r.lo, width=1.0, color=col, alpha=0.45, edgecolor=SURFACE,
                   linewidth=1.5, zorder=3)
        ax.annotate(label(r.lo, r.hi), (r.x, r.hi), xytext=(0, 5), textcoords="offset points",
                    ha="center", va="bottom", fontsize=12.5 if big else 10.5, fontweight="bold", color=INK, zorder=5)
        ax.text(r.x, -0.018, r.short, ha="center", va="top", fontsize=9.4, color=INK, linespacing=1.05)

    # the one outcome measured both ways: adoption vs twins on education
    xa = df.loc[(df.group == "adopt") & df.outcome.str.startswith("Years of education"), "x"].item()
    xt = df.loc[(df.group == "twin_c") & df.outcome.str.startswith("Educational"), "x"].item()
    yb = 0.45
    ax.plot([xa, xa, xt, xt], [0.10, yb, yb, 0.405], color=INK2, linewidth=1.1, zorder=4)
    ax.text((xa + xt) / 2, yb + 0.012, "Education measured two ways: 5% by adoption, 36% in twins.\n"
            "The twin number is inflated by assortative mating†", ha="center", va="bottom", fontsize=10,
            color=INK, linespacing=1.3, zorder=5, bbox=dict(facecolor=SURFACE, edgecolor="none", pad=2))

    ax.set_xlim(-0.5 - PAD - 0.1, x - 0.5 + PAD + 0.1)
    ax.set_ylim(0, TOP)
    ax.set_xticks([])
    ax.set_yticks([0, .2, .4, .6, .8])
    ax.set_yticklabels(["0", "20%", "40%", "60%", "80%"], fontsize=10)
    ax.yaxis.grid(True, color=GRID, linewidth=0.8, zorder=1)
    ax.set_axisbelow(False)

    fig.text(0.03, 0.945, "Parents and schools explain a few percent of how kids turn out. Genes explain 40–75%",
             fontsize=19, fontweight="bold", color=INK)
    fig.text(0.03, 0.895, "How much of the differences between adults each one explains, for the outcomes parents "
             "care about", fontsize=12, color=INK2, va="top")
    fig.text(0.03, 0.018, FOOTNOTE, fontsize=8, color=MUTED, linespacing=1.55)

    out = NOTES / "Unwatermarked graphs" / SUBDIR / "parenting_vs_genes.png"
    out.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(out, dpi=200, facecolor=SURFACE)
    plt.close(fig)
    wm = NOTES / SUBDIR / (out.stem + "_wm.png")
    wm.parent.mkdir(parents=True, exist_ok=True)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)], check=True)
    print(out, wm, sep="\n")


if __name__ == "__main__":
    main()
```

### `parenting_vs_genes_alt_chart.py`

```python
"""ALT VERSION of parenting_vs_genes_chart.py: lollipop columns, a source under every column, and twin and
GWAS heritability side by side for each trait (twin gray, GWAS red). Same data as the original plus the GWAS rows.

Parenting and schooling levers explain a few percent of how kids turn out; genes explain 40-75%.

What it shows. Every column is a share of the variation (variance) in an outcome among adults or older children,
from 0 to 80%, so the levers parents pull and the genes they pass on are on one scale. Five groups:

1. Adoption: what the adoptive family explains (navy). Sacerdote (2004), NBER WP 10894, "What Happens When We
   Randomly Assign Children to Families?", Appendix 3: R-squared from regressing Korean American adoptees' adult
   outcomes on the adoptive family's observables (mother's and father's education, college status, smoking and
   drinking, number of children, family income, parents' height, weight and obesity). Adoptees were assigned to
   families by a queue, so these are causal effects of the family environment that was measured. In-sample R-squared
   with about 15 regressors, so if anything biased up. Household income shows the family-income and log-income rows
   (6.9% and 11.3%).
2. Twins: shared family environment (c2) (light navy). The part of twin similarity not explained by genes, which includes
   everything twins raised together share (parents, home, schools, neighbourhood). Cognitive ability, personality
   and depression: Falconer c2 = 2 rDZ - rMZ from the weighted twin correlations in Polderman et al. (2015), Nature
   Genetics 47:702-709, Table 2 (cognitive domain rMZ .646, rDZ .371; temperament and personality functions .470,
   .234, a slightly negative c2 shown as 0; depressive episode .454, .253). Lifetime earnings: Hyytinen et al.
   (2019), J Econ Inequality 17:319-335, Finnish register twins, shared environment "explains very little" (ACE
   estimates negative, shown as 0). Educational attainment: Branigan, McCallum & Freese (2013), Social Forces
   92(1):109-140, meta-analytic grand mean c2 = .361, which twin designs inflate when spouses match on education.
3. School and neighbourhood levers (gray), as reviewed in Caplan's "Stop Pretending That Intensive Parenting..."
   (Bet On It). Effects are converted to a share of variance with standard formulas, assuming half of children
   get the lever (the split that maximizes it): for an effect of d SD, d^2/4 / (1 + d^2/4); for a p-point change in a
   binary outcome with base rate q, p^2/4 / (q(1-q)); for a continuous lever (per SD) with an earnings effect b in
   log points, (b / sigma)^2 with sigma = 0.8, a typical SD of US log earnings.
     - Teacher value-added: 1 SD better teacher for a year, +1.3% earnings (Chetty, Friedman & Rockoff 2014, AER).
     - Small classes, Project STAR: earnings effect not detectable at age 27 (Chetty et al. 2011, QJE). Shown at 0.
     - Boston universal pre-K lottery: +6 points high-school graduation (q .6-.8), +5.9 points ever attending a
       four-year college (q ~.5) (Gray-Lobe, Pathak & Walters 2023, QJE).
     - Getting your first-choice school: +.07 SD test scores (Abdulkadiroglu, Pathak, Schellenberg & Walters 2020,
       AER).
     - Premium SAT prep: +30-40 points, about .14-.19 SD of the combined score (Buchmann, Condron & Roscigno 2010).
     - Intensive math tutoring: +.16 to +.37 SD, short-run test scores (Guryan et al. 2023, AER).
     - Neighbourhood: each childhood year in a 1 SD better county +0.5% adult income for low-income children
       (Chetty & Hendren 2018, QJE); 20 years gives +10% per SD of county quality.
4. Genes: heritability (h2) (red, the point of the chart). Falconer h2 = 2 (rMZ - rDZ) from Polderman et al. (2015) Table 2 (cognitive
   .55, temperament and personality .47, depressive episode .40, weight maintenance .75, height .73, alcohol use
   disorders .44); educational attainment .40 (Branigan et al. 2013 grand mean); lifetime earnings .39 women to
   .54 men (Hyytinen et al. 2019).
5. Genes measured in DNA: SNP heritability from GWAS (red, paired with each twin estimate in gray). The share of variance captured by measured
   genetic variants in unrelated people, so no twin assumptions. Where two estimates differ by method, the row shows
   the range (lower: common SNPs by LD score regression or GREML; upper: a second method or whole-genome sequence).
     - Weight (BMI) .24 common SNPs to .30 whole-genome; height .48 to .68 (Wainschtein et al. 2022, Nat Genet
       54:263-273, TOPMed, 25,465 unrelated Europeans).
     - Cognitive ability .19 (Savage et al. 2018, Nat Genet 50:912-919, LDSC, n = 269,867).
     - Household income .074 LDSC (Hill et al. 2019, Nat Commun 10:5741) to .11 GREML (Hill et al. 2016, Curr Biol
       26:3083-3089), UK Biobank. Household, not lifetime personal, earnings.
     - Personality: neuroticism, the best-measured Big Five trait, .10 LDSC (Nagel et al. 2018, Nat Genet
       50:920-927, n = 449,484) to .15 GREML (Power & Pluess 2015, Transl Psychiatry 5:e604).
     - Alcohol dependence .09, liability scale (Walters et al. 2018, Nat Neurosci 21:1656-1669).
     - Educational attainment .12 LDSC (Lee et al. 2018, Nat Genet 50:1112-1121, n = 1.1 million; Reporting
       Summary).
     - Major depression .087, liability scale, lifetime risk .15 (Wray et al. 2018, Nat Genet 50:668-681).
   GWAS estimates miss rare variants and imperfectly tagged ones, so they are lower bounds on the genetic share; for
   education and income they also carry some indirect (parental) and population-structure signal, which pushes up.

Writes the original to ~/Desktop/Recent Projects/Substack Notes/Unwatermarked graphs/Parenting/ and the _wm copy to
~/Desktop/Recent Projects/Substack Notes/Parenting/, and the plotted values to parenting_vs_genes_alt.csv next to this
script. Run with:
    uv run --with matplotlib,pillow,fonttools,pandas python notebooks/parenting/parenting_vs_genes_alt_chart.py
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
SUBDIR = "Parenting"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED, GRID, SURFACE = pb.INK, pb.INK2, pb.MUTED, pb.GRID, pb.SURFACE
SIG_LNEARN = 0.8


def d2var(d):  # effect of d SD, half of children treated
    return (d * d / 4) / (1 + d * d / 4)


def pp2var(p, q):  # p-point change in a binary outcome with base rate q, half treated
    return (p * p / 4) / (q * (1 - q))


def fal(rmz, rdz):
    return max(2 * (rmz - rdz), 0), max(2 * rdz - rmz, 0)


cog, per, dep = fal(.646, .371), fal(.470, .234), fal(.454, .253)
weight, height, alc = fal(.810, .437), fal(.908, .543), fal(.630, .409)

# group, short label (chart), full outcome (csv), lo, hi, source (chart, \n wraps), full source (csv)
ROWS = [
    ("adopt", "College\ndegree", "College degree", .060, .060, "Sacerdote\n2004", "Sacerdote 2004"),
    ("adopt", "Income", "Household income (level, log)", .069, .113, "Sacerdote\n2004", "Sacerdote 2004"),
    ("adopt", "Smoking", "Smoking", .024, .024, "Sacerdote\n2004", "Sacerdote 2004"),
    ("adopt", "Height", "Height", .016, .016, "Sacerdote\n2004", "Sacerdote 2004"),
    ("adopt", "Weight\n(BMI)", "Body mass index", .012, .012, "Sacerdote\n2004", "Sacerdote 2004"),
    ("adopt", "Educa-\ntion", "Years of education", .053, .053, "Sacerdote\n2004", "Sacerdote 2004"),
    ("twin_c", "Educa-\ntion†", "Educational attainment", .361, .361, "Branigan\n2013", "Branigan et al. 2013"),
    ("twin_c", "IQ", "Cognitive ability", cog[1], cog[1], "Polderman\n2015", "Polderman et al. 2015"),
    ("twin_c", "Person-\nality", "Personality", per[1], per[1], "Polderman\n2015", "Polderman et al. 2015"),
    ("twin_c", "Depres-\nsion", "Depression", dep[1], dep[1], "Polderman\n2015", "Polderman et al. 2015"),
    ("twin_c", "Earnings", "Lifetime earnings", 0, 0, "Hyytinen\n2019", "Hyytinen et al. 2019"),
    ("lever", "Better\nneighbor-\nhood", "Neighbourhood: 1 SD better county for all of childhood, adult income",
     (0.10 / SIG_LNEARN) ** 2, (0.10 / SIG_LNEARN) ** 2, "Chetty &\nHendren 2018", "Chetty & Hendren 2018"),
    ("lever", "Tutoring", "Intensive math tutoring, short-run test scores", d2var(.16), d2var(.37),
     "Guryan\n2023", "Guryan et al. 2023"),
    ("lever", "SAT\nprep", "Premium SAT prep, SAT score", d2var(.14), d2var(.19), "Buchmann\n2010",
     "Buchmann et al. 2010"),
    ("lever", "Pre-K:\nHS grad", "Universal pre-K, high-school graduation", pp2var(.06, .6), pp2var(.06, .8),
     "Gray-Lobe\n2023", "Gray-Lobe et al. 2023"),
    ("lever", "Pre-K:\ncollege", "Universal pre-K, ever attends 4-year college", pp2var(.059, .5),
     pp2var(.059, .5), "Gray-Lobe\n2023", "Gray-Lobe et al. 2023"),
    ("lever", "Choice\nschool", "First-choice school, test scores", d2var(.07), d2var(.07),
     "Abdulka-\ndiroğlu 2020", "Abdulkadiroglu et al. 2020"),
    ("lever", "Great\nteacher", "1 SD better teacher for one year, adult earnings", (0.013 / SIG_LNEARN) ** 2,
     (0.013 / SIG_LNEARN) ** 2, "Chetty\n2014", "Chetty, Friedman & Rockoff 2014"),
    ("lever", "Small\nclasses", "Small classes (Project STAR), earnings at 27 (not detectable)", 0, 0,
     "Chetty\n2011", "Chetty et al. 2011"),
]
# genes, one trait per pair: short label, csv outcome, (twin lo, hi, chart source, csv source),
# (GWAS lo, hi, chart source, csv source)
GENES = [
    ("Weight", "Weight / BMI", (weight[0], weight[0], "Polderman 2015", "Polderman et al. 2015"),
     (.24, .30, "Wainschtein 2022", "Wainschtein et al. 2022 (common SNPs to whole genome)")),
    ("Height", "Height", (height[0], height[0], "Polderman 2015", "Polderman et al. 2015"),
     (.48, .68, "Wainschtein 2022", "Wainschtein et al. 2022 (common SNPs to whole genome)")),
    ("IQ", "Cognitive ability", (cog[0], cog[0], "Polderman 2015", "Polderman et al. 2015"),
     (.19, .19, "Savage 2018", "Savage et al. 2018")),
    ("Earnings", "Lifetime earnings (twins, women-men) / household income (GWAS)",
     (.39, .54, "Hyytinen 2019", "Hyytinen et al. 2019"), (.074, .11, "Hill 2019, 2016", "Hill et al. 2019; 2016")),
    ("Personality", "Personality (GWAS: neuroticism)", (per[0], per[0], "Polderman 2015", "Polderman et al. 2015"),
     (.10, .15, "Nagel 2018", "Nagel et al. 2018; Power & Pluess 2015")),
    ("Alcohol", "Alcohol use disorders / dependence", (alc[0], alc[0], "Polderman 2015", "Polderman et al. 2015"),
     (.09, .09, "Walters 2018", "Walters et al. 2018")),
    ("Education", "Educational attainment", (.400, .400, "Branigan 2013", "Branigan et al. 2013"),
     (.122, .122, "Lee 2018", "Lee et al. 2018")),
    ("Depression", "Depression", (dep[0], dep[0], "Polderman 2015", "Polderman et al. 2015"),
     (.087, .087, "Wray 2018", "Wray et al. 2018")),
]
TWIN_H2 = pb.GRAYS[0]  # twin heritability recedes; GWAS is the point
# group -> mark color, band tint, section title (superscript = footnote)
GROUPS = {
    "adopt": (pb.NAVY, "#eef1f6", "The family that\nadopted them¹"),
    "twin_c": ("#4a6ea3", "#f1f4f9", "Growing up in\nthe same home²"),
    "lever": (pb.GRAYS[1], "#f3f2ef", "Schools, programs,\nneighborhoods³"),
    "gene": (pb.RED, "#fcefee", "Genes⁴"),
}


def pct(v):
    if v == 0:
        return "0"
    if v < 0.01:
        return "<1"
    return f"{v * 100:.0f}"


def label(lo, hi):
    a, b = pct(lo), pct(hi)
    return f"{a}%" if a == b else f"{a}–{b}%"


FOOTNOTE = (
    "Each column is the share of the variation between people in an outcome that the source explains (0 to 80%). "
    "Ranges are shown as a solid segment. The study behind each column is named under it.\n"
    "1. Korean American adoptees placed with US families by waiting list (Sacerdote 2004, NBER WP 10894): share of "
    "adult outcomes explained by the adoptive family's education, income, size, habits and body size.\n"
    "2. Twins: shared family environment, c² = 2rDZ − rMZ. †Spouses who match on education make fraternal twins more "
    "alike, which twin models count as shared home; adoption, which has no such bias, puts it near 5%.\n"
    "3. Effects reviewed by Caplan (Bet On It), converted to a share of variance as if half of children got each one; "
    "tutoring and SAT prep are short-run test scores.\n"
    "4. Twin heritability, h² = 2(rMZ − rDZ). DNA: SNP heritability from GWAS of unrelated people, ranges from common "
    "SNPs to a second method or whole genome; it misses rare variants, so it is a floor.\n"
    "    DNA earnings are household income, personality is neuroticism, disorders on the liability scale. Full sources "
    "and conversions: methods page."
)


def lollipop(ax, x, lo, hi, col, big):
    ax.plot([x, x], [0, hi], color=col, linewidth=2.4 if big else 1.6, linestyle=(0, (1.2, 1.6)),
            dash_capstyle="round", zorder=2)
    if hi > lo:
        ax.plot([x, x], [lo, hi], color=col, linewidth=7, solid_capstyle="round", zorder=3)
    ax.scatter([x], [hi], s=150 if big else 80, color=col, zorder=4, edgecolor=SURFACE, linewidth=1.5)
    ax.annotate(label(lo, hi), (x, hi), xytext=(0, 9 if big else 8), textcoords="offset points", ha="center",
                va="bottom", fontsize=11.5 if big else 10, fontweight="bold", color=INK, zorder=5)


def main():
    df = pd.DataFrame(ROWS, columns=["group", "short", "outcome", "lo", "hi", "src", "source"])
    gene_rows = []
    for short, outcome, tw, gw in GENES:
        gene_rows.append(("gene_twin", outcome, tw[0], tw[1], tw[3]))
        gene_rows.append(("gene_gwas", outcome, gw[0], gw[1], gw[3]))
    pd.concat([df[["group", "outcome", "lo", "hi", "source"]],
               pd.DataFrame(gene_rows, columns=["group", "outcome", "lo", "hi", "source"])]).to_csv(
        HERE / "parenting_vs_genes_alt.csv", index=False, float_format="%.4f")

    fig, ax = plt.subplots(figsize=(20, 9.4))
    fig.subplots_adjust(left=0.04, right=0.99, top=0.81, bottom=0.27)
    GAP, TOP, PAIR, STEP = 1.0, 0.93, 0.72, 1.75
    x, xs, spans = 0.0, [], {}
    for g in df.group:
        if spans and g not in spans:
            x += GAP
        spans.setdefault(g, [x, x])[1] = x
        xs.append(x)
        x += 1
    df["x"] = xs
    x += GAP - 1 + STEP / 2
    centers = [x + i * STEP for i in range(len(GENES))]
    spans["gene"] = [centers[0] - STEP / 2 + 0.5, centers[-1] + STEP / 2 - 0.5]
    xmax = centers[-1] + STEP / 2

    for g, (x0, x1) in spans.items():
        col, tint, title = GROUPS[g]
        ax.add_patch(plt.Rectangle((x0 - 0.5, 0), x1 - x0 + 1, TOP, facecolor=tint, edgecolor=col,
                                   linewidth=1.1, zorder=0))
        ax.text(x0 - 0.3, TOP - 0.02, title, ha="left", va="top", fontsize=12.5, fontweight="bold", color=INK,
                linespacing=1.15, zorder=5)

    # gene panel key, to the right of its title
    gx = centers[5] - 0.6
    for i, (col, txt) in enumerate([(TWIN_H2, "Twin studies"), (pb.RED, "Measured DNA (GWAS), a floor")]):
        yk = 0.74 - i * 0.045
        ax.scatter([gx], [yk], s=70, color=col, edgecolor=SURFACE, linewidth=1.2, zorder=5)
        ax.text(gx + 0.25, yk, txt, va="center", fontsize=10.5, color=INK, zorder=5)

    for r in df.itertuples():
        lollipop(ax, r.x, r.lo, r.hi, GROUPS[r.group][0], False)
        ax.text(r.x, -0.018, r.short, ha="center", va="top", fontsize=9.6, color=INK, linespacing=1.05)
        ax.text(r.x, -0.13, r.src, ha="center", va="top", fontsize=7.4, color=MUTED, linespacing=1.1)

    for c, (short, _, tw, gw) in zip(centers, GENES):
        lollipop(ax, c - PAIR / 2, tw[0], tw[1], TWIN_H2, True)
        lollipop(ax, c + PAIR / 2, gw[0], gw[1], pb.RED, True)
        ax.text(c, -0.018, short, ha="center", va="top", fontsize=9.6, color=INK)
        ax.text(c, -0.13, f"{tw[2]}\n{gw[2]}", ha="center", va="top", fontsize=7.4, color=MUTED, linespacing=1.25)

    # the one outcome measured both ways: adoption vs twins on education
    xa = df.loc[(df.group == "adopt") & df.outcome.str.startswith("Years of education"), "x"].item()
    xt = df.loc[(df.group == "twin_c") & df.outcome.str.startswith("Educational"), "x"].item()
    yb = 0.5
    ax.plot([xa, xa, xt, xt], [0.11, yb, yb, 0.42], color=INK2, linewidth=1.1, zorder=4)
    ax.text((xa + xt) / 2, yb + 0.012, "Education measured two ways: 5% by adoption, 36% in twins.\n"
            "The twin number is inflated by assortative mating†", ha="center", va="bottom", fontsize=10,
            color=INK, linespacing=1.3, zorder=5, bbox=dict(facecolor=SURFACE, edgecolor="none", pad=2))

    ax.set_xlim(-0.6, xmax + 0.1)
    ax.set_ylim(0, TOP)
    ax.set_xticks([])
    ax.set_yticks([0, .2, .4, .6, .8])
    ax.set_yticklabels(["0", "20%", "40%", "60%", "80%"], fontsize=10)
    ax.yaxis.grid(True, color=GRID, linewidth=0.8, zorder=1)
    ax.set_axisbelow(False)

    fig.text(0.03, 0.945, "Parents and schools explain a few percent of how kids turn out. Genes explain 40–75%",
             fontsize=19, fontweight="bold", color=INK)
    fig.text(0.03, 0.9, "How much of the differences between adults each one explains, for the outcomes parents care "
             "about. Genes measured two ways: twin studies, and the DNA variants GWAS can already see",
             fontsize=12, color=INK2, va="top")
    fig.text(0.03, 0.018, FOOTNOTE, fontsize=8, color=MUTED, linespacing=1.55)

    out = NOTES / "Unwatermarked graphs" / SUBDIR / "parenting_vs_genes_alt.png"
    out.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(out, dpi=200, facecolor=SURFACE)
    plt.close(fig)
    wm = NOTES / SUBDIR / (out.stem + "_wm.png")
    wm.parent.mkdir(parents=True, exist_ok=True)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)], check=True)
    print(out, wm, sep="\n")


if __name__ == "__main__":
    main()
```
