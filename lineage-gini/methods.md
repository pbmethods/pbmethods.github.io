# Lineage inequality by sex from ancient DNA, by region, 8000 BP to present (AADR v66 + YFull), with per-person Ginis for mid-century and today (GSS, Natsal-3)

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-10.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/lineage-gini/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `ancient_lineage_data.py`

```text
Lineage inequality by sex, region and time, from ancient DNA (AADR v66.p1 + YFull dated trees).

Run:  uv run --with pandas,numpy python notebooks/fertility/ancient_lineage_data.py [--depth 3000]
Writes notebooks/fertility/ancient_lineage.csv (region x time bin x sex: Gini median and 5-95% band, n sites,
effective number of lineages) and ancient_lineage_samples.csv (the individuals used).

What it measures. Not a Gini of how many children each person had (ancient DNA cannot see that), but how
unequally *lineages* spread: among men sampled in a region and period, how concentrated their Y-chromosome
lineages are, and the same for mtDNA (maternal lineages, carried by men and women alike). Patrilineal clans
that grow or die out as whole units, and migrations that replace a population, both raise this number
without any one man having many children (Zeng, Aw & Feldman 2018; Guyon et al. 2023), so it is "lineage
inequality", an upper-level shadow of reproductive inequality, and the male-female gap is the interesting part.

Data.
- Allen Ancient DNA Resource v66.p1 (Mallick et al. 2024, Harvard Dataverse doi:10.7910/DVN/FFIDCW),
  1240K annotation file: one row per individual with date (mean calibrated BP, years before 1950), locality,
  country, coordinates, molecular sex, Y haplogroup (terminal-SNP notation, auto-called against YFull) and
  mtDNA haplogroup (published or called at >2x).
- YFull YTree and MTree (current JSON, github.com/YFullTeam), which give each clade's age (TMRCA, years
  before present).

Method.
1. Keep ancient individuals (date > 0) whose ASSESSMENT is Pass, PROVISIONAL_PASS or MERGE_PASS; one row per
   Master ID (first listed representation). Y lineages from molecular males, mtDNA lineages from everyone.
2. Map each haplogroup call to its YFull node (Y: by node id, else by any SNP the node lists; mt: longest
   prefix that is a node). Clades without a YFull age (mostly deep mtDNA nodes such as U5 or M7) get the
   midpoint between the oldest dated clade below them and the nearest dated clade above them.
3. Regions from country (Russia split at 60 E: west to Europe, east to Central Asia & Siberia).
   Time bins of 1,000 years (centred on 500, 1500, ... BP).
4. Same-age lineages for both sexes. For a bin centred at t BP, a person's lineage is the clade that existed
   at T = t + DEPTH years BP (default DEPTH = 3,000): the highest ancestor of their terminal clade whose TMRCA
   is <= T. People whose call is too coarse to reach T (terminal TMRCA > T) are dropped for that bin. Using
   one T per bin for Y and mt makes the two sexes comparable: both ask "how unequally did the lineages alive
   3,000 years earlier contribute to this period's people?"
5. Sampling one cemetery heavily inflates concentration (relatives share lineages), so each draw takes ONE
   random resolved person from each of N_SITES = 20 distinct localities. A cell needs >= 20 localities for
   both Y and mt.
6. Gini over those 20 people's lineages with a fixed denominator: lineage counts padded with zeros to 20
   slots (as if each of 20 founders could have left descendants). 0 = all 20 in different lineages, 0.95 =
   all in one. 500 draws per cell; the CSV gives the mean and 5th-95th percentiles (spread over draws of
   sites, not a full sampling-error interval).
7. Also reported: effective number of lineages 1 / sum(p^2) over the cell's resolved, one-per-site people
   (the analog of Karmin et al.'s effective population size ratio).

8. Bar-chart version (ancient_lineage_window.csv): the same Gini for one window per region, 2000-1000 BCE
   (3950-2950 BP), with lineages cut at clades alive at 3450 + DEPTH BP. Computed directly on the window's
   people rather than by averaging the 1,000-year bins, which straddle it.

Present-day people (date 0) are excluded: AADR has 1,545 with a Y call but only 79 with an mtDNA call.
```

### `ancient_pedigree_data.py`

```text
Per-person inequality in number of children among parents, from ancient DNA family trees (AADR v66.p1).

Run:  uv run --with pandas,numpy python notebooks/fertility/ancient_pedigree_data.py
Writes notebooks/fertility/ancient_pedigree.csv (one row per site x sex).

Data. AADR v66.p1 1240K annotation file, column "Family relations": each individual's genetically detected
1st-3rd degree relatives, with directed labels for parent-child pairs ("father-son:A:B" = A is B's father;
"son-mother:A:B" = A is B's son). Pairs marked "orderUnknown" and unlabelled 1st-degree pairs are not used.

Method.
1. Keep ancient individuals passing AADR quality assessment (Pass, PROVISIONAL_PASS, MERGE_PASS).
2. From directed parent-child labels, count each parent's sampled children.
3. A site (locality) enters if it has >= 10 sampled fathers AND >= 10 sampled mothers.
4. For each site and sex: Gini of the number of sampled children among sampled parents (people with >= 1
   sampled child), mean children per parent, and share of parents with 3+ sampled children. Bootstrap over
   parents (1,000 reps) for a 90% interval.

What it can and cannot say. Only sampled children count, and many were never dug up or sequenced, so counts
are low and the inequality is among parents only: people with no sampled child are left out entirely, since
an absent child cannot be told apart from an unsampled one. Female exogamy (daughters marrying out and being
buried elsewhere) removes grandchildren through daughters but not children, so it hits mothers' and fathers'
counts alike. A man with children by several women shows up as a high count for him and normal counts for
each mother: that asymmetry is the polygyny signal.
```

### `modern_children_gini_data.py`

```text
Per-person Gini of number of children, by sex: mid-century parents vs today (US GSS, UK Natsal-3).

Run:  uv run --with pandas,numpy,pyreadstat python notebooks/fertility/modern_children_gini_data.py
Writes notebooks/fertility/modern_children_gini.csv (one row per country x cohort x sex x population).

Data.
- US: General Social Survey 1972-2024 cumulative file (gss7224_r2.dta). CHILDS = children ever born
  (top-coded at 8, "eight or more"), weight WTSSPS. Mid-century parents: born 1925-1934, observed at ages
  45-79 (the same cohorts as the "who reproduces" chart). Today: born 1965-1979, observed at 45-59.
- UK: Natsal-3, 2010-12 (UK Data Service SN 7799). NOCHALL = number of natural children (excl. stillbirths),
  weight TOTAL_WT. Natsal-3 covers ages 16-74, so its oldest cohort is born 1936-1945 (ages 65-74, parents
  of the 1960s); "today" is born 1956-1965 (ages 45-54).

Method. Weighted Gini of the number of children among everyone in the cohort (childless people count as 0),
and also among parents only (>= 1 child), the population the ancient family-tree figures use. 95% intervals
from 500 bootstrap resamples of respondents (weights carried along). Men under-report children they
fathered, so male figures may be slightly too high (missed children make fathers look childless).
```

### `ancient_lineage_chart.py`

```text
Chart: lineage inequality by sex from ancient DNA (by region, over time), plus per-person Ginis of children today.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/fertility/ancient_lineage_chart.py
Data: ancient_lineage.csv (ancient_lineage_data.py), modern_children_gini.csv (modern_children_gini_data.py),
      ancient_pedigree.csv (ancient_pedigree_data.py, footnote only). Those scripts' docstrings are the method:
  A. Lineage Gini by region and 1,000-year bin, from AADR v66.p1 ancient genomes. Y-chromosome lineages for men,
     mtDNA lineages for women (maternal lines, carried by both sexes), both cut at the clades (YFull dated trees)
     that existed 3,000 years before the bin. Each draw takes one person from each of 20 different sites; Gini
     over their lineages, padded to 20 slots. Line = mean over 500 draws, band = 5th-95th percentile.
     Only bins with 20+ sites for both sexes are plotted; regions shown have >= 2 such bins.
  B. Per-person Gini of number of children (childless included) for people 45+: US GSS (born 1925-34 vs
     1965-79) and UK Natsal-3 (born 1936-45 vs 1956-65). A different measure from A: compare sexes and eras
     within each panel, not levels across panels.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/.
```

