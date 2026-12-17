# Did women's paid work add to US output? Wage bill by sex, a state-decade test of the 'net neutral' claim, and the degree shift, 1959-2024

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-17.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/women-work-gdp/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `build_women_work.py`

```text
Women's paid work and US output, 1959-2024: the data behind two charts.

Question (from a Substack commenter): did women entering the workforce add to GDP at all, or did it
lower men's productivity by as much as women added ("net neutral")? And a second cut: did women's move
into degrees and white-collar jobs add more per worker?

Data
----
* Decennial census microdata from IPUMS USA (extract usa_00006): 1960 5%, 1970 Form 1 state 1%
  (sample 197001 only; the other 1970 samples duplicate the population), 1980 5%, 1990 5%, 2000 5%.
  Income questions refer to the previous calendar year, so these points are dated 1959, 1969, ... 1999.
* American Community Survey 1-year PUMS 2005-2024 (no 2020: experimental weights). Income refers to the
  past 12 months; WAGP is put into survey-year dollars with ADJUST (2005-07) / ADJINC (2008+), and the
  point is dated at the survey year.
* All dollars are 2024 dollars, deflated with the CPI-U annual average (FRED CPIAUCSL) of the income year.
* FRED: nominal GDP (GDP), real GDP (GDPC1), and BEA wages and salaries (A576RC1), annual, to check that
  the survey wage bill lines up with the national accounts.

Definitions
-----------
* Earnings = wage and salary income (IPUMS INCWAGE, ACS WAGP). Self-employment income is left out because
  the 1960-1990 extract has no business income; it was a larger share of men's pay, so women's share of
  all labor income is a little overstated early on. INCWAGE is top-coded in the census years, which
  understates high (mostly male) earners slightly.
* Wage bill = sum over people aged 16+ of person weight x earnings. Workers = people 16+ with earnings > 0.
* Education (5 groups, harmonized): no high-school diploma; high school; some college or associate;
  bachelor's (census: 4 years of college); graduate (census: 5+ years of college).
* Occupation (3 groups): professional, managerial and technical (OCC1990 3-235; SOC 11-29); sales and
  office (OCC1990 243-389; SOC 41-43); everything else (service, farm, blue-collar, military).
* State panel: men's mean real earnings per male earner aged 25-64, women's employment rate (earners per
  woman 16+), and the wage bill by sex, by state, for income years 1959, 1969, 1979, 1989, 1999 (censuses)
  and 2009, 2019 (ACS survey years). Consecutive points form 306 state-decade changes.

Outputs (data/): national.csv (year x sex x education x occupation cells), state.csv, fred_annual.csv.
```

### `chart_women_gdp_claims.py`

```text
Did women's paid work add to US output, or did it lower men's productivity by as much ("net neutral")?

Run build_women_work.py first (writes data/national.csv, data/state.csv, data/fred_annual.csv).

Panel A, claim 1 ("women entering the workforce didn't increase GDP")
---------------------------------------------------------------------
Total wage and salary earnings of people aged 16+, by sex, in 2024 dollars (CPI-U), from the decennial census
(IPUMS USA; income years 1959-1999) and the ACS 1-year PUMS (2005-2024, no 2020). Pay is the market's
valuation of work: the claim requires employers to have paid women this much for output that did not exist.
Survey totals run at 93-102% of BEA wages and salaries (FRED A576RC1) in every year, so the survey captures
the national-accounts wage bill. Women's wages as a share of GDP use nominal GDP deflated the same way.

Panel B, claim 2 ("women's entry lowered men's productivity enough to cancel it out")
------------------------------------------------------------------------------------
A state-by-decade test. For each state and each decade (1959-69, 69-79, 79-89, 89-99, 99-2009, 2009-19;
306 changes):
* x = change in women's employment rate (women 16+ with any wage earnings / all women 16+), in points;
* y = change in log mean real wage earnings of male earners aged 25-64 (men's pay is the measured proxy
  for men's marginal product).
Both are shown net of decade averages (decade fixed effects), so national shocks such as the 1970s oil
shocks drop out and what's left is how states differed within a decade.

What "net neutral" requires: if the extra women's earnings in a state-decade, f_bill_t x (1 - r_{t-1}/r_t)
(the part due to the higher employment rate, holding women's pay per worker fixed), were cancelled out by
lost male output, men's pay would be lower by -ln(1 + added / men's wage bill). Regressing that required
shortfall on x (same decade fixed effects) gives the slope the claim needs: about -0.8% of men's pay per
point of women's employment rate. The observed slope is about +1.0% (95% CI +0.6 to +1.5; OLS, decade
fixed effects, SEs clustered by state). With state fixed effects too, or weighting by workers, it is
+1.2 to +1.5%.

Robustness: a single long difference 1969->2019 across 51 states gives -0.4% per point (95% CI -1.2 to +0.5,
weighted) or 0.0% (unweighted, CI -0.7 to +0.7), against a required -0.9%. So the long-run cross-section
alone is too noisy to rule out the claim; the decade panel does. Booming states may raise both men's pay
and women's employment, which biases the panel slope up; men losing jobs pushes women into work
(the added-worker effect), which biases it down. See CAVEATS.md.

Outputs: Substack Notes/women_work_gdp_claims_wm.png (and the unwatermarked copy).
```

### `chart_women_degrees.py`

```text
Did women's move into degrees and white-collar jobs add more to output?

Run build_women_work.py first (writes data/national.csv).

Data: wage and salary earnings of people aged 16+ in 2024 dollars, decennial census 1960-2000 (IPUMS USA,
income years 1959-1999) and ACS 1-year PUMS 2005-2024 (no 2020). Education is harmonized to five groups;
"college" = bachelor's or graduate degree (census: 4+ years of college). Occupation groups: professional,
managerial and technical (OCC1990 3-235; SOC 11-29), sales and office, and everything else.

Panel A: each group's share of all US wage and salary earnings: women with and without a degree, men with
and without a degree.

Panel B: a shift-share split of the growth in women's total real wage earnings, 1959 -> 2024 (an 8.4x rise,
2.13 log points), into four additive log pieces:
  ln W = ln(women 16+) + ln(share with earnings) + ln(mean pay per earner)
and mean pay = sum over education groups of (share of earners in group x mean pay in group), split into
* more degrees: ln( sum s_2024 * p_1959 / sum s_1959 * p_1959 ), the education mix change at 1959 pay;
* higher pay at each education level: the rest.
With 2024 pay as the weights instead, the degree piece is computed too and printed (index-number
sensitivity). The dollar figure ("adds about $X trillion a year") is women's 2024 wage bill minus what it
would be with the 1959 education mix at 2024 pay by education; the same is done for occupation and for men.

Key assumption: degree pay premiums measure extra output. Part of the premium is selection (more able
people get degrees) and signalling, so the dollar figures are upper bounds on what degrees *caused*; they
are a fair measure of the output that degree-holding women's jobs are paid for. See CAVEATS.md.

Outputs: Substack Notes/women_degrees_pay_wm.png (and the unwatermarked copy).
```

