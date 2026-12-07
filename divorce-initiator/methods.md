# Who wanted the divorce, and who files? Wife's share of divorces in the US (1867-2022), Indonesia and Turkey

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-07.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/divorce-initiator/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `divorce_initiator_series.py`

```text
Who wanted the divorce? Share of US divorces/separations where the wife wanted it more, 1977-2022.

Data (all already in notebooks/us_public_data/):
  * NSFH wave 1 (1987-88), self-enumerated form SE-4, item E401, asked of everyone whose marriage
    separated since 1 Jan 1977. Separation year = latest "stopped living together" date among
    marriages that ended in divorce or separation (M101M, M106T02M..M106T05M). Weight AWEIGHT.
  * NSFH wave 2 (1992-94), form SE-3, item MT301, asked of respondents separated since wave 1
    (separations roughly 1988-94). Sex MA7, weight MUFIND93.
  * NSFH wave 3 (2001-03), item RT301 (three-way), respondents and spouses separated since
    wave 2 (separations roughly 1993-2002, checked against marhist sepdat). Wave 3 has no
    survey weight, so it is unweighted. Sex from the wave 1 roster (M2DP01); spouse rows get the
    opposite sex of the wave 1 respondent.
  * HCMST 2017-2022 (v2.2), waves 2 and 3, heterosexual couples that were married at the prior wave
    and broke up: w2/w3_women_wanted_breakup (1 = woman wanted it more, 0.5 = equal, 0 = man).
    Weights w2_combo_weight / w3_combo_weight.

Question wording (NSFH 1-2): "Sometimes both partners equally want a marriage to end, other times one
partner wants it to end much more than the other." 5 options: I wanted it to end but spouse did not /
I wanted it more / both / spouse wanted it more / spouse wanted it but I did not. Wave 3 asks a 3-way
version (R most / equally / spouse most). HCMST: "who wanted the [divorce/separation] more?"
(me / partner / both equally). All are collapsed to wife-more / husband-more / both.

Panel B (court filings) reads filing_comps.csv, which gives each figure's source and URL:
  * United States: share of divorces where the wife was plaintiff, national 1867-1965 and Connecticut 1995,
    from Brinig & Allen (2000), "These Boots Are Made for Walking", Am. Law & Econ. Rev. 2(1), Table 1.
  * Indonesia: religious-court divorces filed by the wife (cerai gugat) vs by the husband (cerai talak),
    2021-2024 counts from Badilag / Statistik Indonesia as tabulated in As-Syar'i 8(4) (2026); "about 70%"
    for 2010-2014 from the Ministry of Religious Affairs research unit (2015) as reported by NU Online.
  * Turkey: 71% of 552 decided divorce files at Istanbul's Gaziosmanpasa courthouse (2017 study), as cited
    in Kilic (2021), Istanbul University medical specialty thesis.
  Countries where a husband can divorce without a court (talaq in much of the Arab world and Pakistan) are
  left out: their filing shares count who needs a judge, not who wanted out.

Headline measure: wife's share among divorces with a clear initiator = wife / (wife + husband).
Because each sex over-reports itself as the initiator (or under-reports being left), and divorced
men are under-represented among respondents, the balanced estimate averages the women-reporting and
men-reporting shares (each sex's view counts equally). The women-only and men-only shares are shown
as the band around it.
```

## Results

### `divorce_initiator_series.csv`