### `ancient_lineage_bars_chart.py`

```text
Chart (bar version): men's vs women's Gini, 2000-1000 BCE by region (lineages, ancient DNA) next to mid-century
and today (children per person, US and UK).

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/fertility/ancient_lineage_bars_chart.py
Data: ancient_lineage_window.csv (ancient_lineage_data.py) and modern_children_gini.csv
      (modern_children_gini_data.py). Those scripts' docstrings are the method:
  - Ancient bars: lineage Gini for all AADR v66.p1 individuals dated 2000-1000 BCE in each region. Y-chromosome
    lineages for men, mtDNA lineages for women, both cut at the YFull clades alive at 3450 + 3,000 BP. Each of
    500 draws takes one person from each of 20 different sites; bar = mean, whisker = 5th-95th percentile.
    Regions shown have 20+ such sites for both sexes.
  - Modern bars: per-person Gini of number of children (childless included) for people 45+. US GSS, born
    1925-34 (mid-century parents) and 1965-79 (today); UK Natsal-3, born 1936-45 and 1956-65. Whisker = 95%
    bootstrap interval.
  The two halves are different measures: compare men with women within a bar pair, not heights across halves.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/.
```

## Results

### `ancient_lineage.csv`

| region | bin_mid | sex | n_people | n_sites | gini | lo | hi | eff_lineages | top_lineage | top_share | depth |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Africa | 500.000 | Men (Y) | 7 | 4 |  |  |  |  |  |  | 3000 |
| Africa | 3500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| Africa | 6500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| Africa | 10500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| Americas | 500.000 | Men (Y) | 20 | 15 |  |  |  |  |  |  | 3000 |
| Americas | 3500.000 | Men (Y) | 2 | 2 |  |  |  |  |  |  | 3000 |
| Americas | 6500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| Americas | 9500.000 | Men (Y) | 2 | 2 |  |  |  |  |  |  | 3000 |
| Central Asia & Siberia | 500.000 | Men (Y) | 10 | 6 |  |  |  |  |  |  | 3000 |
| Central Asia & Siberia | 3500.000 | Men (Y) | 84 | 28 | 0.891 | 0.845 | 0.935 | 1.750 | R-M417 | 0.750 | 3000 |
| Central Asia & Siberia | 6500.000 | Men (Y) | 7 | 5 |  |  |  |  |  |  | 3000 |
| Central Asia & Siberia | 9500.000 | Men (Y) | 1 | 1 |  |  |  |  |  |  | 3000 |
| Central Asia & Siberia | 18500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| Central Asia & Siberia | 44500.000 | Men (Y) | 1 | 1 |  |  |  |  |  |  | 3000 |
| Central Asia & Siberia | 98500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| East Asia | 500.000 | Men (Y) | 30 | 22 | 0.533 | 0.460 | 0.620 | 7.806 | C-Y4464 | 0.273 | 3000 |
| East Asia | 3500.000 | Men (Y) | 38 | 27 | 0.791 | 0.735 | 0.835 | 4.365 | Q-BZ180 | 0.333 | 3000 |
| East Asia | 6500.000 | Men (Y) | 6 | 1 |  |  |  |  |  |  | 3000 |
| East Asia | 9500.000 | Men (Y) | 1 | 1 |  |  |  |  |  |  | 3000 |
| East Asia | 12500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| East Asia | 33500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| Europe | 500.000 | Men (Y) | 260 | 95 | 0.252 | 0.095 | 0.415 | 34.579 | R-CTS11962 | 0.095 | 3000 |
| Europe | 3500.000 | Men (Y) | 329 | 168 | 0.769 | 0.645 | 0.865 | 4.330 | R-M269 | 0.435 | 3000 |
| Europe | 6500.000 | Men (Y) | 89 | 49 | 0.493 | 0.335 | 0.630 | 12.313 | I-L701 | 0.184 | 3000 |
| Europe | 9500.000 | Men (Y) | 6 | 5 |  |  |  |  |  |  | 3000 |
| Europe | 12500.000 | Men (Y) | 1 | 1 |  |  |  |  |  |  | 3000 |
| Europe | 15500.000 | Men (Y) | 2 | 2 |  |  |  |  |  |  | 3000 |
| Europe | 20500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| Europe | 26500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| Europe | 29500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| Europe | 32500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| Europe | 35500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| Europe | 39500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| Europe | 50500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| South Asia | 500.000 | Men (Y) | 3 | 1 |  |  |  |  |  |  | 3000 |
| South Asia | 3500.000 | Men (Y) | 1 | 1 |  |  |  |  |  |  | 3000 |
| Southeast Asia & Oceania | 1500.000 | Men (Y) | 5 | 3 |  |  |  |  |  |  | 3000 |
| Southeast Asia & Oceania | 4500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |
| West Asia | 1500.000 | Men (Y) | 29 | 13 |  |  |  |  |  |  | 3000 |
| West Asia | 4500.000 | Men (Y) | 18 | 9 |  |  |  |  |  |  | 3000 |
| West Asia | 7500.000 | Men (Y) | 6 | 4 |  |  |  |  |  |  | 3000 |
| West Asia | 10500.000 | Men (Y) | 5 | 3 |  |  |  |  |  |  | 3000 |
| West Asia | 13500.000 | Men (Y) | 1 | 1 |  |  |  |  |  |  | 3000 |
| West Asia | 26500.000 | Men (Y) | 0 | 0 |  |  |  |  |  |  | 3000 |

_Every 6th row of 260 shown; full file: [ancient_lineage.csv](ancient_lineage.csv)._

### `ancient_lineage_window.csv`

| region | window_bp | window | sex | n_people | n_sites | gini | lo | hi | eff_lineages | top_lineage | top_share | depth |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Africa | 3950-2950 | 2000-1000 BCE | Men (Y) | 1 | 1 |  |  |  |  |  |  | 3000 |
| Africa | 3950-2950 | 2000-1000 BCE | Women (mtDNA) | 0 | 0 |  |  |  |  |  |  | 3000 |
| Americas | 3950-2950 | 2000-1000 BCE | Men (Y) | 2 | 2 |  |  |  |  |  |  | 3000 |
| Americas | 3950-2950 | 2000-1000 BCE | Women (mtDNA) | 5 | 4 |  |  |  |  |  |  | 3000 |
| Central Asia & Siberia | 3950-2950 | 2000-1000 BCE | Men (Y) | 84 | 28 | 0.891 | 0.845 | 0.935 | 1.922 | R-M417 | 0.714 | 3000 |
| Central Asia & Siberia | 3950-2950 | 2000-1000 BCE | Women (mtDNA) | 168 | 50 | 0.321 | 0.180 | 0.515 | 23.585 | N1a1a1a1 | 0.080 | 3000 |
| East Asia | 3950-2950 | 2000-1000 BCE | Men (Y) | 39 | 28 | 0.797 | 0.755 | 0.840 | 4.455 | Q-BZ180 | 0.321 | 3000 |
| East Asia | 3950-2950 | 2000-1000 BCE | Women (mtDNA) | 37 | 32 | 0.463 | 0.335 | 0.600 | 10.039 | C4a1 | 0.250 | 3000 |
| Europe | 3950-2950 | 2000-1000 BCE | Men (Y) | 309 | 157 | 0.757 | 0.645 | 0.845 | 4.499 | R-M269 | 0.420 | 3000 |
| Europe | 3950-2950 | 2000-1000 BCE | Women (mtDNA) | 484 | 189 | 0.288 | 0.095 | 0.465 | 36.045 | T2b | 0.074 | 3000 |
| South Asia | 3950-2950 | 2000-1000 BCE | Men (Y) | 1 | 1 |  |  |  |  |  |  | 3000 |
| South Asia | 3950-2950 | 2000-1000 BCE | Women (mtDNA) | 4 | 4 |  |  |  |  |  |  | 3000 |
| Southeast Asia & Oceania | 3950-2950 | 2000-1000 BCE | Men (Y) | 1 | 1 |  |  |  |  |  |  | 3000 |
| Southeast Asia & Oceania | 3950-2950 | 2000-1000 BCE | Women (mtDNA) | 1 | 1 |  |  |  |  |  |  | 3000 |
| West Asia | 3950-2950 | 2000-1000 BCE | Men (Y) | 85 | 33 | 0.775 | 0.685 | 0.840 | 3.960 | R-M269 | 0.333 | 3000 |
| West Asia | 3950-2950 | 2000-1000 BCE | Women (mtDNA) | 127 | 35 | 0.260 | 0.095 | 0.445 | 24.020 | K1a4 | 0.086 | 3000 |