## Results

### `state.csv`

| year | state | f_workers | workers | f_bill | bill | f_pop | m_workers | m_mean_earn | m_n |
|---|---|---|---|---|---|---|---|---|---|
| 1959 | 1 | 395520.000 | 1056740.000 | 6667910118.485 | 31934970548.667 | 1093640.000 | 661220.000 | 44168.500 | 25266 |
| 1959 | 11 | 168220.000 | 364780.000 | 5519620938.818 | 14834797063.182 | 306120.000 | 196560.000 | 52927.357 | 7626 |
| 1959 | 20 | 270620.000 | 755280.000 | 5153416263.576 | 27277974369.818 | 753220.000 | 484660.000 | 54265.061 | 17762 |
| 1959 | 28 | 266280.000 | 662820.000 | 3503440313.667 | 15072383337.788 | 698940.000 | 396540.000 | 34630.829 | 14380 |
| 1959 | 36 | 2562080.000 | 6737920.000 | 69960491623.333 | 296764972078.727 | 6266860.000 | 4175840.000 | 60760.308 | 166773 |
| 1959 | 45 | 330220.000 | 835060.000 | 5377257931.030 | 22062338254.091 | 766180.000 | 504840.000 | 39529.390 | 18021 |
| 1959 | 54 | 174600.000 | 568040.000 | 3363819339.939 | 20732845606.152 | 638400.000 | 393440.000 | 49656.333 | 15756 |
| 1969 | 8 | 392200.000 | 970600.000 | 10656815583.417 | 44823292025.625 | 775300.000 | 578400.000 | 74974.378 | 3965 |
| 1969 | 17 | 1994300.000 | 4822300.000 | 62855919718.696 | 263366599931.418 | 4043500.000 | 2828000.000 | 84884.040 | 20774 |
| 1969 | 25 | 1132300.000 | 2607100.000 | 33442376698.569 | 130668983097.183 | 2154100.000 | 1474800.000 | 80942.846 | 10418 |
| 1969 | 33 | 145300.000 | 339000.000 | 3916124677.896 | 15110916226.738 | 264300.000 | 193700.000 | 71803.325 | 1337 |
| 1969 | 41 | 376600.000 | 909200.000 | 9606218901.931 | 41715713326.602 | 768200.000 | 532600.000 | 74169.296 | 3818 |
| 1969 | 50 | 75300.000 | 182000.000 | 1876416725.693 | 7785900130.986 | 154600.000 | 106700.000 | 69236.090 | 740 |
| 1979 | 4 | 548680.000 | 1257680.000 | 16249547889.783 | 59418992230.858 | 1045160.000 | 709000.000 | 74673.429 | 24829 |
| 1979 | 13 | 1178000.000 | 2576920.000 | 35767395748.670 | 115956573519.798 | 2121880.000 | 1398920.000 | 69257.038 | 50122 |
| 1979 | 22 | 762240.000 | 1803900.000 | 22068517783.708 | 87949055343.378 | 1597680.000 | 1041660.000 | 75831.584 | 36742 |
| 1979 | 30 | 164300.000 | 372500.000 | 4099852798.067 | 15639895851.828 | 298340.000 | 208200.000 | 68870.403 | 7157 |
| 1979 | 38 | 134500.000 | 302020.000 | 3163843449.794 | 12047953592.221 | 245600.000 | 167520.000 | 68408.827 | 5272 |
| 1979 | 47 | 957460.000 | 2127140.000 | 27175898790.143 | 92261681072.135 | 1825300.000 | 1169680.000 | 67348.808 | 41881 |
| 1979 | 56 | 100540.000 | 242560.000 | 2769566560.664 | 12617258067.308 | 167420.000 | 142020.000 | 83009.071 | 4851 |
| 1989 | 10 | 176369.000 | 367145.000 | 6982682044.555 | 20231791518.015 | 270752.000 | 190776.000 | 82604.231 | 6981 |
| 1989 | 19 | 673673.000 | 1397804.000 | 20020925529.735 | 60338957059.206 | 1117074.000 | 724131.000 | 67753.411 | 26239 |
| 1989 | 27 | 1105075.000 | 2318517.000 | 39522048357.159 | 119158463708.296 | 1714939.000 | 1213442.000 | 78441.836 | 45626 |
| 1989 | 35 | 316461.000 | 695805.000 | 9769217594.390 | 30295532493.083 | 568434.000 | 379344.000 | 62925.268 | 14935 |
| 1989 | 44 | 262753.000 | 543886.000 | 9598526906.903 | 28229915570.849 | 424499.000 | 281133.000 | 79012.781 | 10318 |
| 1989 | 53 | 1146849.000 | 2526876.000 | 41717091636.316 | 132921024829.403 | 1889187.000 | 1380027.000 | 77418.097 | 52482 |
| 1999 | 6 | 7357636.000 | 16149067.000 | 377380847596.398 | 1065371824707.112 | 13008662.000 | 8791431.000 | 89723.801 | 344159 |
| 1999 | 16 | 298836.000 | 655202.000 | 10009554261.622 | 31054144150.590 | 486440.000 | 356366.000 | 70520.438 | 12981 |
| 1999 | 24 | 1409473.000 | 2864522.000 | 77448696904.660 | 197396039154.755 | 2152541.000 | 1455049.000 | 93988.542 | 58207 |
| 1999 | 32 | 477627.000 | 1061375.000 | 21992753548.122 | 62511710454.512 | 758084.000 | 583748.000 | 77881.238 | 23091 |
| 1999 | 40 | 796940.000 | 1685868.000 | 28606803273.875 | 81333715118.332 | 1373320.000 | 888928.000 | 69557.227 | 33069 |
| 1999 | 49 | 523380.000 | 1148782.000 | 18057590554.141 | 59136190457.220 | 806068.000 | 625402.000 | 81608.325 | 22124 |
| 2009 | 2 | 177245.000 | 385310.000 | 8175970577.355 | 22495982347.725 | 259045.000 | 208065.000 | 81718.995 | 1420 |
| 2009 | 12 | 4149185.000 | 8693507.000 | 181173801668.270 | 467702437290.670 | 7677866.000 | 4544322.000 | 70686.231 | 35508 |
| 2009 | 21 | 987351.000 | 2043339.000 | 37549895362.839 | 98507050213.612 | 1761139.000 | 1055988.000 | 66953.535 | 8300 |
| 2009 | 29 | 1496655.000 | 3032438.000 | 60947891924.164 | 156167425641.915 | 2441441.000 | 1535783.000 | 71820.190 | 11840 |
| 2009 | 37 | 2231347.000 | 4624583.000 | 95367005865.157 | 243286772739.201 | 3810588.000 | 2393236.000 | 71665.414 | 18536 |
| 2009 | 46 | 214726.000 | 434236.000 | 7502611097.921 | 19324705307.122 | 324433.000 | 219510.000 | 65242.861 | 1590 |
| 2009 | 55 | 1511869.000 | 3129874.000 | 62524409565.606 | 164589035105.844 | 2283388.000 | 1618005.000 | 74500.035 | 12723 |
| 2019 | 9 | 929550.000 | 1901642.000 | 57511725072.738 | 149031480746.069 | 1510409.000 | 972092.000 | 108537.633 | 7304 |
| 2019 | 18 | 1657399.000 | 3448691.000 | 71626832704.308 | 190827242267.919 | 2738586.000 | 1791292.000 | 76948.921 | 13481 |
| 2019 | 26 | 2415702.000 | 5024538.000 | 110760980948.715 | 291133028472.650 | 4155520.000 | 2608836.000 | 80205.466 | 19581 |
| 2019 | 34 | 2239427.000 | 4668477.000 | 144545888683.022 | 382611843053.672 | 3699228.000 | 2429050.000 | 110844.259 | 18861 |
| 2019 | 42 | 3205272.000 | 6589187.000 | 162074830237.368 | 410339358447.038 | 5399793.000 | 3383915.000 | 83668.408 | 25576 |
| 2019 | 51 | 2197481.000 | 4533712.000 | 125582893256.271 | 318286746378.374 | 3530877.000 | 2336231.000 | 94562.858 | 17562 |