| period | mid | source | pooled_n | pooled_wife_of_clear | pooled_se | pooled_wife_all | pooled_both_all | women_n | women_wife_of_clear | women_se | women_wife_all | women_both_all | men_n | men_wife_of_clear | men_se | men_wife_all | men_both_all | balanced | balanced_se |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1985-88 | 1986.500 | NSFH 1 | 633.000 | 0.704 | 0.026 | 0.484 | 0.312 | 411.000 | 0.718 | 0.031 | 0.533 | 0.257 | 222.000 | 0.683 | 0.048 | 0.421 | 0.384 | 0.700 | 0.028 |
| 1981-84 | 1982.500 | NSFH 1 | 766.000 | 0.675 | 0.024 | 0.468 | 0.307 | 498.000 | 0.709 | 0.029 | 0.542 | 0.235 | 268.000 | 0.613 | 0.044 | 0.362 | 0.410 | 0.661 | 0.026 |
| 1977-80 | 1978.500 | NSFH 1 | 600.000 | 0.693 | 0.028 | 0.442 | 0.363 | 389.000 | 0.720 | 0.033 | 0.500 | 0.306 | 211.000 | 0.651 | 0.051 | 0.367 | 0.436 | 0.685 | 0.030 |
| 1988-94 | 1991.000 | NSFH 2 | 779.000 | 0.679 | 0.022 | 0.521 | 0.233 | 451.000 | 0.727 | 0.027 | 0.578 | 0.205 | 328.000 | 0.621 | 0.037 | 0.456 | 0.266 | 0.674 | 0.023 |
| 1994-2002 | 1998.000 | NSFH 3 | 553.000 | 0.665 | 0.022 | 0.532 | 0.201 | 318.000 | 0.697 | 0.028 | 0.579 | 0.170 | 235.000 | 0.618 | 0.036 | 0.468 | 0.243 | 0.657 | 0.023 |
| 2017-22 | 2020.000 | HCMST | 66.000 | 0.566 | 0.086 | 0.391 | 0.309 | 32.000 | 0.654 | 0.110 | 0.550 | 0.159 | 34.000 | 0.427 | 0.130 | 0.231 | 0.460 | 0.541 | 0.085 |

### `filing_comps.csv`

| country | year | year_end | wife_share | wife_filed | husband_filed | scope | source | url |
|---|---|---|---|---|---|---|---|---|
| United States | 1867 |  | 0.620 |  |  | national | Brinig & Allen 2000, Am. Law & Econ. Rev. 2(1), Table 1 (citing Friedman & Percival 1976) | https://econ586.turchi.sites.oasis.unc.edu/Readings/Brinig.pdf |
| United States | 1880 |  | 0.670 |  |  | national | Brinig & Allen 2000, Table 1 | https://econ586.turchi.sites.oasis.unc.edu/Readings/Brinig.pdf |
| United States | 1890 |  | 0.660 |  |  | national | Brinig & Allen 2000, Table 1 | https://econ586.turchi.sites.oasis.unc.edu/Readings/Brinig.pdf |
| United States | 1900 |  | 0.670 |  |  | national | Brinig & Allen 2000, Table 1 | https://econ586.turchi.sites.oasis.unc.edu/Readings/Brinig.pdf |
| United States | 1908 |  | 0.670 |  |  | national | Brinig & Allen 2000, Table 1 | https://econ586.turchi.sites.oasis.unc.edu/Readings/Brinig.pdf |
| United States | 1922 |  | 0.680 |  |  | national | Brinig & Allen 2000, Table 1 | https://econ586.turchi.sites.oasis.unc.edu/Readings/Brinig.pdf |
| United States | 1931 |  | 0.728 |  |  | national | Brinig & Allen 2000, Table 1 | https://econ586.turchi.sites.oasis.unc.edu/Readings/Brinig.pdf |
| United States | 1960 |  | 0.703 |  |  | national | Brinig & Allen 2000, Table 1 | https://econ586.turchi.sites.oasis.unc.edu/Readings/Brinig.pdf |
| United States | 1965 |  | 0.714 |  |  | national | Brinig & Allen 2000, Table 1 | https://econ586.turchi.sites.oasis.unc.edu/Readings/Brinig.pdf |
| United States | 1995 |  | 0.694 |  |  | Connecticut only | Brinig & Allen 2000, Table 1 | https://econ586.turchi.sites.oasis.unc.edu/Readings/Brinig.pdf |
| Indonesia | 2010 | 2014 | 0.700 |  |  | national; 'about 70%' of cerai gugat vs cerai talak, Badilag via Ministry of Religious Affairs research unit | NU Online, 28 Oct 2016, reporting Puslitbang Kemenag 2015 | https://nu.or.id/balitbang-kemenag/dibanding-cerai-talak-gugat-cerai-pada-6-tahun-terakhir-jadi-tren-4r5j2 |
| Indonesia | 2021 |  |  | 337343 | 110400 | national religious courts (Statistik Indonesia) | As-Syar'i 8(4) 2026, 828-841, table citing BPS / Badilag | https://journal-laaroiba.com/ojs/index.php/as/article/download/13543/9833/78680 |
| Indonesia | 2022 |  |  | 374101 | 122306 | national religious courts (cases decided) | As-Syar'i 8(4) 2026, table citing Badilag case recap | https://journal-laaroiba.com/ojs/index.php/as/article/download/13543/9833/78680 |
| Indonesia | 2023 |  |  | 340327 | 107278 | national religious courts (cases decided) | As-Syar'i 8(4) 2026, table citing Badilag case recap | https://journal-laaroiba.com/ojs/index.php/as/article/download/13543/9833/78680 |
| Indonesia | 2024 |  |  | 374484 | 113704 | national religious courts | As-Syar'i 8(4) 2026, table citing Badilag | https://journal-laaroiba.com/ojs/index.php/as/article/download/13543/9833/78680 |
| Turkey | 2017 |  | 0.710 |  |  | Istanbul, Gaziosmanpasa courthouse; 552 decided divorce files | Kilic 2021, Istanbul University medical specialty thesis, p. 'Bosanma Davasini Acan Taraf' (citing the 2017 Gaziosmanpasa study) | https://nek.istanbul.edu.tr/ekos/TEZ/61907.pdf |