### `ancient_pedigree.csv`

| locality | country | group | date_bp | sex | n_parents | mean_kids | share_3plus | max_kids | gini | lo | hi |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mödling-An der Goldenen Stiege (Lower Austria, Mödling District) | Austria | Austria_Avar | 1225.000 | Men | 45 | 1.156 | 0.000 | 2 | 0.114 | 0.058 | 0.148 |
| Mödling-An der Goldenen Stiege (Lower Austria, Mödling District) | Austria | Austria_Avar | 1225.000 | Women | 21 | 1.190 | 0.048 | 3 | 0.141 | 0.043 | 0.217 |
| Rákóczifalva-Bagi-földek (Jász-Nagykun-Szolnok Coiunty, Szolnok) | Hungary | Hungary_LateAvar-oLowEastAsia | 1225.000 | Men | 68 | 1.265 | 0.074 | 5 | 0.187 | 0.107 | 0.250 |
| Rákóczifalva-Bagi-földek (Jász-Nagykun-Szolnok Coiunty, Szolnok) | Hungary | Hungary_LateAvar-oLowEastAsia | 1225.000 | Women | 49 | 1.163 | 0.020 | 3 | 0.122 | 0.069 | 0.169 |

### `modern_children_gini.csv`

| country | era | cohort | sex | population | n | mean_children | childless | gini | lo | hi |
|---|---|---|---|---|---|---|---|---|---|---|
| United States | mid-century | born 1925-34 | Men | everyone | 2240 | 3.026 | 0.105 | 0.354 | 0.341 | 0.366 |
| United States | mid-century | born 1925-34 | Men | parents only | 1957 | 3.380 | 0.105 | 0.278 | 0.268 | 0.287 |
| United States | mid-century | born 1925-34 | Women | everyone | 2963 | 3.210 | 0.084 | 0.349 | 0.339 | 0.360 |
| United States | mid-century | born 1925-34 | Women | parents only | 2655 | 3.504 | 0.084 | 0.290 | 0.281 | 0.298 |
| United States | today | born 1965-79 | Men | everyone | 1353 | 2.133 | 0.193 | 0.423 | 0.401 | 0.445 |
| United States | today | born 1965-79 | Men | parents only | 1028 | 2.644 | 0.193 | 0.285 | 0.267 | 0.302 |
| United States | today | born 1965-79 | Women | everyone | 1635 | 2.238 | 0.133 | 0.348 | 0.330 | 0.365 |
| United States | today | born 1965-79 | Women | parents only | 1357 | 2.580 | 0.133 | 0.248 | 0.236 | 0.259 |
| United Kingdom | mid-century | born 1936-45 | Men | everyone | 606 | 1.971 | 0.182 | 0.365 | 0.336 | 0.392 |
| United Kingdom | mid-century | born 1936-45 | Men | parents only | 475 | 2.411 | 0.182 | 0.223 | 0.205 | 0.240 |
| United Kingdom | mid-century | born 1936-45 | Women | everyone | 814 | 2.273 | 0.106 | 0.310 | 0.289 | 0.331 |
| United Kingdom | mid-century | born 1936-45 | Women | parents only | 716 | 2.543 | 0.106 | 0.229 | 0.213 | 0.244 |
| United Kingdom | today | born 1956-65 | Men | everyone | 767 | 1.777 | 0.273 | 0.454 | 0.425 | 0.484 |
| United Kingdom | today | born 1956-65 | Men | parents only | 522 | 2.443 | 0.273 | 0.249 | 0.224 | 0.270 |
| United Kingdom | today | born 1956-65 | Women | everyone | 1085 | 2.103 | 0.127 | 0.328 | 0.307 | 0.345 |
| United Kingdom | today | born 1956-65 | Women | parents only | 898 | 2.410 | 0.127 | 0.230 | 0.215 | 0.242 |

## Notes and caveats

# Caveats

**Lineage inequality is not reproductive inequality.** Panel A measures how concentrated paternal (Y) and
maternal (mtDNA) lines are among people buried in each period. Three things raise it without any one man
fathering many children: patrilineal clans that grow or die out as whole units (Zeng, Aw & Feldman 2018),
migrations that replace a population's men (the Steppe-era turnover in Europe), and founder effects in small
groups. The sex gap is the robust part: whatever pushed men's lines together hit women's lines much less.

**Depth of the lineage cut.** Both sexes are cut at clades alive 3,000 years before each bin, using YFull's
dated Y and mtDNA trees, so men and women are compared on equal terms. The Bronze Age gap (men 0.75-0.9,
women 0.25-0.45) holds at cuts of 2,000, 3,000, 4,000 and 5,000 years. The most recent European bins do not:
at a 5,000-year cut, medieval men's lines look concentrated again (0.69-0.71), because they still descend from
the Bronze Age bottleneck; at 2,000 years they look nearly as even as women's (0.10-0.18).

**Resolution.** People whose haplogroup call is too coarse to reach the cut are dropped for that bin: 54% of
Y calls and 54% of mtDNA calls resolve at the 3,000-year cut. Coarse calls come from low coverage, which is
not obviously related to lineage. Some deep mtDNA clades have no YFull age; they get the midpoint between
the dated clades above and below them.

**Sampling.** Cemeteries hold relatives, so each draw takes one person per site, and a cell needs 20 sites.
The band is the spread over draws of sites, not a full sampling-error interval; with only 20-30 sites in a
cell it is narrow by construction. Ancient DNA over-represents burials that were excavated and sequenced,
which in some periods means elites.

**Coverage.** Only Europe, West Asia, Central Asia & Siberia and East Asia have 20+ resolved sites per sex in
two or more 1,000-year bins. East Asia's AADR coverage (about 8% of the resource) gives four bins.

**Panel B is a different measure.** It is the Gini of children ever born among people 45+, childless included.
The levels are not comparable with panel A. Men under-report children they fathered, which slightly
inflates male childlessness and Gini. The UK's earliest cohort (born 1936-45) is a decade later than the
US one, because Natsal-3 stops at age 74.

**Ancient family trees.** AADR's directed parent-child labels give only two sites with 10+ sampled fathers and
mothers (Avar-period Mödling, Austria, and Rákóczifalva, Hungary, about 1225 BP). Among sampled parents the
Gini is 0.11-0.19, from about 1.2 sampled children each: most children were never sampled, so this mostly
measures sampling and is shown as a footnote only.

**Bar version (2000-1000 BCE).** The bars are computed directly on everyone dated in that window, with
lineages cut at clades alive at 3450 + 3,000 BP, rather than by averaging the 1,000-year bins (which straddle
it). The results match the 1550 BCE bin closely. The window's ratio of men's to women's Gini runs from 1.7
(East Asia, 0.80 vs 0.46) to 3.0 (West Asia, 0.78 vs 0.26). South Asia and the Americas have fewer than 20
resolved sites per sex in this window.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `ancient_lineage_data.py`