_Every 8th row of 357 shown; full file: [state.csv](state.csv)._

### `fred_annual.csv`

| year | GDP | GDPC1 | A576RC1 | cpi |
|---|---|---|---|---|
| 1947 | 249.616 | 2184.614 |  | 22.332 |
| 1948 | 274.468 | 2274.627 |  | 24.045 |
| 1949 | 272.475 | 2261.928 |  | 23.809 |
| 1950 | 299.827 | 2458.532 |  | 24.062 |
| 1951 | 346.913 | 2656.320 |  | 25.973 |
| 1952 | 367.341 | 2764.803 |  | 26.567 |
| 1953 | 389.218 | 2894.412 |  | 26.768 |
| 1954 | 390.549 | 2877.708 |  | 26.865 |
| 1955 | 425.480 | 3083.026 |  | 26.796 |
| 1956 | 449.353 | 3148.765 |  | 27.191 |
| 1957 | 474.040 | 3215.065 |  | 28.113 |
| 1958 | 481.229 | 3191.216 |  | 28.881 |
| 1959 | 521.654 | 3412.421 | 259.800 | 29.150 |
| 1960 | 542.382 | 3500.273 | 272.900 | 29.585 |
| 1961 | 562.210 | 3590.066 | 280.500 | 29.902 |
| 1962 | 603.922 | 3810.123 | 299.400 | 30.253 |
| 1963 | 637.452 | 3976.142 | 314.900 | 30.633 |
| 1964 | 684.462 | 4205.277 | 337.800 | 31.038 |
| 1965 | 742.290 | 4478.555 | 363.800 | 31.528 |
| 1966 | 813.414 | 4773.931 | 400.300 | 32.471 |
| 1967 | 859.956 | 4904.864 | 429.000 | 33.375 |
| 1968 | 940.647 | 5145.914 | 472.000 | 34.792 |
| 1969 | 1017.615 | 5306.595 | 518.300 | 36.683 |
| 1970 | 1073.311 | 5316.391 | 551.600 | 38.842 |
| 1971 | 1164.850 | 5491.446 | 584.600 | 40.483 |
| 1972 | 1279.112 | 5780.048 | 638.800 | 41.808 |
| 1973 | 1425.376 | 6106.371 | 708.800 | 44.425 |
| 1974 | 1545.243 | 6073.363 | 772.300 | 49.317 |
| 1975 | 1684.905 | 6060.875 | 814.800 | 53.825 |
| 1976 | 1873.413 | 6387.437 | 899.800 | 56.933 |
| 1977 | 2081.825 | 6682.805 | 994.200 | 60.617 |
| 1978 | 2351.599 | 7052.711 | 1120.600 | 65.242 |
| 1979 | 2627.326 | 7275.999 | 1253.300 | 72.583 |
| 1980 | 2857.309 | 7257.317 | 1373.400 | 82.383 |
| 1981 | 3207.041 | 7441.485 | 1511.400 | 90.933 |
| 1982 | 3343.789 | 7307.314 | 1587.500 | 96.533 |
| 1983 | 3634.037 | 7642.266 | 1677.500 | 99.583 |
| 1984 | 4037.614 | 8195.295 | 1844.900 | 103.933 |
| 1985 | 4338.981 | 8537.004 | 1982.500 | 107.600 |
| 1986 | 4579.633 | 8832.611 | 2102.300 | 109.692 |
| 1987 | 4855.216 | 9137.745 | 2256.300 | 113.617 |
| 1988 | 5236.438 | 9519.427 | 2439.800 | 118.275 |
| 1989 | 5641.580 | 9869.003 | 2583.000 | 123.942 |
| 1990 | 5963.145 | 10055.129 | 2741.200 | 130.658 |
| 1991 | 6158.129 | 10044.238 | 2814.500 | 136.167 |
| 1992 | 6520.327 | 10398.046 | 2965.600 | 140.308 |
| 1993 | 6858.559 | 10684.179 | 3079.300 | 144.475 |
| 1994 | 7287.237 | 11114.646 | 3236.600 | 148.225 |
| 1995 | 7639.749 | 11413.012 | 3418.000 | 152.383 |
| 1996 | 8073.122 | 11843.599 | 3616.500 | 156.858 |
| 1997 | 8577.553 | 12370.300 | 3876.800 | 160.525 |
| 1998 | 9062.817 | 12924.876 | 4181.600 | 163.008 |
| 1999 | 9631.172 | 13543.774 | 4457.900 | 166.583 |
| 2000 | 10250.952 | 14096.033 | 4825.000 | 172.192 |
| 2001 | 10581.929 | 14230.726 | 4953.600 | 177.042 |
| 2002 | 10929.108 | 14472.712 | 4995.900 | 179.867 |
| 2003 | 11456.450 | 14877.313 | 5138.300 | 184.000 |
| 2004 | 12217.196 | 15449.757 | 5421.000 | 188.908 |
| 2005 | 13039.197 | 15987.958 | 5691.400 | 195.267 |
| 2006 | 13815.583 | 16433.148 | 6056.700 | 201.558 |
| 2007 | 14474.227 | 16762.446 | 6396.400 | 207.344 |
| 2008 | 14769.862 | 16781.485 | 6534.100 | 215.254 |
| 2009 | 14478.067 | 16349.111 | 6249.100 | 214.565 |
| 2010 | 15048.971 | 16789.751 | 6372.500 | 218.076 |
| 2011 | 15599.732 | 17052.411 | 6626.200 | 224.923 |
| 2012 | 16253.970 | 17442.759 | 6928.100 | 229.586 |
| 2013 | 16880.683 | 17812.167 | 7114.000 | 232.952 |
| 2014 | 17608.138 | 18261.714 | 7476.300 | 236.715 |
| 2015 | 18295.019 | 18799.622 | 7859.500 | 237.002 |
| 2016 | 18804.913 | 19141.672 | 8091.300 | 240.005 |
| 2017 | 19612.103 | 19612.103 | 8474.400 | 245.121 |
| 2018 | 20656.516 | 20193.895 | 8899.800 | 251.100 |
| 2019 | 21539.982 | 20715.672 | 9325.100 | 255.653 |
| 2020 | 21375.282 | 20284.500 | 9465.400 | 258.856 |
| 2021 | 23745.848 | 21556.002 | 10314.900 | 270.973 |
| 2022 | 26059.709 | 22079.726 | 11123.800 | 292.626 |
| 2023 | 27825.886 | 22724.135 | 11735.100 | 304.703 |
| 2024 | 29380.991 | 23394.892 | 12410.600 | 313.698 |
| 2025 | 30861.292 | 23943.305 | 12976.300 | 321.962 |