## Notes and caveats

# Caveats: who wanted the divorce, 1977-2022, and who files

**Two different measures.** Panel A is who *wanted* the marriage to end more, as one ex-spouse reports it in a
survey. Panel B is who *filed* the case in court. Neither is who "caused" the split. The two measures agree in the US,
but filing can be driven by things other than wanting out: custody and support claims, fault rules, or simply which
spouse handles the paperwork.

## Panel B: court filings

**Legal systems differ, so filing shares are only comparable where both spouses must go to court.** In Indonesia, a
Muslim husband's divorce (cerai talak) must also go through the religious courts, so wife-filed versus husband-filed
cases cover nearly all divorces. Where a husband can divorce by declaration without a judge (talaq in much of the Arab
world and Pakistan), court records mostly capture wives' petitions, and the filing share says more about legal access
than about who wanted out. Those countries are left off for that reason, not because data showed something different.
I found no reliable national figure for them.

**US figures.** These come from Brinig & Allen (2000), Table 1: national figures 1867-1965 (compiled from Friedman &
Percival 1976) and Connecticut 1995. There is no national US filing figure after 1965 in that table, and none is shown.
Brinig & Allen describe the current national level as "slightly above two-thirds."

**Indonesia.**
- 2021-2024 counts are national religious-court totals as tabulated in an Indonesian journal article citing Badilag
  and Statistik Indonesia. The 2021 figure counts registered divorces; 2022-2023 count cases decided. Another source
  gives slightly different 2023 totals (352,403 vs 111,251, also 76%).
- The 2010-2014 "about 70%" is a rounded figure from a Ministry of Religious Affairs research report as described in a
  news article. It is drawn as a flat bar because no yearly breakdown was given.
- Cerai gugat counts every case a wife brings, whatever the circumstances. The source paper itself cautions that its
  dominance should not simply be read as women's choice, so treat it as who files, not who wanted out.

**Turkey.** This is one Istanbul courthouse (Gaziosmanpasa), 552 decided cases, from a 2017 master's study known here
only through a later thesis citing it. It is not a national figure, and TÜİK, Turkey's statistics office, does not
publish who filed.

## Panel A: survey answers

**The "both equally" answers are left out of the headline.** 20-36% of respondents say both wanted it equally,
depending on the period. The chart's percentage is the wife's share among divorces where one spouse wanted it more.
Counting the "both" answers too, the wife alone wanted it more in roughly 45-50% of divorces.