```python
"""Lineage inequality by sex, region and time, from ancient DNA (AADR v66.p1 + YFull dated trees).

Run:  uv run --with pandas,numpy python notebooks/fertility/ancient_lineage_data.py [--depth 3000]
Writes notebooks/fertility/ancient_lineage.csv (region x time bin x sex: Gini median and 5-95% band, n sites,
effective number of lineages) and ancient_lineage_samples.csv (the individuals used).

What it measures. Not a Gini of how many children each person had (ancient DNA cannot see that), but how
unequally *lineages* spread: among men sampled in a region and period, how concentrated their Y-chromosome
lineages are, and the same for mtDNA (maternal lineages, carried by men and women alike). Patrilineal clans
that grow or die out as whole units, and migrations that replace a population, both raise this number
without any one man having many children (Zeng, Aw & Feldman 2018; Guyon et al. 2023), so it is "lineage
inequality", an upper-level shadow of reproductive inequality, and the male-female gap is the interesting part.

Data.
- Allen Ancient DNA Resource v66.p1 (Mallick et al. 2024, Harvard Dataverse doi:10.7910/DVN/FFIDCW),
  1240K annotation file: one row per individual with date (mean calibrated BP, years before 1950), locality,
  country, coordinates, molecular sex, Y haplogroup (terminal-SNP notation, auto-called against YFull) and
  mtDNA haplogroup (published or called at >2x).
- YFull YTree and MTree (current JSON, github.com/YFullTeam), which give each clade's age (TMRCA, years
  before present).

Method.
1. Keep ancient individuals (date > 0) whose ASSESSMENT is Pass, PROVISIONAL_PASS or MERGE_PASS; one row per
   Master ID (first listed representation). Y lineages from molecular males, mtDNA lineages from everyone.
2. Map each haplogroup call to its YFull node (Y: by node id, else by any SNP the node lists; mt: longest
   prefix that is a node). Clades without a YFull age (mostly deep mtDNA nodes such as U5 or M7) get the
   midpoint between the oldest dated clade below them and the nearest dated clade above them.
3. Regions from country (Russia split at 60 E: west to Europe, east to Central Asia & Siberia).
   Time bins of 1,000 years (centred on 500, 1500, ... BP).
4. Same-age lineages for both sexes. For a bin centred at t BP, a person's lineage is the clade that existed
   at T = t + DEPTH years BP (default DEPTH = 3,000): the highest ancestor of their terminal clade whose TMRCA
   is <= T. People whose call is too coarse to reach T (terminal TMRCA > T) are dropped for that bin. Using
   one T per bin for Y and mt makes the two sexes comparable: both ask "how unequally did the lineages alive
   3,000 years earlier contribute to this period's people?"
5. Sampling one cemetery heavily inflates concentration (relatives share lineages), so each draw takes ONE
   random resolved person from each of N_SITES = 20 distinct localities. A cell needs >= 20 localities for
   both Y and mt.
6. Gini over those 20 people's lineages with a fixed denominator: lineage counts padded with zeros to 20
   slots (as if each of 20 founders could have left descendants). 0 = all 20 in different lineages, 0.95 =
   all in one. 500 draws per cell; the CSV gives the mean and 5th-95th percentiles (spread over draws of
   sites, not a full sampling-error interval).
7. Also reported: effective number of lineages 1 / sum(p^2) over the cell's resolved, one-per-site people
   (the analog of Karmin et al.'s effective population size ratio).

8. Bar-chart version (ancient_lineage_window.csv): the same Gini for one window per region, 2000-1000 BCE
   (3950-2950 BP), with lineages cut at clades alive at 3450 + DEPTH BP. Computed directly on the window's
   people rather than by averaging the 1,000-year bins, which straddle it.

Present-day people (date 0) are excluded: AADR has 1,545 with a Y call but only 79 with an mtDNA call.
"""
import argparse
import json
import re
from pathlib import Path

import numpy as np
import pandas as pd

ROOT = Path(__file__).resolve().parents[2]
DATA = ROOT / "notebooks/us_public_data"
OUT = Path(__file__).resolve().parent
ANNO = DATA / "aadr/v66.p1_1240K.aadr.PUB.anno"
YTREE = DATA / "yfull/ytree_current.json"
MTREE = DATA / "yfull/mtree_current.json"

N_SITES = 20
N_DRAWS = 500
BIN = 1000
WINDOW = (2950, 3950)  # BP, i.e. 2000-1000 BCE, for the bar-chart version
SEED = 20261210

REGION = {
    "Europe": "Hungary United Kingdom Austria Italy Germany Spain Denmark France Poland Czechia Belgium Ukraine "
              "Sweden Croatia Serbia Romania Greece Bulgaria Netherlands Portugal Norway Slovakia Ireland Estonia "
              "Moldova Switzerland Latvia Iceland Slovenia Lithuania Albania Montenegro North_Macedonia "
              "Faroe_Islands Channel_Islands Finland Crimea Luxembourg Malta Gibraltar Bosnia-Herzegovina "
              "Canary_Islands",
    "West Asia": "Turkey Armenia Iran Israel Jordan Lebanon Yemen Georgia Syria Iraq Azerbaijan Bahrain Cyprus",
    "Central Asia & Siberia": "Kazakhstan Turkmenistan Uzbekistan Kyrgyzstan Tajikistan Afghanistan",
    "South Asia": "Pakistan India Nepal",
    "East Asia": "China Mongolia Taiwan Japan Republic_of_Korea",
    "Southeast Asia & Oceania": "Thailand Vietnam Indonesia Malaysia Laos Cambodia Philippines Guam Vanuatu "
                                "Papua_New_Guinea Palau Federated_States_of_Micronesia Tonga French_Polynesia "
                                "Solomon_Islands Australia",
    "Africa": "Kenya Tunisia Sudan Tanzania South_Africa Morocco Malawi Cameroon Algeria Democratic_Republic_of_the_Congo "
              "Ethiopia Botswana Egypt Zambia Uganda Saint_Helena",
    "Americas": "Argentina USA Mexico Dominican_Republic Peru Cuba Brazil Bahamas Puerto_Rico Greenland Belize Bolivia "
                "Colombia Chile Canada Panama Saint_Lucia Venezuela Honduras Curacao Guadeloupe Sint_Maarten Haiti "
                "Uruguay Paraguay",
}
C2R = {c.replace("_", " "): r for r, cs in REGION.items() for c in cs.split()}


def load_tree(path):
    """id -> (tmrca or None, parent id); plus SNP name -> node id."""
    nodes, snp = {}, {}

    def walk(n, parent):
        t = n.get("tmrca")
        nodes[n["id"]] = (t if isinstance(t, (int, float)) else None, parent)
        for s in re.split(r"[,/ ]+", n.get("snps", "") or ""):
            if s:
                snp.setdefault(s, n["id"])
        for c in n.get("children", []):
            walk(c, n["id"])

    root = json.load(open(path))
    walk(root, None)

    # Some (mostly deep mtDNA) clades have no age. Impute it as the midpoint between the oldest dated clade
    # below it and the nearest dated clade above it, so lineage walks do not stop early at an undated node
    # (which would split lineages and understate concentration).
    def lower(n):  # max dated tmrca among descendants (or self)
        vals = [lower(c) for c in n.get("children", [])]
        own = nodes[n["id"]][0]
        best = max([v for v in vals if v is not None] + ([own] if own is not None else []), default=None)
        n["_lo"] = best
        return best

    def fill(n, above):
        t, parent = nodes[n["id"]]
        if t is None and n["_lo"] is not None:
            hi = above if above is not None else n["_lo"] * 1.5
            nodes[n["id"]] = ((n["_lo"] + hi) / 2, parent)
        for c in n.get("children", []):
            fill(c, nodes[n["id"]][0] if nodes[n["id"]][0] is not None else above)

    lower(root)
    fill(root, None)
    return nodes, snp


def y_node(call, nodes, snp):
    if not isinstance(call, str) or "-" not in call or call.startswith("n/a"):
        return None
    h = call.split(",")[0].strip().split(" ")[0]
    return h if h in nodes else snp.get(h.split("-", 1)[1])


def mt_node(call, nodes):
    if not isinstance(call, str) or call in ("..", "n/a (<2x)"):
        return None
    h = call.strip().split(" ")[0]
    while h:
        if h in nodes:
            return h
        h = h[:-1]
    return None


def lineage_at(node, T, nodes):
    """Highest ancestor of node with TMRCA <= T, or None if node itself is older than T (call too coarse)."""
    t, parent = nodes[node]
    if t is None or t > T:
        return None
    while parent is not None:
        pt, pp = nodes[parent]
        if pt is None or pt > T:
            break
        node, parent = parent, pp
    return node


def padded_gini(labels, n):
    counts = np.sort(np.r_[pd.Series(labels).value_counts().to_numpy(), np.zeros(n - len(set(labels)))])
    cum = np.cumsum(counts)
    return (n + 1 - 2 * (cum / cum[-1]).sum()) / n


def load_people():
    a = pd.read_csv(ANNO, sep="\t", dtype=str, encoding="utf-8", encoding_errors="replace")
    a.columns = [f"c{i + 1}" for i in range(a.shape[1])]
    a = a.rename(columns={"c3": "master_id", "c11": "date", "c16": "locality", "c17": "country", "c31": "sex",
                          "c32": "relatives", "c35": "y_call", "c39": "mt_call", "c48": "assessment"})
    a["date"] = pd.to_numeric(a["date"], errors="coerce")
    a = a[(a.date > 0) & a.assessment.isin(["Pass", "PROVISIONAL_PASS", "MERGE_PASS"])]
    a = a.drop_duplicates("master_id")
    lon = pd.to_numeric(a.c19, errors="coerce")
    a["region"] = a.country.map(C2R)
    a.loc[(a.country == "Russia") & (lon < 60), "region"] = "Europe"
    a.loc[(a.country == "Russia") & (lon >= 60), "region"] = "Central Asia & Siberia"
    a["bin_mid"] = (a.date // BIN) * BIN + BIN / 2
    a["sex"] = a.sex.str[0]
    return a[["master_id", "date", "bin_mid", "region", "country", "locality", "sex", "relatives", "y_call",
              "mt_call"]].dropna(subset=["region"])


def cell(g, col, rng):
    """Gini over N_SITES one-per-site draws for one region x period x sex."""
    h = g.dropna(subset=[col])
    sites = h.groupby("locality")[col].apply(list)
    row = dict(n_people=len(h), n_sites=len(sites))
    if len(sites) >= N_SITES:
        site_lists = sites.to_list()
        ginis = []
        for _ in range(N_DRAWS):
            pick = rng.choice(len(site_lists), N_SITES, replace=False)
            ginis.append(padded_gini([site_lists[i][rng.integers(len(site_lists[i]))] for i in pick], N_SITES))
        one_per_site = [l[rng.integers(len(l))] for l in site_lists]
        q = pd.Series(one_per_site).value_counts(normalize=True)
        row.update(gini=np.mean(ginis), lo=np.percentile(ginis, 5), hi=np.percentile(ginis, 95),
                   eff_lineages=1 / (q ** 2).sum(), top_lineage=q.index[0], top_share=q.iloc[0])
    return row


def window(p, Y, M, depth, rng):
    """One cell per region for the whole WINDOW (BP), lineages cut at its midpoint + depth."""
    lo, hi = WINDOW
    w = p[(p.date > lo) & (p.date <= hi)].copy()
    T = (lo + hi) / 2 + depth
    w["y_lin"] = [lineage_at(n, T, Y) if n else None for n in w.y_node]
    w["mt_lin"] = [lineage_at(n, T, M) if n else None for n in w.mt_node]
    rows = []
    for reg, g in w.groupby("region"):
        for sex, col in (("Men (Y)", "y_lin"), ("Women (mtDNA)", "mt_lin")):
            rows.append(dict(region=reg, window_bp=f"{hi}-{lo}", window=f"{hi - 1950}-{lo - 1950} BCE",
                             sex=sex, **cell(g, col, rng)))
    out = pd.DataFrame(rows)
    out["depth"] = depth
    out.to_csv(OUT / "ancient_lineage_window.csv", index=False)
    ok = out.dropna(subset=["gini"]).pivot_table(index="region", columns="sex", values=["gini", "n_sites"])
    print(f"\nWindow {hi - 1950}-{lo - 1950} BCE:")
    print(ok.round(2).to_string())


def main(depth):
    Y, ysnp = load_tree(YTREE)
    M, _ = load_tree(MTREE)
    p = load_people()
    p["y_node"] = [y_node(c, Y, ysnp) if s == "M" else None for c, s in zip(p.y_call, p.sex)]
    p["mt_node"] = [mt_node(c, M) for c in p.mt_call]
    T = p.bin_mid + depth
    p["y_lin"] = [lineage_at(n, t, Y) if n else None for n, t in zip(p.y_node, T)]
    p["mt_lin"] = [lineage_at(n, t, M) if n else None for n, t in zip(p.mt_node, T)]
    print(f"{len(p)} ancient people; Y called {p.y_node.notna().sum()}, resolved at depth {p.y_lin.notna().sum()}; "
          f"mt called {p.mt_node.notna().sum()}, resolved {p.mt_lin.notna().sum()}")

    rng = np.random.default_rng(SEED)
    rows = []
    for (reg, mid), g in p.groupby(["region", "bin_mid"]):
        for sex, col in (("Men (Y)", "y_lin"), ("Women (mtDNA)", "mt_lin")):
            rows.append(dict(region=reg, bin_mid=mid, sex=sex, **cell(g, col, rng)))
    out = pd.DataFrame(rows)
    out["depth"] = depth
    out.to_csv(OUT / "ancient_lineage.csv", index=False)
    p.to_csv(OUT / "ancient_lineage_samples.csv", index=False)
    ok = out.dropna(subset=["gini"]).pivot_table(index=["region", "bin_mid"], columns="sex", values="gini")
    print(ok.dropna().round(2).to_string())
    window(p, Y, M, depth, rng)
    return out


if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--depth", type=int, default=3000)
    main(ap.parse_args().depth)
```