_Every 1th row of 79 shown; full file: [fred_annual.csv](fred_annual.csv)._

## Notes and caveats

# Caveats: women's paid work and US output

**Pay is a proxy for output.** Both charts value work at what employers pay for it. In competitive labor
markets pay tracks the value of what a worker adds, but not exactly (bargaining power, discrimination,
monopsony). Wages and salaries are also only labor's share of output; the capital that works alongside
women's labor earns more on top.

**Market GDP overstates the true gain.** Part of women's market work replaced unpaid home production
(childcare, cooking, cleaning) that GDP never counted. BEA's household production satellite account
(Bridgman et al., *Survey of Current Business*, 2012) puts unpaid home production at roughly 39% of GDP in
1965 and about 26% by 2010. So the net gain in total output, counting home production, is smaller than the
$4.6 trillion wage bill, though still large and positive.

**Panel B of the first chart is correlation.** States differ in more than women's work. Booming states may
raise men's pay and draw women into jobs at the same time, which pushes the actual slope up. Men losing jobs
pushes their wives into work (the added-worker effect), which pushes it down. Decade fixed effects remove
national shocks but not state-specific ones. A single long 1969->2019 comparison across 51 states is
noisier: about -0.4% per point (95% CI -1.2% to +0.5%, weighted by workers) or 0.0% unweighted, against
-0.9% needed for "net neutral". That version alone does not rule the claim out.

**What "net neutral" is held to.** The required slope counts only the extra women's pay from a higher
employment rate within each decade, at women's pay per worker. It leaves out the shift from part-time to
full-time work and the growth in women's pay per worker, so it is a conservative (easy to meet) bar for the
claim.

**Natural-experiment evidence.** Acemoglu, Autor & Lyle (*JPE*, 2004) use states' WWII mobilization rates as
a shock to women's labor supply. They find that more female labor supply lowered women's wages and, to a
lesser degree, men's (mainly men with a high-school education) at midcentury. That is ordinary diminishing
returns in the short run. It lowers men's pay, which is a different thing from lowering total output.

**Degree premiums.** The second chart's dollar figures assume degree pay premiums reflect output. Part of the
premium is selection (abler people get degrees) and signalling, so the figures are upper bounds on what
degrees *caused*. The degree piece is about 15% of women's pay growth at 1959 pay weights and about 24% at
2024 weights.

**Measurement.**
- Wage and salary income only. Self-employment is excluded because the 1960-1990 extract has no business
  income, and it was a larger share of men's pay, so women's early share is slightly overstated.
- Census incomes are top-coded, which understates high earners (mostly men) a little.
- 1999->2005 is a gap between the census and the full ACS; the lines interpolate across it.
- Survey wage totals run at 93-102% of BEA wages and salaries in every year shown.
- The 1970 census uses Form 1 state sample only. ACS 2020 is excluded (experimental weights).

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `build_women_work.py`