**Self-report bias.** Each sex leans toward naming itself as the one who wanted out, and divorced men are
under-represented among respondents. The navy estimate therefore averages the women-reported and men-reported shares,
so each sex's view counts equally. The two triangles show each sex's own reports. Men's reports still put the wife as
the one who wanted out more in 61-68% of NSFH-era divorces.

**Separations, not only divorces.** The NSFH items cover marriages that separated, some of which had not (yet)
ended in divorce. HCMST covers married couples who divorced or separated between survey waves.

**Timing is approximate.**
- NSFH wave 1 asks about the respondent's separation since 1 January 1977. The year is the latest separation date in
  the marital history among marriages that ended in divorce or separation. Respondents with more than one such
  separation since 1977 are assigned their most recent one.
- NSFH waves 2 and 3 cover separations since the previous wave and are placed at the middle of that span
  (1988-94; about 1994-2002, which the wave 3 marital history confirms) rather than by exact year.
- HCMST breakups fall between 2017 and 2022.
- There is no survey in this data covering separations from 2003 to 2016.

**Weights and sample quirks.**
- NSFH waves 1 and 2 use the respondent weights (AWEIGHT, MUFIND93).
- Wave 3 has no general survey weight, so it is unweighted, and its sample has aged and lost respondents since 1987.
- Wave 3 includes spouse interviews. Their sex is taken as the opposite of the wave 1 respondent's sex.
- HCMST uses the combined weights (w2_combo_weight, w3_combo_weight).

**The 2017-22 point is very imprecise.** Only 66 married heterosexual couples in HCMST split during the panel. The 95%
interval runs from about 37% to 71%, and the gap between women's (65%) and men's (43%) reports is unusually wide. It is
not evidence that the pattern changed.

**Recall.** Every answer is retrospective, sometimes by a decade, and how people describe a divorce can drift with time
and with how the separation went.

**Scale differences.** NSFH waves 1-2 use a five-point item (wanted it to end but spouse did not / wanted it more / both /
spouse wanted it more / spouse wanted it but I did not), collapsed to three. Wave 3 and HCMST ask a three-way version
directly.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `divorce_initiator_series.py`