### `ancient_pedigree_data.py`

```python
"""Per-person inequality in number of children among parents, from ancient DNA family trees (AADR v66.p1).

Run:  uv run --with pandas,numpy python notebooks/fertility/ancient_pedigree_data.py
Writes notebooks/fertility/ancient_pedigree.csv (one row per site x sex).

Data. AADR v66.p1 1240K annotation file, column "Family relations": each individual's genetically detected
1st-3rd degree relatives, with directed labels for parent-child pairs ("father-son:A:B" = A is B's father;
"son-mother:A:B" = A is B's son). Pairs marked "orderUnknown" and unlabelled 1st-degree pairs are not used.

Method.
1. Keep ancient individuals passing AADR quality assessment (Pass, PROVISIONAL_PASS, MERGE_PASS).
2. From directed parent-child labels, count each parent's sampled children.
3. A site (locality) enters if it has >= 10 sampled fathers AND >= 10 sampled mothers.
4. For each site and sex: Gini of the number of sampled children among sampled parents (people with >= 1
   sampled child), mean children per parent, and share of parents with 3+ sampled children. Bootstrap over
   parents (1,000 reps) for a 90% interval.

What it can and cannot say. Only sampled children count, and many were never dug up or sequenced, so counts
are low and the inequality is among parents only: people with no sampled child are left out entirely, since
an absent child cannot be told apart from an unsampled one. Female exogamy (daughters marrying out and being
buried elsewhere) removes grandchildren through daughters but not children, so it hits mothers' and fathers'
counts alike. A man with children by several women shows up as a high count for him and normal counts for
each mother: that asymmetry is the polygyny signal.
"""
import re
from pathlib import Path

import numpy as np
import pandas as pd

ROOT = Path(__file__).resolve().parents[2]
ANNO = ROOT / "notebooks/us_public_data/aadr/v66.p1_1240K.aadr.PUB.anno"
OUT = Path(__file__).resolve().parent
MIN_PARENTS = 10
SEED = 20261210

PARENT_FIRST = {"father-son", "father-daughter", "mother-son", "mother-daughter"}
CHILD_FIRST = {"son-father", "daughter-father", "son-mother", "daughter-mother"}


def gini(x):
    x = np.sort(np.asarray(x, float))
    n = len(x)
    cum = np.cumsum(x)
    return (n + 1 - 2 * (cum / cum[-1]).sum()) / n


def main():
    a = pd.read_csv(ANNO, sep="\t", dtype=str, encoding="utf-8", encoding_errors="replace")
    a.columns = [f"c{i + 1}" for i in range(a.shape[1])]
    a = a[a.c48.isin(["Pass", "PROVISIONAL_PASS", "MERGE_PASS"])].drop_duplicates("c3")
    a["date"] = pd.to_numeric(a.c11, errors="coerce")
    info = a.set_index("c3")[["c16", "c17", "c15", "date", "c31"]]
    info.columns = ["locality", "country", "group", "date", "sex"]

    pairs = set()
    for rel in a.c32.dropna():
        for e in rel.split(","):
            m = re.match(r"1\.0d\s+([A-Za-z-]+):([^:]+):([^:]+)$", e.strip())
            if not m:
                continue
            lab, x, y = m.group(1).lower(), m.group(2), m.group(3)
            if lab in PARENT_FIRST:
                pairs.add((x, y, lab.split("-")[0]))
            elif lab in CHILD_FIRST:
                pairs.add((y, x, lab.split("-")[1]))
    pr = pd.DataFrame(sorted(pairs), columns=["parent", "child", "role"])
    pr = pr[pr.parent.isin(info.index)]
    counts = pr.groupby(["parent", "role"]).child.nunique().reset_index(name="kids")
    counts = counts.join(info, on="parent")

    rng = np.random.default_rng(SEED)
    rows = []
    for loc, g in counts.groupby("locality"):
        f, m = g[g.role == "father"], g[g.role == "mother"]
        if len(f) < MIN_PARENTS or len(m) < MIN_PARENTS:
            continue
        for sex, h in (("Men", f), ("Women", m)):
            k = h.kids.to_numpy()
            boots = [gini(rng.choice(k, len(k))) for _ in range(1000)]
            rows.append(dict(locality=loc, country=h.country.iloc[0], group=h.group.mode().iloc[0],
                             date_bp=h.date.median(), sex=sex, n_parents=len(k), mean_kids=k.mean(),
                             share_3plus=(k >= 3).mean(), max_kids=k.max(), gini=gini(k),
                             lo=np.percentile(boots, 5), hi=np.percentile(boots, 95)))
    out = pd.DataFrame(rows).sort_values(["date_bp", "locality", "sex"], ascending=[False, True, True])
    out.to_csv(OUT / "ancient_pedigree.csv", index=False)
    print(f"{len(pr)} directed parent-child pairs; {out.locality.nunique()} sites with >= {MIN_PARENTS} of each")
    print(out.round(2).to_string(index=False))


if __name__ == "__main__":
    main()
```