```python
"""Women's paid work and US output, 1959-2024: the data behind two charts.

Question (from a Substack commenter): did women entering the workforce add to GDP at all, or did it
lower men's productivity by as much as women added ("net neutral")? And a second cut: did women's move
into degrees and white-collar jobs add more per worker?

Data
----
* Decennial census microdata from IPUMS USA (extract usa_00006): 1960 5%, 1970 Form 1 state 1%
  (sample 197001 only; the other 1970 samples duplicate the population), 1980 5%, 1990 5%, 2000 5%.
  Income questions refer to the previous calendar year, so these points are dated 1959, 1969, ... 1999.
* American Community Survey 1-year PUMS 2005-2024 (no 2020: experimental weights). Income refers to the
  past 12 months; WAGP is put into survey-year dollars with ADJUST (2005-07) / ADJINC (2008+), and the
  point is dated at the survey year.
* All dollars are 2024 dollars, deflated with the CPI-U annual average (FRED CPIAUCSL) of the income year.
* FRED: nominal GDP (GDP), real GDP (GDPC1), and BEA wages and salaries (A576RC1), annual, to check that
  the survey wage bill lines up with the national accounts.

Definitions
-----------
* Earnings = wage and salary income (IPUMS INCWAGE, ACS WAGP). Self-employment income is left out because
  the 1960-1990 extract has no business income; it was a larger share of men's pay, so women's share of
  all labor income is a little overstated early on. INCWAGE is top-coded in the census years, which
  understates high (mostly male) earners slightly.
* Wage bill = sum over people aged 16+ of person weight x earnings. Workers = people 16+ with earnings > 0.
* Education (5 groups, harmonized): no high-school diploma; high school; some college or associate;
  bachelor's (census: 4 years of college); graduate (census: 5+ years of college).
* Occupation (3 groups): professional, managerial and technical (OCC1990 3-235; SOC 11-29); sales and
  office (OCC1990 243-389; SOC 41-43); everything else (service, farm, blue-collar, military).
* State panel: men's mean real earnings per male earner aged 25-64, women's employment rate (earners per
  woman 16+), and the wage bill by sex, by state, for income years 1959, 1969, 1979, 1989, 1999 (censuses)
  and 2009, 2019 (ACS survey years). Consecutive points form 306 state-decade changes.

Outputs (data/): national.csv (year x sex x education x occupation cells), state.csv, fred_annual.csv.
"""
from pathlib import Path

import pandas as pd
import polars as pl

HERE = Path(__file__).resolve().parent
PUB = HERE.parent / "us_public_data"
OUT = HERE / "data"
CENSUS = [1960, 1970, 1980, 1990, 2000]
ACS = [y for y in range(2005, 2025) if y != 2020]


def cpi_annual():
    c = pd.read_csv(PUB / "fred" / "CPIAUCSL.csv", parse_dates=["observation_date"])
    c["y"] = c.observation_date.dt.year
    return c.groupby("y").CPIAUCSL.mean().to_dict()


CPI = cpi_annual()


def educ_census(e):
    return (pl.when(e <= 5).then(pl.lit("No HS diploma")).when(e == 6).then(pl.lit("High school"))
            .when(e <= 9).then(pl.lit("Some college")).when(e == 10).then(pl.lit("Bachelor's"))
            .otherwise(pl.lit("Graduate")))


def educ_acs(s, y):
    hs, sc, ba, grad = (9, 10, 13, 14) if y <= 2007 else (16, 18, 21, 22)
    return (pl.when(s < hs).then(pl.lit("No HS diploma")).when(s < sc).then(pl.lit("High school"))
            .when(s < ba).then(pl.lit("Some college")).when(s < grad).then(pl.lit("Bachelor's"))
            .otherwise(pl.lit("Graduate")))


def occ_census(o):
    return (pl.when(o.is_between(3, 235)).then(pl.lit("Professional/managerial"))
            .when(o.is_between(243, 389)).then(pl.lit("Sales/office"))
            .otherwise(pl.lit("Other")))


def occ_acs(soc):
    m = soc.cast(pl.Utf8).str.slice(0, 2).cast(pl.Int32, strict=False)
    return (pl.when(m.is_between(11, 29)).then(pl.lit("Professional/managerial"))
            .when(m.is_between(41, 43)).then(pl.lit("Sales/office"))
            .otherwise(pl.lit("Other")))


def census(y):
    d = (pl.scan_parquet(PUB / "ipums" / "usa_00006" / f"YEAR={y}" / "*.parquet")
         .select("SAMPLE", "PERWT", "SEX", "AGE", "EDUC", "OCC1990", "INCWAGE", "STATEFIP")
         .filter(pl.col("AGE") >= 16))
    if y == 1970:
        d = d.filter(pl.col("SAMPLE") == 197001)
    inc_year = y - 1
    return (d.with_columns(
        w=pl.col("PERWT").cast(pl.Float64),
        male=pl.col("SEX") == 1,
        age=pl.col("AGE"),
        earn=pl.when(pl.col("INCWAGE") >= 999998).then(None).otherwise(pl.col("INCWAGE")).cast(pl.Float64)
        * CPI[2024] / CPI[inc_year],
        educ=educ_census(pl.col("EDUC")),
        occ=occ_census(pl.col("OCC1990")),
        state=pl.col("STATEFIP").cast(pl.Int32),
    ).select("w", "male", "age", "earn", "educ", "occ", "state")
     .with_columns(year=pl.lit(inc_year)).collect())


def acs(y):
    adj = "ADJUST" if y <= 2007 else "ADJINC"
    st = "STATE" if y >= 2023 else "ST"
    d = (pl.scan_parquet(PUB / "acs_full" / "persons" / f"year={y}" / "*.parquet")
         .select("PWGTP", "SEX", "AGEP", "SCHL", "SOCP", "WAGP", adj, st)
         .with_columns(pl.col(c).cast(pl.Float64, strict=False) for c in ["PWGTP", "SEX", "AGEP", "SCHL", "WAGP", adj])
         .filter(pl.col("AGEP") >= 16))
    return (d.with_columns(
        w=pl.col("PWGTP"),
        male=pl.col("SEX") == 1,
        age=pl.col("AGEP"),
        earn=pl.col("WAGP").fill_null(0) * pl.col(adj) / 1e6 * CPI[2024] / CPI[y],
        educ=educ_acs(pl.col("SCHL"), y),
        occ=occ_acs(pl.col("SOCP")),
        state=pl.col(st).cast(pl.Int32, strict=False),
    ).select("w", "male", "age", "earn", "educ", "occ", "state")
     .with_columns(year=pl.lit(y)).collect())


def national(d):
    return (d.with_columns(pos=pl.col("earn").fill_null(0) > 0)
            .group_by("year", "male", "educ", "occ")
            .agg(pop=pl.col("w").sum(),
                 workers=(pl.col("w") * pl.col("pos")).sum(),
                 wage_bill=(pl.col("w") * pl.col("earn").fill_null(0)).sum()))


def state(d):
    d = d.with_columns(pos=pl.col("earn").fill_null(0) > 0)
    a = d.group_by("year", "state").agg(
        f_workers=(pl.col("w") * pl.col("pos") * ~pl.col("male")).sum(),
        workers=(pl.col("w") * pl.col("pos")).sum(),
        f_bill=(pl.col("w") * pl.col("earn").fill_null(0) * ~pl.col("male")).sum(),
        bill=(pl.col("w") * pl.col("earn").fill_null(0)).sum(),
        f_pop=(pl.col("w") * ~pl.col("male")).sum(),
        m_workers=(pl.col("w") * pl.col("pos") * pl.col("male")).sum(),
    )
    m = (d.filter(pl.col("male") & pl.col("pos") & pl.col("age").is_between(25, 64))
         .group_by("year", "state")
         .agg(m_mean_earn=(pl.col("w") * pl.col("earn")).sum() / pl.col("w").sum(),
              m_n=pl.len()))
    return a.join(m, on=["year", "state"])


def main():
    nat, st = [], []
    for y in CENSUS:
        d = census(y)
        nat.append(national(d))
        st.append(state(d))
        print(y, "done", flush=True)
    for y in ACS:
        d = acs(y)
        nat.append(national(d))
        if y in (2009, 2019):
            st.append(state(d))
        print(y, "done", flush=True)
    pl.concat(nat).sort("year", "male", "educ", "occ").write_csv(OUT / "national.csv")
    pl.concat(st).sort("year", "state").write_csv(OUT / "state.csv")

    f = None
    for s in ["GDP", "GDPC1", "A576RC1"]:
        x = pd.read_csv(OUT / f"{s}.csv")
        x["year"] = x.observation_date.str[:4].astype(int)
        x = x[["year", s]].dropna()
        f = x if f is None else f.merge(x, on="year", how="outer")
    f["cpi"] = f.year.map(CPI)
    f.sort_values("year").to_csv(OUT / "fred_annual.csv", index=False)


if __name__ == "__main__":
    main()
```