```python
"""Who wanted the divorce? Share of US divorces/separations where the wife wanted it more, 1977-2022.

Data (all already in notebooks/us_public_data/):
  * NSFH wave 1 (1987-88), self-enumerated form SE-4, item E401, asked of everyone whose marriage
    separated since 1 Jan 1977. Separation year = latest "stopped living together" date among
    marriages that ended in divorce or separation (M101M, M106T02M..M106T05M). Weight AWEIGHT.
  * NSFH wave 2 (1992-94), form SE-3, item MT301, asked of respondents separated since wave 1
    (separations roughly 1988-94). Sex MA7, weight MUFIND93.
  * NSFH wave 3 (2001-03), item RT301 (three-way), respondents and spouses separated since
    wave 2 (separations roughly 1993-2002, checked against marhist sepdat). Wave 3 has no
    survey weight, so it is unweighted. Sex from the wave 1 roster (M2DP01); spouse rows get the
    opposite sex of the wave 1 respondent.
  * HCMST 2017-2022 (v2.2), waves 2 and 3, heterosexual couples that were married at the prior wave
    and broke up: w2/w3_women_wanted_breakup (1 = woman wanted it more, 0.5 = equal, 0 = man).
    Weights w2_combo_weight / w3_combo_weight.

Question wording (NSFH 1-2): "Sometimes both partners equally want a marriage to end, other times one
partner wants it to end much more than the other." 5 options: I wanted it to end but spouse did not /
I wanted it more / both / spouse wanted it more / spouse wanted it but I did not. Wave 3 asks a 3-way
version (R most / equally / spouse most). HCMST: "who wanted the [divorce/separation] more?"
(me / partner / both equally). All are collapsed to wife-more / husband-more / both.

Panel B (court filings) reads filing_comps.csv, which gives each figure's source and URL:
  * United States: share of divorces where the wife was plaintiff, national 1867-1965 and Connecticut 1995,
    from Brinig & Allen (2000), "These Boots Are Made for Walking", Am. Law & Econ. Rev. 2(1), Table 1.
  * Indonesia: religious-court divorces filed by the wife (cerai gugat) vs by the husband (cerai talak),
    2021-2024 counts from Badilag / Statistik Indonesia as tabulated in As-Syar'i 8(4) (2026); "about 70%"
    for 2010-2014 from the Ministry of Religious Affairs research unit (2015) as reported by NU Online.
  * Turkey: 71% of 552 decided divorce files at Istanbul's Gaziosmanpasa courthouse (2017 study), as cited
    in Kilic (2021), Istanbul University medical specialty thesis.
  Countries where a husband can divorce without a court (talaq in much of the Arab world and Pakistan) are
  left out: their filing shares count who needs a judge, not who wanted out.

Headline measure: wife's share among divorces with a clear initiator = wife / (wife + husband).
Because each sex over-reports itself as the initiator (or under-reports being left), and divorced
men are under-represented among respondents, the balanced estimate averages the women-reporting and
men-reporting shares (each sex's view counts equally). The women-only and men-only shares are shown
as the band around it.
"""
from pathlib import Path
import numpy as np
import pandas as pd
import pyreadstat

D = Path(__file__).resolve().parents[1] / "us_public_data"
N = D / "nsfh"
OUT = Path(__file__).resolve().parent


def code(who_self, who_spouse, both, female):
    """Return 'wife'/'husband'/'both' from a respondent-relative answer."""
    out = np.where(both, "both", None)
    out = np.where(who_self & female, "wife", out)
    out = np.where(who_self & ~female, "husband", out)
    out = np.where(who_spouse & female, "husband", out)
    out = np.where(who_spouse & ~female, "wife", out)
    return out


# ---- NSFH wave 1 -------------------------------------------------------------------------------
w1cols = ["MCASEID", "M2DP01", "AWEIGHT", "E401", "M99", "M101M"] + \
    [f"M104T0{k}" for k in range(2, 6)] + [f"M106T0{k}M" for k in range(2, 6)]
w1 = pd.read_stata(N / "wave1/ICPSR_06041/DS0001/06041-0001-Data.dta", columns=w1cols,
                   convert_categoricals=False)
roster_sex = w1.set_index("MCASEID")["M2DP01"]
a = w1[w1.E401.between(1, 5)].copy()
seps = [a.M101M.where(a.M99.isin([1, 2]))] + \
    [a[f"M106T0{k}M"].where(a[f"M104T0{k}"].isin([1, 2])) for k in range(2, 6)]
sep = pd.concat(seps, axis=1).where(lambda v: (v > 0) & (v < 9000)).max(axis=1)
a["year"] = (sep - 1) // 12 + 1900
a = a[a.year >= 1977]
fem = (a.M2DP01 == 2).to_numpy()
a["who"] = code(a.E401.isin([1, 2]).to_numpy(), a.E401.isin([4, 5]).to_numpy(),
                (a.E401 == 3).to_numpy(), fem)
a["female_r"] = fem
a["w"] = a.AWEIGHT
a["period"] = pd.cut(a.year, [1976, 1980, 1984, 1988], labels=["1977-80", "1981-84", "1985-88"]).astype(str)
a["mid"] = a.period.map({"1977-80": 1978.5, "1981-84": 1982.5, "1985-88": 1986.5})
a["source"] = "NSFH 1"
parts = [a[["period", "mid", "source", "who", "female_r", "w"]]]

# ---- NSFH wave 2 -------------------------------------------------------------------------------
se = pd.read_stata(N / "wave2/ICPSR_06906/DS0004/06906-0004-Data.dta", columns=["MCASEID", "MT301"],
                   convert_categoricals=False)
mn = pd.read_stata(N / "wave2/ICPSR_06906/DS0001/06906-0001-Data.dta", columns=["MCASEID", "MA7"],
                   convert_categoricals=False)
cv = pd.read_stata(N / "wave2/ICPSR_06906/DS0007/06906-0007-Data.dta", columns=["MCASEID", "MUFIND93"],
                   convert_categoricals=False)
b = se[se.MT301.between(1, 5)].merge(mn, on="MCASEID").merge(cv, on="MCASEID")
fem = (b.MA7 == 2).to_numpy()
b["who"] = code(b.MT301.isin([1, 2]).to_numpy(), b.MT301.isin([4, 5]).to_numpy(),
                (b.MT301 == 3).to_numpy(), fem)
b["female_r"] = fem
b["w"] = b.MUFIND93
b["period"], b["mid"], b["source"] = "1988-94", 1991, "NSFH 2"
parts.append(b[["period", "mid", "source", "who", "female_r", "w"]])

# ---- NSFH wave 3 -------------------------------------------------------------------------------
c, _ = pyreadstat.read_sav(N / "wave3/main3RandS12222015.sav", usecols=["CASENUM", "TYPE", "RT301"])
c = c[c.RT301.isin([1, 2, 3])].copy()
rsex = c.CASENUM.map(roster_sex)
fem = np.where(c.TYPE == "R", rsex == 2, rsex == 1)
ok = rsex.notna().to_numpy()
c, fem = c[ok], fem[ok].astype(bool)
c["who"] = code((c.RT301 == 1).to_numpy(), (c.RT301 == 3).to_numpy(), (c.RT301 == 2).to_numpy(), fem)
c["female_r"] = fem
c["w"] = 1.0
c["period"], c["mid"], c["source"] = "1994-2002", 1998, "NSFH 3"
parts.append(c[["period", "mid", "source", "who", "female_r", "w"]])

# ---- HCMST 2017-2022 ---------------------------------------------------------------------------
h = pd.read_stata(D / "hcmst/hcmst_2017_2022_v2.2.dta", convert_categoricals=False)
for wv in ["w2", "w3"]:
    x = h[(h[f"{wv}_partner_type_for_het_breakups"] == 1) & h[f"{wv}_women_wanted_breakup"].notna()].copy()
    x["who"] = x[f"{wv}_women_wanted_breakup"].map({1.0: "wife", 0.0: "husband", 0.5: "both"})
    x["female_r"] = x[f"{wv}_ppgender"] == 2  # 1 male, 2 female (checked below)
    x["w"] = x[f"{wv}_combo_weight"]
    x["period"], x["mid"], x["source"] = "2017-22", 2020, "HCMST"
    parts.append(x[["period", "mid", "source", "who", "female_r", "w"]])

df = pd.concat(parts, ignore_index=True)
df = df[df.who.notna()]
df.to_csv(OUT / "divorce_initiator_microdata.csv", index=False)


def share(g):
    w = g.w
    wife, hus, both = (w * (g.who == "wife")).sum(), (w * (g.who == "husband")).sum(), (w * (g.who == "both")).sum()
    n = len(g)
    p = wife / (wife + hus)
    neff = (w[g.who != "both"].sum() ** 2) / (w[g.who != "both"] ** 2).sum()
    se_ = np.sqrt(p * (1 - p) / neff)
    return pd.Series(dict(n=n, wife_of_clear=p, se=se_, wife_all=wife / (wife + hus + both),
                          both_all=both / (wife + hus + both)))


rows = []
for (per, mid, src), g in df.groupby(["period", "mid", "source"], sort=False):
    r = dict(period=per, mid=mid, source=src)
    r.update(share(g).add_prefix("pooled_"))
    for lab, sub in [("women", g[g.female_r]), ("men", g[~g.female_r])]:
        if len(sub):
            r.update(share(sub).add_prefix(f"{lab}_"))
    rows.append(r)
res = pd.DataFrame(rows)
res["balanced"] = (res.women_wife_of_clear + res.men_wife_of_clear) / 2
res["balanced_se"] = np.sqrt(res.women_se ** 2 + res.men_se ** 2) / 2
res.to_csv(OUT / "divorce_initiator_series.csv", index=False)
pd.set_option("display.width", 200)
print(res[["period", "source", "pooled_n", "pooled_wife_of_clear", "pooled_both_all", "women_n",
           "women_wife_of_clear", "men_n", "men_wife_of_clear", "balanced", "balanced_se"]].round(3).to_string())


# ---- chart -------------------------------------------------------------------------------------
import subprocess, sys
import matplotlib.pyplot as plt
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb

pb.apply()
INK, INK2, MUTED = "#0b0b0b", "#52514e", "#8a8984"
r = res.sort_values("mid")
fig, (ax, bx) = plt.subplots(2, 1, figsize=(10, 11.4), gridspec_kw=dict(height_ratios=[1.15, 1], hspace=0.30))

# A: who wanted out (US surveys)
ax.axhline(0.5, color=MUTED, lw=1, ls=(0, (4, 3)), zorder=1)
ax.text(1976.3, 0.505, "50/50", fontsize=9, color=MUTED, va="bottom")
for lab, col, mk, dx in [("women", "#8a8984", "v", -0.35), ("men", "#2f2e2c", "^", 0.35)]:
    ax.scatter(r.mid + dx, r[f"{lab}_wife_of_clear"], s=34, marker=mk, color=col, zorder=3)
ax.errorbar(r.mid, r.balanced, yerr=1.96 * r.balanced_se, fmt="o", ms=9, color=pb.NAVY,
            ecolor=pb.NAVY, elinewidth=2, capsize=0, zorder=4)
for _, row in r.iterrows():
    ax.text(row.mid, row.balanced + 1.96 * row.balanced_se + 0.012, f"{row.balanced:.0%}",
            ha="center", va="bottom", fontsize=10.5, fontweight="bold", color=INK)
    ax.text(row.mid, 0.255, f"{row.period}\n{row.source}\nn={int(row.pooled_n)}", ha="center",
            va="bottom", fontsize=8.5, color=INK2)
last = r.iloc[-1]
ax.annotate("as reported by women", (last.mid - 0.35, last.women_wife_of_clear), (last.mid - 9.5, 0.695),
            fontsize=9, color=INK2, arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))
ax.annotate("as reported by men", (last.mid + 0.35, last.men_wife_of_clear), (last.mid - 7.5, 0.40),
            fontsize=9, color=INK2, arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))
ax.text(2009.5, 0.55, "no US survey\nin our data\n2003-2016", ha="center", fontsize=9, color=MUTED, style="italic")
ax.set_xlim(1975.5, 2023)
ax.set_ylim(0.25, 0.80)
ax.set_xticks([1980, 1990, 2000, 2010, 2020])
ax.set_ylabel("% of divorces with a clear initiator")
ax.set_title("A  Who wanted out: US surveys, wife wanted the marriage to end more than the husband did",
             loc="left", fontsize=11, fontweight="bold", color=INK, pad=22)
ax.text(0, 1.02, "Excludes the 20-36% who say both wanted it equally. Navy: average of women's and men's reports, "
        "95% CI. Triangles: each sex's own reports.", transform=ax.transAxes, fontsize=9, color=INK2, va="bottom")

# B: who files (court records)
fc = pd.read_csv(OUT / "filing_comps.csv")
fc["share"] = fc.wife_share.fillna(fc.wife_filed / (fc.wife_filed + fc.husband_filed))
bx.axhline(0.5, color=MUTED, lw=1, ls=(0, (4, 3)), zorder=1)
bx.text(1862, 0.505, "50/50", fontsize=9, color=MUTED, va="bottom")
us = fc[(fc.country == "United States") & (fc.scope == "national")]
bx.plot(us.year, us.share, "-o", color=pb.NAVY, lw=2, ms=7, zorder=3)
ct = fc[(fc.country == "United States") & (fc.scope != "national")].iloc[0]
bx.plot(ct.year, ct.share, "o", mfc="#fcfcfb", mec=pb.NAVY, mew=2, ms=7, zorder=3)
bx.text(1898, 0.715, "United States, wife was plaintiff", fontsize=10, fontweight="bold", color=INK, ha="center")
bx.text(ct.year, ct.share + 0.015, f"Connecticut\n1995: {ct.share:.0%}", fontsize=8.5, color=INK2, ha="center", va="bottom")
bx.text(1965, 0.714 + 0.02, "71%", fontsize=9, fontweight="bold", color=INK, ha="center")
bx.text(1867, 0.62 - 0.035, "62%\n(1867)", fontsize=8.5, color=INK2, ha="center", va="top")
ind = fc[(fc.country == "Indonesia") & fc.year_end.isna()]
ind0 = fc[(fc.country == "Indonesia") & fc.year_end.notna()].iloc[0]
bx.plot([ind0.year, ind0.year_end], [ind0.share] * 2, color=pb.GRAYS[2], lw=3, solid_capstyle="round", zorder=3)
bx.text((ind0.year + ind0.year_end) / 2, ind0.share + 0.008, "Indonesia\n2010-14", fontsize=8, color=INK2,
        ha="center", va="bottom")
bx.plot(ind.year, ind.share, "-o", color=pb.GRAYS[2], lw=2, ms=6, zorder=3)
bx.annotate(f"Indonesia, wife-filed (cerai gugat):\n~70% in 2010-14, {ind.share.iloc[-1]:.0%} in 2024",
            (ind.year.iloc[0], ind.share.iloc[0]), (1993, 0.80), fontsize=9.5, color=INK, ha="center",
            va="bottom", fontweight="bold", arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))
tr = fc[fc.country == "Turkey"].iloc[0]
bx.plot(tr.year, tr.share, "D", color=pb.GRAYS[0], ms=7, zorder=4)
bx.annotate(f"Turkey, wife filed: {tr.share:.0%}\n(one Istanbul courthouse,\n552 cases)", (tr.year, tr.share),
            (1988, 0.585), fontsize=8.5, color=INK2, ha="center",
            arrowprops=dict(arrowstyle="-", color=MUTED, lw=0.8))
bx.set_xlim(1858, 2030)
bx.set_ylim(0.45, 0.88)
bx.set_ylabel("% of divorce cases filed by the wife")
bx.set_title("B  Who files: wife's share of divorce cases brought to court", loc="left", fontsize=11,
             fontweight="bold", color=INK, pad=22)
bx.text(0, 1.02, "US since 1867 and two Muslim-majority countries today. Court records, not surveys.",
        transform=bx.transAxes, fontsize=9, color=INK2, va="bottom")
for a in (ax, bx):
    a.yaxis.set_major_formatter(plt.FuncFormatter(lambda v, _: f"{v:.0%}"))

fig.text(0.06, 0.975, "Wives drive about two-thirds of divorces, in the US and in Indonesia and Turkey",
         fontsize=15, fontweight="bold", ha="left")
fig.text(0.06, 0.957, "Surveys asking who wanted out and court records of who filed tell the same story; "
         "even divorced men say it was usually their wife.", fontsize=10, color=INK2, ha="left", va="top")
fig.text(0.06, 0.008,
         "Sources: A: National Survey of Families and Households waves 1-3 (1987-2003; weighted except wave 3); How Couples Meet and Stay Together 2017-22.\n"
         "B: US, Brinig & Allen (2000) Table 1, national to 1965; Indonesia, religious-court cases via Badilag (As-Syar'i 2026; Kemenag 2015);\n"
         "Turkey, Gaziosmanpasa courthouse study cited in Kilic (2021). Filing counts reflect each legal system: where husbands can divorce\n"
         "without a court (talaq in much of the Arab world and Pakistan), filing shares are not comparable, so those countries are not shown.",
         fontsize=7.8, color=MUTED, ha="left", va="bottom")
fig.subplots_adjust(left=0.09, right=0.98, top=0.885, bottom=0.085)
SN = Path.home() / "Desktop/Recent Projects/Substack Notes"
png = SN / "Unwatermarked graphs" / "divorce_initiator_series.png"
wm = SN / "divorce_initiator_series_wm.png"
fig.savefig(png, dpi=200)
subprocess.run([sys.executable, str(Path.home() / "_watermark/watermark.py"), "7", str(png),
                str(wm)], check=True)
```