### `modern_children_gini_data.py`

```python
"""Per-person Gini of number of children, by sex: mid-century parents vs today (US GSS, UK Natsal-3).

Run:  uv run --with pandas,numpy,pyreadstat python notebooks/fertility/modern_children_gini_data.py
Writes notebooks/fertility/modern_children_gini.csv (one row per country x cohort x sex x population).

Data.
- US: General Social Survey 1972-2024 cumulative file (gss7224_r2.dta). CHILDS = children ever born
  (top-coded at 8, "eight or more"), weight WTSSPS. Mid-century parents: born 1925-1934, observed at ages
  45-79 (the same cohorts as the "who reproduces" chart). Today: born 1965-1979, observed at 45-59.
- UK: Natsal-3, 2010-12 (UK Data Service SN 7799). NOCHALL = number of natural children (excl. stillbirths),
  weight TOTAL_WT. Natsal-3 covers ages 16-74, so its oldest cohort is born 1936-1945 (ages 65-74, parents
  of the 1960s); "today" is born 1956-1965 (ages 45-54).

Method. Weighted Gini of the number of children among everyone in the cohort (childless people count as 0),
and also among parents only (>= 1 child), the population the ancient family-tree figures use. 95% intervals
from 500 bootstrap resamples of respondents (weights carried along). Men under-report children they
fathered, so male figures may be slightly too high (missed children make fathers look childless).
"""
import glob
from pathlib import Path

import numpy as np
import pandas as pd
import pyreadstat

ROOT = Path(__file__).resolve().parents[2]
DATA = ROOT / "notebooks/us_public_data"
OUT = Path(__file__).resolve().parent
SEED = 20261210


def wgini(x, w):
    o = np.argsort(x)
    x, w = np.asarray(x, float)[o], np.asarray(w, float)[o]
    cw = np.cumsum(w) / w.sum()
    cx = np.cumsum(x * w) / (x * w).sum()
    # area under the Lorenz curve by trapezoids
    b = np.sum((cw - np.r_[0, cw[:-1]]) * (cx + np.r_[0, cx[:-1]]))
    return 1 - b


def gss():
    df, _ = pyreadstat.read_dta(DATA / "gss7224_r2.dta", usecols=["year", "age", "sex", "childs", "wtssps", "cohort"],
                               encoding="latin1", apply_value_formats=False)
    df = df.dropna(subset=["childs", "sex", "age", "cohort"])
    df = df[df.childs <= 8]
    df["w"] = df.wtssps.fillna(1.0)
    df["sex"] = df.sex.map({1: "Men", 2: "Women"})
    mid = df[df.cohort.between(1925, 1934) & df.age.between(45, 79)].assign(cohort_lab="born 1925-34")
    now = df[df.cohort.between(1965, 1979) & df.age.between(45, 59)].assign(cohort_lab="born 1965-79")
    return [("United States", "mid-century", mid), ("United States", "today", now)], "childs"


def natsal():
    f = glob.glob(str(DATA / "NATSAL/UKDA-7799-stata/stata/stata11/eul_natsal_2010_for_archive.dta"))[0]
    df, _ = pyreadstat.read_dta(f, usecols=["dage", "rsex", "nochall", "total_wt"],
                               encoding="latin1", apply_value_formats=False)
    df = df.rename(columns={"dage": "age", "nochall": "childs", "total_wt": "w"})
    df = df.dropna(subset=["childs", "age", "w"])
    df = df[(df.childs >= 0) & (df.childs < 30)]
    df["sex"] = df.rsex.map({1: "Men", 2: "Women"})
    mid = df[df.age.between(65, 74)].assign(cohort_lab="born 1936-45")
    now = df[df.age.between(45, 54)].assign(cohort_lab="born 1956-65")
    return [("United Kingdom", "mid-century", mid), ("United Kingdom", "today", now)], "childs"


def main():
    rng = np.random.default_rng(SEED)
    rows = []
    for groups, col in (gss(), natsal()):
        for country, era, d in groups:
            for sex, g in d.groupby("sex"):
                for pop, h in (("everyone", g), ("parents only", g[g[col] > 0])):
                    x, w = h[col].to_numpy(float), h.w.to_numpy(float)
                    boots = []
                    for _ in range(500):
                        i = rng.integers(0, len(x), len(x))
                        boots.append(wgini(x[i], w[i]))
                    rows.append(dict(country=country, era=era, cohort=h.cohort_lab.iloc[0], sex=sex, population=pop,
                                     n=len(x), mean_children=np.average(x, weights=w),
                                     childless=np.average(g[col] == 0, weights=g.w), gini=wgini(x, w),
                                     lo=np.percentile(boots, 2.5), hi=np.percentile(boots, 97.5)))
    out = pd.DataFrame(rows)
    out.to_csv(OUT / "modern_children_gini.csv", index=False)
    print(out.round(3).to_string(index=False))


if __name__ == "__main__":
    main()
```