### `chart_women_gdp_claims.py`

```python
"""Did women's paid work add to US output, or did it lower men's productivity by as much ("net neutral")?

Run build_women_work.py first (writes data/national.csv, data/state.csv, data/fred_annual.csv).

Panel A, claim 1 ("women entering the workforce didn't increase GDP")
---------------------------------------------------------------------
Total wage and salary earnings of people aged 16+, by sex, in 2024 dollars (CPI-U), from the decennial census
(IPUMS USA; income years 1959-1999) and the ACS 1-year PUMS (2005-2024, no 2020). Pay is the market's
valuation of work: the claim requires employers to have paid women this much for output that did not exist.
Survey totals run at 93-102% of BEA wages and salaries (FRED A576RC1) in every year, so the survey captures
the national-accounts wage bill. Women's wages as a share of GDP use nominal GDP deflated the same way.

Panel B, claim 2 ("women's entry lowered men's productivity enough to cancel it out")
------------------------------------------------------------------------------------
A state-by-decade test. For each state and each decade (1959-69, 69-79, 79-89, 89-99, 99-2009, 2009-19;
306 changes):
* x = change in women's employment rate (women 16+ with any wage earnings / all women 16+), in points;
* y = change in log mean real wage earnings of male earners aged 25-64 (men's pay is the measured proxy
  for men's marginal product).
Both are shown net of decade averages (decade fixed effects), so national shocks such as the 1970s oil
shocks drop out and what's left is how states differed within a decade.

What "net neutral" requires: if the extra women's earnings in a state-decade, f_bill_t x (1 - r_{t-1}/r_t)
(the part due to the higher employment rate, holding women's pay per worker fixed), were cancelled out by
lost male output, men's pay would be lower by -ln(1 + added / men's wage bill). Regressing that required
shortfall on x (same decade fixed effects) gives the slope the claim needs: about -0.8% of men's pay per
point of women's employment rate. The observed slope is about +1.0% (95% CI +0.6 to +1.5; OLS, decade
fixed effects, SEs clustered by state). With state fixed effects too, or weighting by workers, it is
+1.2 to +1.5%.

Robustness: a single long difference 1969->2019 across 51 states gives -0.4% per point (95% CI -1.2 to +0.5,
weighted) or 0.0% (unweighted, CI -0.7 to +0.7), against a required -0.9%. So the long-run cross-section
alone is too noisy to rule out the claim; the decade panel does. Booming states may raise both men's pay
and women's employment, which biases the panel slope up; men losing jobs pushes women into work
(the added-worker effect), which biases it down. See CAVEATS.md.

Outputs: Substack Notes/women_work_gdp_claims_wm.png (and the unwatermarked copy).
"""
import os
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import statsmodels.formula.api as smf

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop/Recent Projects/Substack Notes"
RAW = NOTES / "Unwatermarked graphs" / "women_work_gdp_claims.png"
WM = NOTES / "women_work_gdp_claims_wm.png"


def national():
    n = pd.read_csv(HERE / "data/national.csv")
    g = n.groupby(["year", "male"]).wage_bill.sum().unstack() / 1e12
    g.columns = ["women", "men"]
    f = pd.read_csv(HERE / "data/fred_annual.csv").set_index("year")
    gdp24 = f.GDP * f.cpi[2024] / f.cpi / 1e3
    g["women_pct_gdp"] = g.women / gdp24.reindex(g.index)
    return g


def panel():
    s = pd.read_csv(HERE / "data/state.csv").sort_values(["state", "year"])
    s["frate"] = s.f_workers / s.f_pop
    s["m_bill"] = s.bill - s.f_bill
    g = s.groupby("state")
    s["dx"] = g.frate.diff() * 100
    s["dy"] = np.log(s.m_mean_earn).groupby(s.state).diff()
    s["need"] = -np.log1p(s.f_bill * (1 - g.frate.shift() / s.frate) / s.m_bill)
    d = s.dropna(subset=["dx"]).copy()
    obs = smf.ols("dy ~ dx + C(year)", d).fit(cov_type="cluster", cov_kwds={"groups": d.state})
    need = smf.ols("need ~ dx + C(year)", d).fit(cov_type="cluster", cov_kwds={"groups": d.state})
    for c in ["dx", "dy"]:
        d[c + "_r"] = d[c] - d.groupby("year")[c].transform("mean")
    return d, obs, need


def main():
    p = pb.apply()
    g = national()
    d, obs, need = panel()
    b_obs, (lo, hi) = obs.params.dx, obs.conf_int().loc["dx"]
    b_need = need.params.dx
    print(f"observed {b_obs:.4f} [{lo:.4f},{hi:.4f}]  needed {b_need:.4f}")
    print(g.round(3).loc[[1959, 1999, 2024]])

    fig = plt.figure(figsize=(14, 8.2))
    axA = fig.add_axes([0.06, 0.15, 0.40, 0.65])
    axB = fig.add_axes([0.56, 0.15, 0.40, 0.65])

    # A: wage bill by sex, stacked
    yrs = g.index.values
    axA.fill_between(yrs, 0, g.men, color=pb.NAVY, lw=0)
    axA.fill_between(yrs, g.men, g.men + g.women, color=pb.RED, lw=0)
    axA.set_xlim(1959, 2024)
    axA.set_ylim(0, 12.5)
    axA.set_yticks(range(0, 13, 2))
    axA.set_yticklabels([f"${v}T" if v else "" for v in range(0, 13, 2)])
    axA.set_xticks([1959, 1979, 1999, 2024])
    w24, m24 = g.women[2024], g.men[2024]
    axA.text(2022.5, m24 + w24 / 2, f"Women\n${w24:.1f}T", ha="right", va="center", color="white",
             fontweight=700, fontsize=11.5)
    axA.text(2022.5, m24 / 2, f"Men\n${m24:.1f}T", ha="right", va="center", color="white",
             fontweight=700, fontsize=11.5)
    sh = g.women / (g.women + g.men)
    for y in [1959, 1979, 1999]:
        axA.text(y + (0.6 if y == 1959 else 0), g.men[y] + g.women[y] + (0.9 if y == 1959 else 0.35), f"{sh[y]:.0%}", ha="left" if y == 1959 else "center",
                 fontsize=10, color=pb.INK2)
    axA.text(1960.2, 11.9, "Labels: women's share of all pay", fontsize=10, color=pb.INK2, va="top")
    axA.text(2023.8, m24 + w24 + 0.35, f"{sh[2024]:.0%}", ha="right", fontsize=10, color=pb.INK2)
    axA.set_title("A  Annual wage and salary earnings, 2024 dollars", loc="left", fontweight=700,
                  fontsize=12.5, pad=12)

    # B: state-decade scatter, net of decade averages
    axB.grid(axis="x", color=p["GRID"], lw=0.8)
    axB.scatter(d.dx_r, d.dy_r * 100, s=14, color=pb.MUTE, lw=0, alpha=0.9, zorder=2)
    xs = np.array([-8, 10])
    axB.plot(xs, b_need * xs * 100, color=pb.RED, lw=2.2, ls=(0, (5, 3)), zorder=3)
    axB.plot(xs, b_obs * xs * 100, color=pb.NAVY, lw=2.6, zorder=4)
    axB.axhline(0, color=pb.MUTED, lw=0.8, zorder=1)
    axB.set_xlim(-8, 10)
    axB.set_ylim(-30, 30)
    axB.set_xticks(range(-8, 11, 2))
    axB.set_xticklabels([f"{v:+d}".replace("-", "\u2212") if v else "0" for v in range(-8, 11, 2)])
    axB.set_yticks(range(-30, 31, 10))
    axB.set_yticklabels([f"{v:+d}%".replace("-", "\u2212") if v else "0" for v in range(-30, 31, 10)])
    axB.set_xlabel("Change in women's employment rate in that decade (points, vs. the decade's average state)",
                   fontsize=10)
    axB.set_ylabel("Men's real pay growth (vs. the decade's average state)", fontsize=10)
    axB.text(9.8, b_obs * 9.8 * 100 + 2.2, f"Actual: men's pay {b_obs*100:+.1f}%\nper point of women's employment",
             ha="right", va="bottom", color=pb.INK, fontsize=10.5, fontweight=700)
    axB.text(9.8, b_need * 9.8 * 100 - 2.5,
             f"Needed for \"net neutral\": {b_need*100:+.1f}%".replace("-", "\u2212"), ha="right", va="top", color=pb.INK,
             fontsize=10.5, fontweight=700)
    axB.set_title("B  Did men's pay fall where more women went to work?", loc="left", fontweight=700,
                  fontsize=12.5, pad=12)

    fig.text(0.06, 0.955, "Women now earn $4.6 trillion a year, and men's pay didn't fall where more women "
             "went to work", fontsize=18, fontweight=700, color=pb.INK)
    fig.text(0.06, 0.918,
             f"A: women's wages rose from {g.women_pct_gdp[1959]:.0%} to {g.women_pct_gdp[2024]:.0%} of GDP. "
             "B: if women's work were offset by lost male productivity, men's pay should grow slower where women's\n"
             "employment rose faster. Each dot is a US state over one decade, 1959–2019 (306 state-decades). "
             "Men's pay grew faster there, not slower.",
             fontsize=11.5, color=pb.INK2, va="top", linespacing=1.4)
    fig.text(0.06, 0.02,
             "Wage and salary income, people 16+ (self-employment excluded; survey totals match 93–102% of BEA "
             "wages and salaries). B: men = male earners 25–64; employment rate = women 16+ with any wage income.\n"
             f"Actual slope 95% CI {lo*100:+.1f}% to {hi*100:+.1f}% (decade fixed effects, clustered by state). "
             "Pay is a proxy for productivity, and states differ in more than women's work: correlation, not "
             "proof.\nA single 1969–2019 comparison across states is noisier (−0.4%, CI −1.2% to +0.5%). "
             "Sources: Census 1960–2000 (IPUMS USA), ACS 1-year PUMS 2005–2024, FRED. Own tabulation.",
             fontsize=9, color=pb.MUTED, va="bottom", linespacing=1.45)

    RAW.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(RAW, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(RAW), str(WM)],
                   check=True, env=os.environ)
    print(WM)


if __name__ == "__main__":
    main()
```

### `chart_women_degrees.py`

```python
"""Did women's move into degrees and white-collar jobs add more to output?

Run build_women_work.py first (writes data/national.csv).

Data: wage and salary earnings of people aged 16+ in 2024 dollars, decennial census 1960-2000 (IPUMS USA,
income years 1959-1999) and ACS 1-year PUMS 2005-2024 (no 2020). Education is harmonized to five groups;
"college" = bachelor's or graduate degree (census: 4+ years of college). Occupation groups: professional,
managerial and technical (OCC1990 3-235; SOC 11-29), sales and office, and everything else.

Panel A: each group's share of all US wage and salary earnings: women with and without a degree, men with
and without a degree.

Panel B: a shift-share split of the growth in women's total real wage earnings, 1959 -> 2024 (an 8.4x rise,
2.13 log points), into four additive log pieces:
  ln W = ln(women 16+) + ln(share with earnings) + ln(mean pay per earner)
and mean pay = sum over education groups of (share of earners in group x mean pay in group), split into
* more degrees: ln( sum s_2024 * p_1959 / sum s_1959 * p_1959 ), the education mix change at 1959 pay;
* higher pay at each education level: the rest.
With 2024 pay as the weights instead, the degree piece is computed too and printed (index-number
sensitivity). The dollar figure ("adds about $X trillion a year") is women's 2024 wage bill minus what it
would be with the 1959 education mix at 2024 pay by education; the same is done for occupation and for men.

Key assumption: degree pay premiums measure extra output. Part of the premium is selection (more able
people get degrees) and signalling, so the dollar figures are upper bounds on what degrees *caused*; they
are a fair measure of the output that degree-holding women's jobs are paid for. See CAVEATS.md.

Outputs: Substack Notes/women_degrees_pay_wm.png (and the unwatermarked copy).
"""
import os
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop/Recent Projects/Substack Notes"
RAW = NOTES / "Unwatermarked graphs" / "women_degrees_pay.png"
WM = NOTES / "women_degrees_pay_wm.png"
COLLEGE = ["Bachelor's", "Graduate"]


def shift_share(n, male, dim, y0=1959, y1=2024):
    x = n[n.male == male].groupby(["year", dim])[["workers", "wage_bill"]].sum().reset_index()
    pop = n[n.male == male].groupby("year")["pop"].sum()
    t = x.groupby("year")[["workers", "wage_bill"]].sum()
    x["s"] = x.workers / x.year.map(t.workers)
    x["p"] = x.wage_bill / x.workers
    a, b = x[x.year == y0].set_index(dim), x[x.year == y1].set_index(dim)
    out = dict(
        total=np.log(t.wage_bill[y1] / t.wage_bill[y0]),
        pop=np.log(pop[y1] / pop[y0]),
        emp=np.log((t.workers[y1] / pop[y1]) / (t.workers[y0] / pop[y0])),
        mix=np.log((b.s * a.p).sum() / (a.s * a.p).sum()),
        mix_alt=np.log((b.s * b.p).sum() / (a.s * b.p).sum()),
        added=(t.wage_bill[y1] - t.wage_bill[y1] * (a.s * b.p).sum() / (b.s * b.p).sum()) / 1e12,
        s0=a.s, s1=b.s,
    )
    out["within"] = out["total"] - out["pop"] - out["emp"] - out["mix"]
    return out


def main():
    p = pb.apply()
    n = pd.read_csv(HERE / "data/national.csv")
    n["college"] = n.educ.isin(COLLEGE)
    sh = n.groupby(["year", "male", "college"]).wage_bill.sum().unstack(["male", "college"])
    sh = sh.div(sh.sum(axis=1), axis=0)
    fe, me = shift_share(n, False, "educ"), shift_share(n, True, "educ")
    fo, mo = shift_share(n, False, "occ"), shift_share(n, True, "occ")
    for k, v in [("women educ", fe), ("men educ", me), ("women occ", fo), ("men occ", mo)]:
        print(k, {kk: round(vv, 3) for kk, vv in v.items() if not isinstance(vv, pd.Series)})
    prof0, prof1 = fo["s0"]["Professional/managerial"], fo["s1"]["Professional/managerial"]

    fig = plt.figure(figsize=(14, 8.2))
    axA = fig.add_axes([0.06, 0.15, 0.36, 0.65])
    axB = fig.add_axes([0.72, 0.36, 0.24, 0.44])

    # A: shares of all pay
    yrs = sh.index.values
    series = [((False, True), "Women with a degree", pb.RED, 3.0, 21.5),
              ((True, True), "Men with a degree", pb.NAVY, 2.4, 36),
              ((True, False), "Men without a degree", pb.GRAYS[2], 2.0, 28.5),
              ((False, False), "Women without a degree", pb.GRAYS[0], 2.0, 13.5)]
    for key, lab, col, lw, ly in series:
        v = sh[key].values * 100
        axA.plot(yrs, v, color=col, lw=lw, zorder=3 if col == pb.RED else 2)
        axA.text(2025.2, ly, f"{lab}\n{v[0]:.0f}% → {v[-1]:.0f}%", va="center", fontsize=10,
                 color=pb.INK, fontweight=700 if col == pb.RED else 400, linespacing=1.25)
    axA.set_xlim(1959, 2024)
    axA.set_ylim(0, 70)
    axA.set_yticks(range(0, 71, 10))
    axA.set_yticklabels([f"{v}%" if v else "" for v in range(0, 71, 10)])
    axA.set_xticks([1959, 1979, 1999, 2024])
    axA.set_title("A  Share of all US wage and salary pay", loc="left", fontweight=700, fontsize=12.5, pad=12)

    # B: decomposition of women's pay growth
    parts = [("More adult women", fe["pop"]), ("A larger share of them working", fe["emp"]),
             ("More of them with degrees", fe["mix"]), ("Higher pay at each\neducation level", fe["within"])]
    tot = fe["total"]
    ys = np.arange(len(parts))[::-1]
    for y, (lab, v) in zip(ys, parts):
        col = pb.RED if "degrees" in lab else pb.MUTE
        axB.barh(y, v / tot * 100, color=col, height=0.62)
        axB.text(v / tot * 100 + 1, y, f"{v / tot:.0%}", va="center", fontsize=11.5, fontweight=700,
                 color=pb.INK)
    axB.set_yticks(ys)
    axB.set_yticklabels([l for l, _ in parts], fontsize=11)
    axB.set_xlim(0, 50)
    axB.set_xticks([])
    axB.grid(False)
    axB.set_title(f"B  Where the {np.exp(tot):.1f}x rise in women's real pay came from, 1959–2024",
                  loc="left", fontweight=700, fontsize=12.5, pad=12, x=-0.62)
    fig.text(0.585, 0.31,
             f"At 2024 pay rates, women's shift to degrees is worth ${fe['added']:.1f}T a year.\n"
             f"Their move into professional and managerial jobs"
             f"\n({prof0:.0%} → {prof1:.0%} of working women) is worth ${fo['added']:.1f}T.\nThe two overlap; don't add them.",
             fontsize=10.5, color=pb.INK2, va="top", linespacing=1.4)
    axB.set_ylim(-0.5, 3.5)

    v0, v1 = sh[(False, True)].iloc[0] * 100, sh[(False, True)].iloc[-1] * 100
    fig.text(0.06, 0.955, f"College-educated women went from {v0:.0f}% to {v1:.0f}% of all US pay",
             fontsize=18, fontweight=700, color=pb.INK)
    fig.text(0.06, 0.918,
             f"Degrees explain about {fe['mix'] / tot:.0%} of the growth in women's total pay since 1959, "
             f"versus {me['mix'] / me['total']:.0%} of the (much smaller) growth in men's. "
             "Measurable, if degree pay\npremiums reflect output: part of the premium is who gets degrees, "
             "not what the degree adds.",
             fontsize=11.5, color=pb.INK2, va="top", linespacing=1.4)
    fig.text(0.06, 0.02,
             "Wage and salary income, people 16+, 2024 dollars (CPI-U); self-employment excluded. Degree = "
             "bachelor's or higher (census years: 4+ years of college).\nB: log shift-share of women's total "
             f"real pay; degree piece valued at 1959 pay by education ({fe['mix_alt'] / tot:.0%} at 2024 pay). "
             f"Men's degree shift is worth ${me['added']:.1f}T a year at 2024 pay.\n"
             "Sources: Census 1960–2000 (IPUMS USA), ACS 1-year PUMS 2005–2024 (no 2020). Own tabulation.",
             fontsize=9, color=pb.MUTED, va="bottom", linespacing=1.45)

    RAW.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(RAW, dpi=200)
    subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(RAW), str(WM)],
                   check=True, env=os.environ)
    print(WM)


if __name__ == "__main__":
    main()
```