### `ancient_lineage_chart.py`

```python
"""Chart: lineage inequality by sex from ancient DNA (by region, over time), plus per-person Ginis of children today.

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/fertility/ancient_lineage_chart.py
Data: ancient_lineage.csv (ancient_lineage_data.py), modern_children_gini.csv (modern_children_gini_data.py),
      ancient_pedigree.csv (ancient_pedigree_data.py, footnote only). Those scripts' docstrings are the method:
  A. Lineage Gini by region and 1,000-year bin, from AADR v66.p1 ancient genomes. Y-chromosome lineages for men,
     mtDNA lineages for women (maternal lines, carried by both sexes), both cut at the clades (YFull dated trees)
     that existed 3,000 years before the bin. Each draw takes one person from each of 20 different sites; Gini
     over their lineages, padded to 20 slots. Line = mean over 500 draws, band = 5th-95th percentile.
     Only bins with 20+ sites for both sexes are plotted; regions shown have >= 2 such bins.
  B. Per-person Gini of number of children (childless included) for people 45+: US GSS (born 1925-34 vs
     1965-79) and UK Natsal-3 (born 1936-45 vs 1956-65). A different measure from A: compare sexes and eras
     within each panel, not levels across panels.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
NAME = "ancient_lineage_gini"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED = pb.INK, pb.INK2, pb.MUTED
COL = {"Men (Y)": pb.RED, "Women (mtDNA)": pb.NAVY, "Men": pb.RED, "Women": pb.NAVY}
REGIONS = ["Europe", "West Asia", "Central Asia & Siberia", "East Asia"]


def year_label(y):
    y = int(round(y))
    return f"{-y:,} BCE" if y < 0 else ("1 CE" if y == 0 else f"{y:,} CE")


def main():
    lin = pd.read_csv(HERE / "ancient_lineage.csv").dropna(subset=["gini"])
    both = lin.groupby(["region", "bin_mid"]).sex.transform("nunique") == 2  # only bins with both sexes
    lin = lin[both].copy()
    lin["year"] = 1950 - lin.bin_mid
    mod = pd.read_csv(HERE / "modern_children_gini.csv")
    mod = mod[mod.population == "everyone"]

    fig = plt.figure(figsize=(13, 8.6))
    gs = fig.add_gridspec(2, 4, height_ratios=[1.35, 1], hspace=0.5, wspace=0.12,
                          left=0.055, right=0.985, top=0.76, bottom=0.12)
    xmin, xmax = -6200, 1950
    for i, reg in enumerate(REGIONS):
        ax = fig.add_subplot(gs[0, i])
        d = lin[lin.region == reg]
        for sex in ["Women (mtDNA)", "Men (Y)"]:
            s = d[d.sex == sex].sort_values("year")
            ax.fill_between(s.year, s.lo, s.hi, color=COL[sex], alpha=0.13, lw=0)
            ax.plot(s.year, s.gini, color=COL[sex], lw=2, marker="o", ms=5, mec=pb.SURFACE, mew=1.2, zorder=3)
        ax.set_xlim(xmin, xmax)
        ax.set_ylim(0, 1)
        ax.set_xticks([-6000, -4000, -2000, 0, 1500])
        ax.set_xticklabels(["6000\nBCE", "4000\nBCE", "2000\nBCE", "1 CE", "1500\nCE"], fontsize=9)
        if i:
            ax.set_yticklabels([])
        else:
            ax.set_ylabel("Lineage Gini", color=INK2)
        ax.set_title(f"{'A  ' if i == 0 else ''}{reg}", loc="left", fontweight="bold", fontsize=11.5)
        if reg == "Europe":
            ax.text(-5300, 0.66, "Men\n(Y lineages)", color=INK, fontsize=9.5, fontweight="bold", ha="center")
            ax.text(-3100, 0.10, "Women (mtDNA lineages)", color=INK, fontsize=9.5, fontweight="bold")
            ax.annotate("Steppe-era\nturnover", xy=(1950 - 4500, 0.84), xytext=(-4300, 0.95), fontsize=8.5,
                        color=INK2, ha="right", va="top",
                        arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))

    # Panel B: per-person Gini of children, people 45+
    ax = fig.add_subplot(gs[1, :2])
    rows = [("United States", "mid-century"), ("United States", "today"),
            ("United Kingdom", "mid-century"), ("United Kingdom", "today")]
    for j, (c, e) in enumerate(rows):
        r = mod[(mod.country == c) & (mod.era == e)]
        y = len(rows) - 1 - j
        m, w = r[r.sex == "Men"].iloc[0], r[r.sex == "Women"].iloc[0]
        ax.plot([w.gini, m.gini], [y, y], color=pb.MUTE, lw=2, zorder=1)
        for s in (w, m):
            ax.errorbar(s.gini, y, xerr=[[s.gini - s.lo], [s.hi - s.gini]], fmt="o", ms=8, color=COL[s.sex],
                        mec=pb.SURFACE, mew=1.5, elinewidth=1.2, capsize=0, zorder=3)
        ax.text(0.62, y, f"men {m.gini:.2f} · women {w.gini:.2f}\n"
                f"childless {m.childless:.0%} / {w.childless:.0%}", va="center", fontsize=8.5, color=INK2,
                linespacing=1.3, clip_on=False)
    ax.set_yticks(range(len(rows)))
    ax.set_yticklabels([f"{c.replace('United States', 'US').replace('United Kingdom', 'UK')}, "
                        f"{mod[(mod.country == c) & (mod.era == e)].cohort.iloc[0]}"
                        for c, e in reversed(rows)], fontsize=9.5)
    ax.set_xlim(0, 0.6)
    ax.set_xticks([0, 0.1, 0.2, 0.3, 0.4, 0.5])
    ax.set_ylim(-0.6, len(rows) - 0.4)
    ax.set_xlabel("Gini of number of children, everyone 45+ (childless count as 0)", color=INK2, fontsize=9.5)
    ax.grid(axis="y", visible=False)
    pos = ax.get_position()
    ax.set_position([0.15, pos.y0, 0.22, pos.height])
    ax.set_title("B  Per-person Gini of children: mid-century parents vs today", loc="left", fontweight="bold",
                 fontsize=11.5)

    # Right of panel B: how to read it
    tx = fig.add_subplot(gs[1, 2:])
    tx.axis("off")
    tx.text(0.02, 1.0, "How to read this", va="top", fontsize=10, fontweight="bold", color=INK,
            transform=tx.transAxes)
    tx.text(0.02, 0.88,
            "Panel A is lineage inequality, not a count of children. It asks how unequally the\n"
            "paternal and maternal lines that existed 3,000 years earlier are spread among people\n"
            "buried in each period: 0 = everyone from a different line, 0.95 = all from one.\n"
            "Clan structure (whole patrilines winning or dying out) and migrations that replace a\n"
            "population both push it up without any one man fathering many children.\n\n"
            "Panel B is the per-person measure, possible only where surveys count children.\n"
            "The two scales are not comparable: compare men vs women within each panel.\n\n"
            "Ancient family trees in AADR are too sparse for a per-person series: the two Avar\n"
            "cemeteries with 10+ sampled fathers and mothers give Ginis of 0.11-0.19 among\n"
            "parents, from about 1.2 sampled children each.",
            va="top", ha="left", fontsize=9, color=INK2, linespacing=1.45, transform=tx.transAxes)

    fig.text(0.055, 0.955, "Men's lineages bottlenecked in the Bronze Age; women's never did",
             fontsize=19, fontweight="bold", color=INK)
    fig.text(0.055, 0.872,
             "Lineage Gini from ancient DNA, by region: Y-chromosome lines (men) vs mtDNA lines (women), 1,000-year bins,\n"
             "one person from each of 20 different sites per draw. Band = 5th-95th percentile over 500 draws.",
             fontsize=10.5, color=INK2)
    h = [plt.Line2D([], [], color=pb.RED, marker="o", lw=2, label="Men (Y-chromosome lineages)"),
         plt.Line2D([], [], color=pb.NAVY, marker="o", lw=2, label="Women (mtDNA lineages)")]
    fig.legend(handles=h, loc="upper left", bbox_to_anchor=(0.05, 0.86), ncol=2, frameon=False, fontsize=9.5)
    fig.text(0.055, 0.03,
             "Sources: Allen Ancient DNA Resource v66.p1 (Mallick et al. 2024), 15,339 quality-passing ancient individuals; "
             "YFull YTree/MTree clade ages; General Social Survey 1972-2024; Natsal-3 (2010-12).\n"
             "Regions shown need 20+ sites with resolved lineages for both sexes in at least two bins. "
             "Africa, the Americas, South and Southeast Asia have too few. Lineages cut at clades alive 3,000 years before each bin.",
             fontsize=8, color=MUTED, linespacing=1.5)

    orig = NOTES / "Unwatermarked graphs" / f"{NAME}.png"
    wm = NOTES / f"{NAME}_wm.png"
    orig.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(orig, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(orig), str(wm)],
                   check=True)
    print(wm)


if __name__ == "__main__":
    main()
```

### `ancient_lineage_bars_chart.py`

```python
"""Chart (bar version): men's vs women's Gini, 2000-1000 BCE by region (lineages, ancient DNA) next to mid-century
and today (children per person, US and UK).

Run:  uv run --with matplotlib,pillow,fonttools,pandas python notebooks/fertility/ancient_lineage_bars_chart.py
Data: ancient_lineage_window.csv (ancient_lineage_data.py) and modern_children_gini.csv
      (modern_children_gini_data.py). Those scripts' docstrings are the method:
  - Ancient bars: lineage Gini for all AADR v66.p1 individuals dated 2000-1000 BCE in each region. Y-chromosome
    lineages for men, mtDNA lineages for women, both cut at the YFull clades alive at 3450 + 3,000 BP. Each of
    500 draws takes one person from each of 20 different sites; bar = mean, whisker = 5th-95th percentile.
    Regions shown have 20+ such sites for both sexes.
  - Modern bars: per-person Gini of number of children (childless included) for people 45+. US GSS, born
    1925-34 (mid-century parents) and 1965-79 (today); UK Natsal-3, born 1936-45 and 1956-65. Whisker = 95%
    bootstrap interval.
  The two halves are different measures: compare men with women within a bar pair, not heights across halves.
Writes the _wm copy to ~/Desktop/Recent Projects/Substack Notes/ and the original to Unwatermarked graphs/.
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import pandas as pd

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
NAME = "ancient_lineage_gini_bars"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED = pb.INK, pb.INK2, pb.MUTED
MEN, WOMEN = pb.RED, pb.NAVY
REGIONS = ["Europe", "West Asia", "Central Asia & Siberia", "East Asia"]


def main():
    anc = pd.read_csv(HERE / "ancient_lineage_window.csv").dropna(subset=["gini"])
    mod = pd.read_csv(HERE / "modern_children_gini.csv")
    mod = mod[mod.population == "everyone"]

    groups = []  # (label, men row, women row)
    for reg in REGIONS:
        d = anc[anc.region == reg]
        groups.append((reg.replace(" & ", " &\n"), d[d.sex == "Men (Y)"].iloc[0], d[d.sex == "Women (mtDNA)"].iloc[0]))
    for c, short in (("United States", "US"), ("United Kingdom", "UK")):
        for era, lab in (("mid-century", "mid-century"), ("today", "today")):
            d = mod[(mod.country == c) & (mod.era == era)]
            groups.append((f"{short} {lab}\n({d.cohort.iloc[0]})", d[d.sex == "Men"].iloc[0], d[d.sex == "Women"].iloc[0]))

    fig, ax = plt.subplots(figsize=(12, 7.4))
    fig.subplots_adjust(left=0.06, right=0.985, top=0.79, bottom=0.2)
    gap = 1.0  # extra space between the ancient and modern halves
    w = 0.36
    xs = []
    for i, (lab, m, f) in enumerate(groups):
        x = i + (gap if i >= len(REGIONS) else 0)
        xs.append(x)
        for r, dx, col in ((m, -w / 2 - 0.01, MEN), (f, w / 2 + 0.01, WOMEN)):
            ax.bar(x + dx, r.gini, width=w, color=col, zorder=2)
            ax.plot([x + dx] * 2, [r.lo, r.hi], color=INK2, lw=1, zorder=3)
            ax.text(x + dx, r.hi + 0.015, f"{r.gini:.2f}", ha="center", va="bottom", fontsize=9.5,
                    fontweight="bold", color=INK)
    ax.set_xticks(xs)
    ax.set_xticklabels([g[0] for g in groups], fontsize=9.5)
    ax.set_ylim(0, 1.22)
    ax.set_yticks([0, 0.2, 0.4, 0.6, 0.8, 1.0])
    ax.set_xlim(xs[0] - 0.6, xs[-1] + 0.6)
    ax.set_ylabel("Gini", color=INK2)
    ax.grid(axis="x", visible=False)

    # section headers and divider
    mid_div = (xs[len(REGIONS) - 1] + xs[len(REGIONS)]) / 2
    ax.axvline(mid_div, color=pb.MUTE, lw=1, zorder=1)
    ax.text(xs[0] - 0.45, 1.21, "A  2000-1000 BCE: lineage Gini from ancient DNA", fontsize=11.5,
            fontweight="bold", color=INK, va="top")
    ax.text(xs[0] - 0.45, 1.155, "How unequally the paternal (Y) and maternal (mtDNA)\nlines alive 3,000 years "
            "earlier are spread", fontsize=9, color=INK2, va="top", linespacing=1.35)
    ax.text(mid_div + 0.15, 1.21, "B  Children per person, people 45+", fontsize=11.5, fontweight="bold",
            color=INK, va="top")
    ax.text(mid_div + 0.15, 1.155, "Gini of number of children, childless count as 0\n(GSS for the US, Natsal-3 "
            "for the UK)", fontsize=9, color=INK2, va="top", linespacing=1.35)

    fig.text(0.06, 0.94, "In 2000-1000 BCE, men's lineages were 1.7-3x as unequal as women's",
             fontsize=19, fontweight="bold", color=INK)
    fig.text(0.06, 0.875,
             "Men's vs women's Gini: lineages in four regions, 2000-1000 BCE, and children per person in the US and UK.\n"
             "The halves are different measures: compare men with women within a pair, not bar heights across the line.",
             fontsize=10.5, color=INK2, linespacing=1.45)
    h = [plt.Rectangle((0, 0), 1, 1, color=MEN, label="Men (Y-chromosome lineages / own children)"),
         plt.Rectangle((0, 0), 1, 1, color=WOMEN, label="Women (mtDNA lineages / own children)")]
    fig.legend(handles=h, loc="upper left", bbox_to_anchor=(0.055, 0.83), ncol=2, frameon=False, fontsize=9.5)
    fig.text(0.06, 0.035,
             "Ancient: Allen Ancient DNA Resource v66.p1 (Mallick et al. 2024) with YFull YTree/MTree clade ages. Each of 500 "
             "draws takes one person from each of 20 different sites;\nbar = mean, whisker = 5th-95th percentile. Lineage "
             "inequality also rises when whole patrilineal clans win or die out, or when migrants replace a population, "
             "\nwithout any one man fathering many children. Modern: GSS 1972-2024, Natsal-3 (2010-12); whisker = 95% "
             "bootstrap interval. Men under-report children, so male figures may run slightly high.",
             fontsize=8, color=MUTED, linespacing=1.5)

    orig = NOTES / "Unwatermarked graphs" / f"{NAME}.png"
    wm = NOTES / f"{NAME}_wm.png"
    orig.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(orig, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(orig), str(wm)],
                   check=True)
    print(wm)


if __name__ == "__main__":
    main()
```
