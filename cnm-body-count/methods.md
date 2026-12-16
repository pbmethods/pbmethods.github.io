# Non-monogamy among high-body-count men: HCMST 2020 and Aella's Big Kink Survey

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-12-16.</p>

![chart 1](chart.png)

![chart 2](chart2.png)

![chart 3](chart3.png)

![chart 4](chart4.png)

![chart 5](chart5.png)

![chart 6](chart6.png)

![chart 7](chart7.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/cnm-body-count/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `cnm_charts.py`

```text
Who is in a non-monogamous relationship, and how much of the high-body-count tail they make up.

Method
------
Data 1: How Couples Meet and Stay Together (HCMST) 2017-2022, v2.2 (Rosenfeld, Thomas & Hausen; Stanford),
wave 3 (2022 interview; wave 2 was 2020). Ipsos KnowledgePanel probability sample of US adults. Estimates use the wave-3 combined
weight (w3_combo_weight). Sample: men in a man-woman couple (w3_ppgender == 1, w3_same_sex_couple == 0) who
answered both exclusivity items:
  w3_monogamy   "Do YOU expect to have sex only with [partner]?"
  w3_p_monogamy "Do you expect [partner] to have sexual activity only with you?"
Classification:
  mutual (open both ways): no to both, i.e. neither partner is expected to be exclusive. This is the stricter
      consensual non-monogamy (CNM) measure.
  one-sided: no to exactly one. Mostly "I won't be exclusive, but she will" (13 of 15 men), which can be cheating
      or an unequal arrangement; the survey cannot tell consent apart.
Lifetime sexual partners = w3_past_partners_gender_1 + w3_past_partners_gender_2 (female + male partners; missing
only if both are missing). The top decile of men on lifetime partners, by weighted quantile, starts at 30.
Education: BA or higher (w3_ppeducat == 4) vs. less. Age: w3_ppage at the 2022 interview.
Whiskers in chart 2 panel B are 90% bootstrap intervals for the total (mutual + one-sided) share, from 2,000
resamples of respondents, with weights carried along.

Data 2: Aella's Big Kink Survey, public stratified subsample (15,511 rows of ~980k; ages 14-32 in this file).
Respondents under 18 are dropped. "Preferred relationship style" was released with Middle and Poly merged into
"Not monogamous". The survey has no direct libido item; "How horny have you been in the last 24 hours?" (four
levels) is the libido proxy. Biological sex is biomale. Unweighted (an opt-in internet sample).

Chart 3 (cnm_quality): three checks on how much of the non-exclusive group is consensual.
  A: HCMST wave 3, men and women in man-woman couples pooled (both exclusivity items answered): weighted share rating
     the relationship "excellent" (w3_rel_qual == 1 on a 5-point scale), by monogamous / open both ways / one-sided
     (either direction). 90% bootstrap intervals.
  B: HCMST prospective: respondents in man-woman couples at wave 2 (2020) who answered w2_p_monogamy ("Do you expect
     [partner] to have sexual activity only with you?"; wave 2 did not ask about the respondent's own exclusivity),
     followed into wave 3 (2022). Breakup = w3_relationship_end_combo in (divorce, separation/breakup); a partner's
     death is not a breakup. Weighted by w2_combo_weight, 90% bootstrap intervals.
  C: GSS 2000-2024, currently married men with no male partners since 18: XMARSEX ("a married person having sexual
     relations with someone other than the marriage partner" is always / almost always / sometimes / not wrong at all),
     for men with 2+ sex partners in the past 12 months (PARTNERS >= 2, a proxy for outside sex in the past year) vs.
     0-1. Weighted by WTSSPS (WTSSALL where missing). Men in open marriages should rarely call it "always wrong", so
     this bounds how much past-year outside sex is consensual.

Purpose: a reader argued that CNM people make up a disproportionate share of high-libido, high-body-count men.
This checks that against a probability sample (HCMST) and against Aella's survey for the libido link.

Writes ~/Desktop/Recent Projects/Substack Notes/cnm_who_wm.png, cnm_body_count_wm.png and cnm_quality_wm.png, the unwatermarked
originals under Unwatermarked graphs/, and cnm_results.csv plus cnm_quality_results.csv next to this script.

Run: uv run --with matplotlib,pillow,fonttools,pandas,pyarrow python notebooks/cnm/cnm_charts.py
```

### `inputs.py`

```text
Observed inputs for the CNM Monte Carlo, computed from HCMST 2017-2022 v2.2 and the GSS 1972-2024 R2 file.

Writes inputs.json (point values), inputs_boot.npz (bootstrap draws), data-profile.md (data preflight) and small
extracts of the public analysis samples under extracts/, so a reviewer can recompute the observed claims.
Run: uv run --with pandas,numpy python runs/2026-12-13-cnm-montecarlo/inputs.py
```

### `model.py`

```text
Monte Carlo: how much HCMST non-exclusivity is consensual, and how many CNM couples beat a matched monogamous one.

Model (see assumptions.md for every input, its range and source):

A. Consensual share among men with actual outside sex (GSS route).
   Among currently married GSS men with 2+ partners in the past year, a share p_dis calls extramarital sex always
   or almost always wrong. That group mixes consensual (C) and cheating (X) men:
       p_dis = s * a_C + (1 - s) * a_X   =>   s = (a_X - p_dis) / (a_X - a_C), clipped to [0, 1]
   where a_C, a_X are the disapproval rates within each class.

B. Convert to the HCMST non-exclusive group. Every consensual man answers "non-exclusive", but a share h of men
   having affairs still says he expects to be exclusive, so they're missing from the HCMST bars. With r the ratio of
   past-year outside-sex rates (consensual / cheating),
       odds(consensual | HCMST non-exclusive) = odds(s) / r / (1 - h).
   Second, independent route: NSSHB 2012 heterosexual men (Levine et al. 2018) report open 3% vs. cheating
   ("supposedly monogamous") 8%; the same 1/(1-h) correction converts it.

C. Split into navy (both not exclusive) and gray (one-sided): navy's consensual odds are m times gray's, solved so
   the weighted mix matches route A's overall share for the top decile.

D. Bet 1, among real CNM couples: P(couple happy and 3+/week total sex)
       = P(total sex >= 3/wk) * min(1, q_C * kappa * lift)
   q_C = Phi(Phi^-1(HCMST monogamous "excellent" share) + d), d the CNM-vs-monogamous shift in SD units;
   kappa = P(partner also excellent | respondent excellent); lift = P(excellent | 3+/wk) / P(excellent).
   Total sex = partner sex (HCMST monogamous distribution times f) + outside sex for the share p_act who are active
   in a given week-average sense, lognormal with median mu_out per week.

E. Per 100 partnered top-decile men: monogamous, cheating-type, consensual, and happy sex-rich CNM (consensual x
   bet 1).

Run: uv run --with numpy,scipy python runs/2026-12-13-cnm-montecarlo/model.py
Writes results.json, sensitivity.csv, draws_summary.csv. Seed 20261213, 200,000 draws.
```

### `cnm_montecarlo_chart.py`

```text
Monte Carlo results: cheating vs consensual non-monogamy among men with 30+ lifetime partners.

Method
------
Plots the results of the rigor-kit Working run in runs/2026-12-13-cnm-montecarlo/ (model.py, 200,000 draws, seed
20261213; reviewed by Gemini gemini-4-neon, verdict pass). That run's model.py docstring and assumptions.md hold the
full method; in brief:

- Data: HCMST 2017-2022 v2.2 (men in man-woman couples, 2022 wave: who expects sexual exclusivity, lifetime
  partners, relationship quality, sex frequency); GSS 2000-2024 (married men with 2+ partners in the past year and
  their view of extramarital sex); NSSHB 2012 via Levine et al. (2018) as a second, held-out route.
- Cheating vs consensual: the GSS attitudes of married men with past-year outside partners are split into
  consensual and cheating classes using assumed disapproval rates for each, then converted to HCMST's openly
  non-exclusive group allowing for cheaters who hide it (assumed 40-80%) and different activity rates.
- Happy and sex-rich: a real CNM couple's chance that both partners rate the relationship "excellent" (from
  HCMST's monogamous rate shifted by NSSHB's open-relationship happiness gap) times its chance of 3+ sex acts a week
  in total (HCMST partner-sex distribution plus assumed outside sex). The monogamous comparison uses the same
  couple-level basis.

Panel A: per 100 partnered men with 30+ lifetime partners (HCMST's top decile). Squares use Monte Carlo means so
they add to 100; labels give 90% intervals. Panel B: share of couples both happy and having sex 3+ times a week,
monogamous vs real CNM, plus a generous scenario (CNM couples assumed much more sexually active, no happiness
penalty). Panel C: share of HCMST's openly non-exclusive men whose arrangement is basically cheating, by type, with
the NSSHB route. Whiskers are 90% intervals.

Writes ~/Desktop/Recent Projects/Substack Notes/cnm_montecarlo_wm.png and the unwatermarked original under
Unwatermarked graphs/.
Run: uv run --with matplotlib,pillow,fonttools python notebooks/cnm/cnm_montecarlo_chart.py
```

### `cnm_couples_waffle.py`

```text
Of 100 monogamous couples vs 100 consensually non-monogamous (CNM) couples: happy, having frequent sex, both, neither.

Method
------
Plots the couple-level outcomes from the rigor-kit Working run in runs/2026-12-13-cnm-montecarlo/ (model.py,
200,000 draws, seed 20261213; reviewed by Gemini gemini-4-neon, verdict pass). See that run's assumptions.md for the
full register. Each couple falls into one of four groups: both partners rate the relationship "excellent" (happy) or
not, crossed with 3+ sex acts a week in total or not.

- Monogamous couples: HCMST 2022 men and women in man-woman couples who expect exclusivity. P(respondent excellent)
  = 52% and P(excellent | 3+/week) = 67% are observed; the share with partner sex 3+/week (12%) is observed from the
  five answer categories, spread over contiguous ranges. P(partner also excellent | respondent excellent) = kappa,
  assumed 0.55-0.80, because HCMST interviews one partner per couple.
- Real CNM couples (both openly agreed either may have sex with others): happiness is the monogamous rate shifted by
  d (-0.5 to 0 SD; Levine et al. 2018 NSSHB open relationships about -0.28 SD; Anderson et al. 2025 meta-analysis
  g = -0.05), times the same kappa. Total sex = partner sex (monogamous distribution scaled by f, 0.7-1.2) plus
  outside sex for the active share (p_act 0.3-0.7, median 0.15-0.8 times a week, lognormal). Frequent sex lifts
  happiness by up to the monogamous lift (lift_u 0-1).
- Squares are Monte Carlo means; the happy-and-frequent count is rounded on its own and the other three share the rest by largest remainder; labels give 90% intervals.

No dataset measures CNM couples' total sex frequency; if CNM couples are assumed much more sexually active with no
happiness penalty, the happy-and-frequent share rises to about 25% (the run's "generous" scenario).

Writes ~/Desktop/Recent Projects/Substack Notes/cnm_couples_waffle_wm.png and the unwatermarked original under
Unwatermarked graphs/.
Run: uv run --with matplotlib,pillow,fonttools python notebooks/cnm/cnm_couples_waffle.py
```

### `cnm_sexfreq_chart.py`

```text
How often people in exclusive vs non-exclusive man-woman couples have sex with their partner (HCMST 2022).

Data: How Couples Meet and Stay Together 2017-2022 v2.2, wave 3 (2022), respondents in man-woman couples
(w3_same_sex_couple == 0) who answered both exclusivity items and the partner-sex question. Weighted by
w3_combo_weight. Extract: runs/2026-12-13-cnm-montecarlo/extracts/hcmst_w3_man_woman_couples.csv (built by that run's
inputs.py).

- Groups: w3_monogamy "Do YOU expect to have sex only with [partner]?" and w3_p_monogamy "Do you expect [partner] to
  have sexual activity only with you?". Open both ways = no to both; one-sided = no to exactly one; monogamous = yes
  to both.
- Sex frequency: w3_sex_frequency "During the last 12 months, about how often did you have sex with [partner]?"
  1 once a day or more, 2 three to six times a week, 3 once or twice a week, 4 two to three times a month, 5 once a
  month or less (HCMST's weekly coding: 8, 4.5, 1.5, 0.625, 0.25).
- Bars are weighted shares of each answer. Groups are tiny outside monogamy (13-15 men, 5-13 women), so the
  non-exclusive bars are illustrative; whiskers are not drawn on stacked shares, but the 90% bootstrap interval for
  "once a month or less" is printed and listed in the footnote.

Writes ~/Desktop/Recent Projects/Substack Notes/cnm_sexfreq_wm.png and the unwatermarked original under
Unwatermarked graphs/, plus notebooks/cnm/cnm_sexfreq_results.csv.
Run: uv run --with matplotlib,pillow,fonttools,pandas python notebooks/cnm/cnm_sexfreq_chart.py
```

### `gss_panel_breakups.py`

```text
GSS panels 2006-2014 and 2016/18-2020: do married people with outside partners who accept extramarital sex split
up less often than those who condemn it?

Data: GSS panel files (2006, 2008, 2010 three-wave panels, waves two years apart; 2020 panel, 2016 or 2018 -> 2020).
Unit: a person-transition from wave t to the next wave. At wave t the respondent is married (MARITAL = 1) and
answered PARTNERS (sex partners in the past 12 months) and XMARSEX (extramarital sex is 1 always wrong, 2 almost
always wrong, 3 wrong only sometimes, 4 not wrong at all). Outcome: divorced or separated at the next wave (MARITAL 3
or 4); widowed and missing excluded. Outside-sex proxy: 2+ partners in the past year while married. Unweighted
(panel weights differ across files); people can contribute two transitions.
Writes notebooks/cnm/gss_panel_breakups.csv (transition-level extract) and prints the cut.
```

### `cnm_breakup_chart.py`

```text
Two-year breakup rates: married people with outside partners, split into true CNM vs basically cheating.

Data: GSS panels (2006, 2008, 2010 three-wave panels; 2020 panel), built by gss_panel_breakups.py. Unit: a
person-transition between waves two years apart. At the first wave the respondent is married and answered PARTNERS
(past-year sex partners) and XMARSEX; outcome is divorced or separated at the next wave. Men and women pooled,
unweighted. Outside partners = 2+ sex partners in the past year while married.

Panel A (observed): breakup rate for married people with 0-1 past-year partners, and for those with outside partners
split by attitude: accepting (extramarital sex "wrong only sometimes" or "not wrong at all") vs condemning ("always" or
"almost always wrong"). 90% intervals from Beta(k+1, n-k+1).

Panel B (separated, Monte Carlo, 200,000 draws, seed 20261215): each attitude group is a mix of true CNM and cheating.
Using the same assumptions as the CNM Monte Carlo run (runs/2026-12-13-cnm-montecarlo, assumptions.md):
- a_C ~ U(0.05, 0.40): share of true-CNM people who still condemn extramarital sex;
- a_X ~ U(0.66, 0.90): share of cheaters who condemn it;
- p ~ Beta: observed condemning share among those with outside partners (36 of 56).
The consensual share is s = (a_X - p) / (a_X - a_C), clipped to [0, 1]. The CNM share of the condemning group is
s a_C / p and of the accepting group s (1 - a_C) / (1 - p). With the two observed group breakup rates (Beta draws),
two equations give the breakup rate of true CNM and of cheating couples, each clipped to [0, 1]. Draws where the two
groups' compositions differ by less than 5 points (s near 0) are dropped, since they carry no information.

Caveats: 56 transitions with outside partners (12 breakups); the CNM rate is barely identified. Attitudes are a proxy
for which kind of arrangement someone is in, not a measure of it. Two-year horizon matches HCMST's 2020-2022
breakups (32% of people expecting a non-exclusive partner vs 3%).

Writes ~/Desktop/Recent Projects/Substack Notes/cnm_breakups_wm.png, the unwatermarked original under Unwatermarked
graphs/, and notebooks/cnm/cnm_breakup_results.csv.
Run: uv run --with matplotlib,pillow,fonttools,pandas python notebooks/cnm/cnm_breakup_chart.py
```

### `cnm_timing_chart.py`

```text
Which comes first, low partner sex or non-exclusivity? Two single charts from the HCMST panel.

Data: How Couples Meet and Stay Together 2017-2022 v2.2 (Rosenfeld et al.), men in man-woman couples. Partner-sex
frequency was asked in all three waves (2017, 2020, 2022): "During the last 12 months, about how often did you have
sex with [partner]?", 1 once a day or more ... 5 once a month or less. "Low sex" = once a month or less. Exclusivity:
wave 2 (2020) asked only w2_p_monogamy ("Do you expect [partner] to have sexual activity only with you?"); wave 3
(2022) asked that and w3_monogamy ("Do YOU expect to have sex only with [partner]?"). Non-exclusive in 2022 = no to
either. Same couple = no breakup or partner death reported in wave 3 (w3_relationship_end_combo == 0).

1. Forward test (cnm_timing_forward): men who in 2020 expected their partner to be exclusive and were with the same
   partner in 2022. Share non-exclusive in 2022, by whether they reported low sex in 2017 or in 2020. Weighted by
   w3_combo_weight; 90% intervals from 4,000 bootstrap resamples of men. Caveat: the 2020 item asks only about the
   partner's expected exclusivity, so a man already planning to stray himself in 2020 counts as "exclusive".
2. Trajectory (cnm_timing_trajectory): men in man-woman couples in 2022, same partner, split by 2022 exclusivity.
   Weighted share reporting low sex at each wave they answered (weight w3_combo_weight). HCMST didn't ask about
   exclusivity in 2017, so some of the 2022 non-exclusive men may already have been non-exclusive then; the 2017 gap
   is "at least five years earlier", not proof that low sex came first.

Writes ~/Desktop/Recent Projects/Substack Notes/CNM single graphs/cnm_timing_forward_wm.png and
cnm_timing_trajectory_wm.png (unwatermarked under Unwatermarked graphs/CNM single graphs/), and
notebooks/cnm/cnm_timing_results.csv.
Run: uv run --with matplotlib,pillow,fonttools,pandas,numpy python notebooks/cnm/cnm_timing_chart.py
```

### `cnm_healthy_cnm.py`

```text
How many CNM couples are "healthy", and how do healthy CNM couples do on happiness and sex?

Question: consensually non-monogamous (CNM) couples are a mix of (a) troubled couples (unhappy, little partner sex,
high breakup) and (b) healthy couples with no real problems who chose CNM. What share are healthy, and how often are
healthy CNM couples both happy and having sex 3+ times a week?

"Healthy" = looks like the average monogamous couple. Two independent routes, each a Monte Carlo (200,000 draws,
seed 20261216):

A. HCMST 2022 profile matching. Among people in man-woman couples, 7.9% of the openly non-exclusive (4 of 46) both
   rate their relationship "excellent" and have partner sex more than once a month, vs 36.7% of monogamous people
   (392 of 1,110), weighted. If healthy non-exclusive couples show this profile at the monogamous rate and troubled ones
   at 0-3% (uniform), the healthy share of the non-exclusive group is (p_NE - t) / (p_mono - t). Converted to a share
   of CNM couples by dividing by the consensual share of the non-exclusive group (Beta(13.1, 13.7): median 49%, 90%
   35-66%, the NSSHB route of runs/2026-12-13-cnm-montecarlo) and multiplying by the share of healthy-looking
   non-exclusive people who are consensual rather than cheating (uniform 0.7-1.0). Clipped to [0, 1].
B. Levine et al. 2018 (NSSHB 2012, probability sample). Adjusted relationship-happiness gaps vs monogamous: open
   relationships -0.47 (95% CI -0.87 to -0.07), nonconsensual non-monogamy (cheating) -0.69 (-0.98 to -0.40), drawn as
   normals. If healthy CNM couples are as happy as monogamous ones and troubled CNM couples as unhappy as cheating
   couples, the healthy share is 1 - gap_open / gap_cheating. Clipped to [0, 1].
A third route, breakups, was tried and dropped: exclusive couples rating their relationship fair or poor in 2020
split up only 9% of the time by 2022 (9 of 86), far below the non-exclusive group's 32%, so no data-based "troubled"
breakup rate can separate a healthy group (the only bound is healthy share <= 70%).

Healthy CNM couples' outcomes: the run's model.py with d = 0 (monogamous-level happiness) and f = 1 (monogamous-level
partner sex), other assumptions as in the run, including outside sex for the active share. 100,000 draws.
Consistency: with 38% healthy at d = 0, the troubled 62% must sit about 0.45 SD below monogamous couples to produce
the overall open-relationship gap (about -0.28 SD), close to Levine's cheating couples (about -0.44 SD).

Writes two single charts to ~/Desktop/Recent Projects/Substack Notes/CNM single graphs/ (cnm_healthy_share_wm.png,
cnm_couples_healthy_cnm_wm.png; unwatermarked under Unwatermarked graphs/CNM single graphs/) and
notebooks/cnm/cnm_healthy_results.csv.
Run: uv run --with matplotlib,pillow,fonttools,pandas,numpy,scipy python notebooks/cnm/cnm_healthy_cnm.py
```

### `cnm_flowchart.py`

```text
Flowchart: should you try consensual non-monogamy (CNM)? Each step is annotated with the evidence behind it.

Not a model output; a decision guide built on the CNM analysis in this folder and runs/2026-12-13-cnm-montecarlo.
Evidence per step (all man-woman couples unless noted):
- Libido: Aella's Big Kink Survey (adults 18-32, opt-in): 35% of the hornier men vs 20% of the least horny prefer a
  non-monogamous relationship style (cnm_charts.py, chart 1 C).
- Happy and frequent sex: Monte Carlo, about 5 in 100 monogamous couples have both partners rating the relationship
  excellent and sex 3+ times a week (cnm_couples_waffle.py).
- Kids (dropped from the chart 2026-12-16 because the data shows no difference): No study found measures desire for children by relationship style (Moors,
  Gesselman & Garcia 2021 note they didn't measure it). HCMST 2022, ages 25-49: 53% of non-exclusive vs 51% of
  monogamous respondents have children under 18 at home (weighted; age- and sex-adjusted odds ratio 0.72, 95% CI
  0.34-1.5). Polyamory community surveys find many parents (Canadian 2016 survey: 23% living full-time with a child;
  3Fun app 2024: 56% parents; both self-selected).
- Only the sex?: cnm_healthy_cnm.py: with about 38% of CNM couples healthy, the troubled rest must sit about 0.45 SD
  below monogamous couples on happiness, close to Levine et al.'s cheating couples. HCMST: exclusive couples rating the
  relationship fair or poor in 2020 split by 2022 only 9% of the time (9 of 86) vs 32% of non-exclusive couples.
- Jealousy: Moors et al. 2021, among single adults who had engaged in polyamory: 32.8% found the emotional side effects
  too difficult, 21.1% found themselves too possessive, 29.3% would not do it again (Table 2).
- Partner: HCMST 2022, 1.4% of partnered women (6 of 544, weighted) are in open-both-ways relationships. Moors et al.
  2021 (Singles in America, N=3,438 single US adults): 16.8% express some desire for polyamory (would consider, want to
  try, fantasize, or only consider), men about 3x as likely as women (OR 2.97), which implies roughly 10% of single
  women. One-sided non-exclusivity is basically cheating: estimated two-year breakup about 28% (GSS panels,
  cnm_breakup_chart.py).
- Try CNM: about 4 in 10 CNM couples look healthy (cnm_healthy_cnm.py, 90% range 0-90%); true CNM couples' estimated
  two-year breakup about 10% (0-44%); healthy CNM couples about 7 in 100 happy and 3+ a week (cnm_healthy_cnm.py).

Writes ~/Desktop/Recent Projects/Substack Notes/CNM single graphs/cnm_flowchart_wm.png (unwatermarked under
Unwatermarked graphs/CNM single graphs/).
Run: uv run --with matplotlib,pillow,fonttools python notebooks/cnm/cnm_flowchart.py
```

### `cnm_who_open_chart.py`

```text
Who is open? Man-woman couples split by which partner is expected to have sex with others.

Data: How Couples Meet and Stay Together (HCMST) 2017-2022 v2.2, man-woman couples (w3_same_sex_couple == 0).
One respondent per couple answers both exclusivity items about the same named partner, in wave 3 (2022):
w3_monogamy ("Do YOU expect to have sex only with [partner]?") and w3_p_monogamy ("Do you expect [partner] to have
sexual activity only with you?"); 0 = no. The respondent's sex (w3_ppgender, 1 = male) maps the two answers onto
him and her: "him only" = he is expected to have sex with others and she is not, "her only" the reverse, "both" and
"neither". Weighted by w3_combo_weight.

Outcomes (2022, weighted): relationship quality excellent (w3_rel_qual == 1); sex drought, partner sex once a month or
less (w3_sex_frequency == 5); living together, inferred as not being asked the questions put only to couples who live
apart (w3_why_not_cohab, w3_how_often). Breakups (panel D) use a different definition because wave 2 (2020) asked
only about the partner (w2_p_monogamy, 2 = no): men reporting that she is open vs women reporting that he is open,
split by 2022 (w3_relationship_end_combo 1 or 2; partner deaths dropped), weighted by w2_combo_weight. The
respondent's own exclusivity is unknown in that panel.
Whiskers: 90% Wilson intervals on the Kish effective sample size. With 8 "her only" respondents, every comparison
here is suggestive at best.

Writes cnm_who_open_results.csv and ~/Desktop/Recent Projects/Substack Notes/CNM single graphs/cnm_who_open_wm.png.
Run: uv run --with matplotlib,pillow,fonttools,pandas,numpy python notebooks/cnm/cnm_who_open_chart.py
```

## Results

### `cnm_results.csv`

| panel | group | n | n_cnm | mutual | one | pref_nonmono |
|---|---|---|---|---|---|---|
| education | No BA | 344.000 | 20.000 | 2.900 | 4.590 |  |
| education | BA or higher | 315.000 | 9.000 | 2.080 | 0.780 |  |
| age | 18–34 | 54.000 | 2.000 | 1.120 | 5.270 |  |
| age | 35–49 | 137.000 | 9.000 | 5.980 | 3.760 |  |
| age | 50–64 | 244.000 | 11.000 | 2.030 | 2.910 |  |
| age | 65+ | 224.000 | 7.000 | 0.210 | 0.690 |  |
| partners | 0–2 | 214.000 | 5.000 | 1.300 | 2.770 |  |
| partners | 3–9 | 231.000 | 9.000 | 1.230 | 3.410 |  |
| partners | 10–29 | 122.000 | 6.000 | 4.070 | 0.060 |  |
| partners | 30+ | 66.000 | 9.000 | 9.770 | 7.870 |  |
| top_decile | Top 10% (30+ partners) | 66.000 | 9.000 | 9.770 | 7.870 |  |
| top_decile | Other 90% | 567.000 | 20.000 | 1.810 | 2.520 |  |
| aella_horny | men: Not horny at all | 104.000 |  |  |  | 20.190 |
| aella_horny | women: Not horny at all | 95.000 |  |  |  | 23.160 |
| aella_horny | men: A little horny | 248.000 |  |  |  | 18.950 |
| aella_horny | women: A little horny | 228.000 |  |  |  | 18.420 |
| aella_horny | men: Moderately horny | 492.000 |  |  |  | 29.670 |
| aella_horny | women: Moderately horny | 298.000 |  |  |  | 21.140 |
| aella_horny | men: Real horny | 397.000 |  |  |  | 35.010 |
| aella_horny | women: Real horny | 240.000 |  |  |  | 21.250 |

### `cnm_quality_results.csv`

| panel | group | share | lo | hi | n |
|---|---|---|---|---|---|
| A_rel_excellent | Monogamous | 52.010 | 49.170 | 54.780 | 1155 |
| A_rel_excellent | Open both ways | 9.090 | 0.650 | 22.410 | 20 |
| A_rel_excellent | One-sided | 14.020 | 2.330 | 28.740 | 28 |
| B_breakup_2020_2022 | Expects partner to be exclusive | 3.000 | 2.040 | 4.020 | 1115 |
| B_breakup_2020_2022 | Expects partner to have others | 31.820 | 12.990 | 52.820 | 24 |
| C_gss_xmarsex | 2+ partners in past year: Always wrong | 50.840 |  |  | 89 |
| C_gss_xmarsex | 2+ partners in past year: Almost always | 12.560 |  |  | 89 |
| C_gss_xmarsex | 2+ partners in past year: Sometimes | 30.260 |  |  | 89 |
| C_gss_xmarsex | 2+ partners in past year: Not wrong at all | 6.350 |  |  | 89 |
| C_gss_xmarsex | 0–1 partners in past year: Always wrong | 78.500 |  |  | 2922 |
| C_gss_xmarsex | 0–1 partners in past year: Almost always | 14.240 |  |  | 2922 |
| C_gss_xmarsex | 0–1 partners in past year: Sometimes | 5.810 |  |  | 2922 |
| C_gss_xmarsex | 0–1 partners in past year: Not wrong at all | 1.450 |  |  | 2922 |

### `draws_summary.csv`

| quantity | median | p05 | p95 |
|---|---|---|---|
| s_active | 0.266 | 0.003 | 0.519 |
| s_levine | 0.275 | 0.203 | 0.356 |
| c_all | 0.473 | 0.007 | 0.792 |
| c_all_levine | 0.491 | 0.350 | 0.657 |
| cheat_all | 0.527 | 0.208 | 0.993 |
| cheat_all_levine | 0.509 | 0.343 | 0.649 |
| cheat_navy | 0.408 | 0.116 | 0.991 |
| cheat_gray | 0.670 | 0.288 | 0.997 |
| psex | 0.162 | 0.105 | 0.244 |
| q_c | 0.421 | 0.332 | 0.515 |
| bet1 | 0.051 | 0.030 | 0.087 |
| mono_couple_uncond | 0.054 | 0.041 | 0.070 |
| cnm_couple_cond | 0.319 | 0.231 | 0.437 |
| mono_couple_cond | 0.447 | 0.357 | 0.551 |
| per100_self_reported_monogamous | 82.885 | 72.577 | 92.061 |
| per100_monogamous | 69.520 | 38.609 | 86.658 |
| per100_cheating | 8.560 | 2.647 | 19.523 |
| per100_hidden_cheating | 12.477 | 3.862 | 38.346 |
| per100_total_cheating | 21.726 | 7.233 | 54.763 |
| per100_consensual | 7.405 | 0.098 | 16.749 |
| per100_happy_rich | 0.367 | 0.005 | 1.017 |
| per100lev_cheating | 8.408 | 3.634 | 14.922 |
| per100lev_hidden_cheating | 12.629 | 4.939 | 28.241 |
| per100lev_consensual | 8.288 | 3.631 | 14.820 |
| per100lev_happy_rich | 0.419 | 0.159 | 0.939 |
| couples_mono_happy_rich | 5.384 | 4.051 | 7.052 |
| couples_mono_happy_not_rich | 29.635 | 24.332 | 35.312 |
| couples_mono_rich_not_happy | 6.632 | 5.095 | 8.313 |
| couples_mono_neither | 58.236 | 52.619 | 63.644 |
| couples_cnm_happy_rich | 5.141 | 2.989 | 8.730 |
| couples_cnm_happy_not_rich | 22.766 | 16.455 | 30.814 |
| couples_cnm_rich_not_happy | 10.886 | 6.829 | 16.909 |
| couples_cnm_neither | 60.383 | 51.765 | 68.398 |

### `cnm_sexfreq_results.csv`

| sex | group | n | Once a month or less | 2–3 times a month | 1–2 times a week | 3–6 times a week | Daily or more | monthly_or_less_p05 | monthly_or_less_p95 |
|---|---|---|---|---|---|---|---|---|---|
| Men | Monogamous | 610 | 0.381 | 0.228 | 0.288 | 0.088 | 0.016 | 0.345 | 0.417 |
| Men | Open both ways | 13 | 0.841 | 0.005 | 0.155 | 0.000 | 0.000 | 0.601 | 0.996 |
| Men | One-sided | 15 | 0.396 | 0.333 | 0.112 | 0.060 | 0.099 | 0.172 | 0.717 |
| Women | Monogamous | 500 | 0.391 | 0.224 | 0.248 | 0.123 | 0.014 | 0.350 | 0.430 |
| Women | Open both ways | 5 | 0.244 | 0.073 | 0.280 | 0.403 | 0.000 | 0.000 | 0.709 |
| Women | One-sided | 13 | 0.208 | 0.215 | 0.403 | 0.174 | 0.000 | 0.033 | 0.457 |

### `cnm_breakup_results.csv`

|  | k | n | median | p05 | p95 | observed_rate |
|---|---|---|---|---|---|---|
| No outside partners | 72.000 | 1874.000 | 0.039 | 0.032 | 0.047 | 0.038 |
| Outside partners, accepting | 3.000 | 20.000 | 0.172 | 0.068 | 0.330 | 0.150 |
| Outside partners, condemning | 9.000 | 36.000 | 0.259 | 0.155 | 0.386 | 0.250 |
| True CNM (separated) |  |  | 0.096 | 0.000 | 0.440 |  |
| Basically cheating (separated) |  |  | 0.277 | 0.143 | 0.453 |  |

### `cnm_timing_results.csv`

| chart | year | group | k | n | rate | p05 | p95 |
|---|---|---|---|---|---|---|---|
| forward | 2017 | low sex | 6 | 210 | 0.032 | 0.007 | 0.063 |
| forward | 2017 | more sex | 3 | 340 | 0.011 | 0.000 | 0.027 |
| forward | 2020 | low sex | 5 | 236 | 0.021 | 0.005 | 0.038 |
| forward | 2020 | more sex | 4 | 321 | 0.016 | 0.000 | 0.038 |
| trajectory | 2017 | non-exclusive 2022 | 12 | 20 | 0.433 | 0.216 | 0.672 |
| trajectory | 2017 | exclusive 2022 | 213 | 578 | 0.315 | 0.281 | 0.351 |
| trajectory | 2020 | non-exclusive 2022 | 11 | 16 | 0.563 | 0.312 | 0.881 |
| trajectory | 2020 | exclusive 2022 | 233 | 551 | 0.377 | 0.339 | 0.414 |
| trajectory | 2022 | non-exclusive 2022 | 14 | 19 | 0.729 | 0.506 | 0.938 |
| trajectory | 2022 | exclusive 2022 | 260 | 602 | 0.385 | 0.349 | 0.423 |

### `cnm_healthy_results.csv`

|  | median | p05 | p95 | mean |
|---|---|---|---|---|
| healthy_routeA_hcmst | 0.433 | 0.130 | 0.985 | 0.469 |
| healthy_routeB_levine | 0.319 | 0.000 | 0.810 | 0.334 |
| healthy_pooled | 0.385 | 0.000 | 0.898 | 0.401 |
| healthy_share_of_nonexclusive_hcmst | 0.248 | 0.078 | 0.504 | 0.264 |
| healthy_cnm_happy_rich | 6.558 | 4.651 | 9.750 | 6.791 |
| healthy_cnm_happy_not_rich | 28.258 | 22.886 | 34.166 | 28.352 |
| healthy_cnm_rich_not_happy | 9.835 | 7.284 | 14.083 | 10.148 |
| healthy_cnm_neither | 54.698 | 48.561 | 60.757 | 54.710 |

### `cnm_who_open_results.csv`

| panel | group | n | share_of_couples | p | lo | hi | events | raw |
|---|---|---|---|---|---|---|---|---|
| exc | Neither (monogamous) | 1155 | 0.955 | 0.520 | 0.492 | 0.548 |  |  |
| drought | Neither (monogamous) | 1110 | 0.955 | 0.386 | 0.359 | 0.414 |  |  |
| together | Neither (monogamous) | 1155 | 0.955 | 0.898 | 0.879 | 0.914 |  |  |
| exc | Him only | 20 | 0.019 | 0.189 | 0.075 | 0.401 |  |  |
| drought | Him only | 20 | 0.019 | 0.311 | 0.155 | 0.527 |  |  |
| together | Him only | 20 | 0.019 | 0.649 | 0.435 | 0.816 |  |  |
| exc | Her only | 8 | 0.007 | 0.000 | 0.000 | 0.503 |  |  |
| drought | Her only | 8 | 0.007 | 0.306 | 0.063 | 0.745 |  |  |
| together | Her only | 8 | 0.007 | 0.407 | 0.102 | 0.806 |  |  |
| exc | Both open | 20 | 0.019 | 0.091 | 0.023 | 0.295 |  |  |
| drought | Both open | 18 | 0.019 | 0.634 | 0.398 | 0.819 |  |  |
| together | Both open | 20 | 0.019 | 0.400 | 0.216 | 0.618 |  |  |
| split | Neither (monogamous) | 1099 |  | 0.030 | 0.022 | 0.042 |  |  |
| split | Him only | 12 |  | 0.225 | 0.073 | 0.517 |  |  |
| split | Her only | 10 |  | 0.433 | 0.189 | 0.715 |  |  |
| incidence | Both open | 20 |  | 0.019 | 0.011 | 0.028 |  |  |
| incidence | Him only | 20 |  | 0.019 | 0.011 | 0.028 |  |  |
| incidence | Her only | 8 |  | 0.007 | 0.001 | 0.014 |  |  |
| split_by_type | mono | 1099 |  | 0.032 | 0.022 | 0.044 | 34.000 | 0.030 |
| split_by_type | dead | 436 |  | 0.022 | 0.007 | 0.043 | 9.000 | 0.017 |
| split_by_type | he | 12 |  | 0.225 | 0.022 | 0.479 | 3.000 | 0.225 |
| split_by_type | she | 10 |  | 0.433 | 0.117 | 0.736 | 3.000 | 0.433 |

## Notes and caveats

# Caveats: non-monogamy and body count

- **Expectations, not agreements.** HCMST asks whether each partner is *expected* to have sex only with the other.
  "Open both ways" is the closest thing to consensual non-monogamy (CNM), but it doesn't record consent. One-sided
  answers (mostly "I won't be exclusive, she will") can be cheating or an unequal arrangement.
- **Current, not lifetime.** HCMST measures the current relationship of partnered people only. Other surveys find
  "ever engaged in CNM" about five times the "currently" rate: one-fifth ever vs. 2.4% currently in Canada
  (Fairbrother, Hart & Fairbrother 2019), and about 21% of US singles ever (Haupert et al. 2017). Singles with high
  partner counts aren't in this sample.
- **Small cells.** About 660 men in man–woman couples, 29 of whom give a non-exclusive answer. The top-decile bar
  rests on 66 men (9 non-exclusive). The education panel has 9 non-exclusive BA+ men. Read the bars as directions,
  with wide intervals.
- **Direction of causation.** An open relationship adds partners mechanically, so a higher CNM share among
  high-count men doesn't show that high-libido men select into CNM.
- **Aella's survey (panel C)** is an opt-in internet sample of people interested in a kink survey. Its public file
  covers ages 14–32 (under-18s dropped here) and merges "middle" with "poly" preferences. "Horny in the last 24
  hours" is a state measure, used as a proxy because there is no trait-libido item.

## How much of the non-exclusive group is cheating? (triangulation)

None of these settles it on its own. Together they say HCMST's non-exclusive group, both bars, looks more like
troubled relationships and infidelity than like contented consensual non-monogamy.

1. **GSS behavior.** Among currently married men with 30+ lifetime female partners (the top decile in both GSS and
   HCMST), 9.0% had 2+ partners in the past year, against 2.0% of other married men. That figure covers cheaters and
   open marriages together. If HCMST's one-sided group (7.9% of top-decile men) were all cheaters, they would account
   for nearly all of that, leaving little room for the 9.8% "open both ways". So the one-sided group isn't all
   cheating, though expectations (HCMST) and past-year behavior (GSS) don't map one to one.
2. **GSS attitudes (chart 3, C).** Of married men with 2+ partners in the past year (n=89), 51% say extramarital sex
   is "always wrong" and only 6% "not wrong at all". Men in agreed open marriages should rarely say "always wrong",
   so most past-year outside sex by married men looks non-consensual.
3. **GSS ever-cheated.** 43% of ever-married men with 30+ partners report ever having sex outside the marriage (17%
   of other men). Ever-cheaters have been divorced or separated far more often: 59% vs. 33%. Allen & Atkins (2012,
   *Journal of Family Issues*, GSS 1991–2008) find more than half of those reporting extramarital sex eventually
   divorce.
4. **Women's mirror answers (HCMST).** 2.1% of men say "I won't be exclusive, she will"; 1.7% of women (different
   couples) say "I'm exclusive, he isn't." Much of men's one-sided non-exclusivity is therefore known to or suspected
   by the partner, which argues against reading the gray bars as mostly *secret* cheating. Known isn't the same as
   agreed to. Groups are 13 men and 7 women.
5. **Relationship quality (chart 3, A).** 52% of monogamous people in man–woman couples rate the relationship
   "excellent", against 9% of open-both-ways and 14% of one-sided. The two non-exclusive groups also look alike on
   online flirting with others and sex frequency with the partner.
6. **Breakups (chart 3, B).** 32% of people who in 2020 expected their partner to have other partners had broken up
   by 2022 (n=24), against 3% of everyone else. Wave 2 didn't ask about the respondent's own exclusivity, so this
   mixes consensual arrangements with suspected cheating.

## Literature: CNM vs. monogamy

- **Convenience samples find no satisfaction gap.** Anderson et al. (2025, *Journal of Sex Research*) meta-analyze
  35 studies (about 24,500 people) and find no difference in relationship or sexual satisfaction between monogamous
  and non-monogamous people. Swingers and polyamorists are marginally higher on sexual satisfaction, with no
  differences by agreement type. Conley et al. (2017, *Perspectives on Psychological Science*) find the same in a
  2,124-person online sample. These studies mostly recruit people who identify as CNM, often through CNM
  communities: people for whom the arrangement is working.
- **Probability samples find lower satisfaction.** Levine et al. (2018, *Archives of Sexual Behavior*, NSSHB 2012):
  4% open, 8% non-consensual non-monogamy, and both groups report lower relationship satisfaction than monogamous
  people. HCMST agrees. Fairbrother et al. (2019, Canada, n=2,003) find no difference, so the probability-sample
  evidence is mixed.
- **Breakups.** No longitudinal study comparing dissolution in CNM vs. monogamous couples turned up. Cross-sectional
  reviews report similar relationship longevity. Infidelity is the most commonly cited cause of divorce, and
  extramarital sex predicts later divorce (Allen & Atkins 2012), though it is partly a symptom of an already failing
  marriage.
- **The gap between the two kinds of sample is itself informative.** Survey questions about non-exclusivity in
  general-population samples catch self-identified CNM, tolerated affairs and failing relationships alike. Self-selected
  CNM samples catch only the first.

## Monte Carlo: putting numbers on it (rigor-kit Working run, 2026-12-13)

Run folder: `runs/2026-12-13-cnm-montecarlo/` (task card, assumptions register, claims ledger, tests, sensitivity,
and an external review by Gemini `gemini-4-neon`: rework twice, then pass). 200,000 draws, seed 20261213. All
ranges are 90% intervals.

Definitions: *real CNM* means both partners openly agreed either may have sex with others. *Basically cheating*
means outside sex, or the expectation of it, that both haven't agreed to: secret affairs, tolerated affairs, and
"we both stray and don't discuss it". *Happy* means both partners rate the relationship "excellent". The *benchmark
couple* has sex 3+ times a week.

Per 100 partnered men with 30+ lifetime partners:

| | Main route (GSS attitudes) | Second route (NSSHB, Levine et al. 2018) |
| --- | --- | --- |
| Say they expect exclusivity | 83 (73-92) | same data |
| ...of whom hiding cheating (assumed 40-80% of cheaters hide it) | 12 (4-38) | 13 (5-28) |
| Openly non-exclusive and basically cheating | 8.6 (2.6-19.5) | 8.4 (3.6-14.9) |
| In something consensual | 7.4 (0.1-16.7) | 8.3 (3.6-14.8) |
| In a happy, sex-rich open relationship | 0.4 (0.0-1.0) | 0.4 (0.2-0.9) |

- **About half of the openly non-exclusive group is basically cheating:** 53% (21-99%), or 51% (34-65%) by the
  second route. One-sided (gray) about 67%, open both ways (navy) about 41%; that split rests on an assumed ratio.
- **Real CNM couples both happy and having sex 3+ times a week: about 5% (3-9%).** Monogamous couples on the same
  basis: 5.4% (4.1-7.1%). The bar is high for everyone. Among couples who reach 3+ a week, both partners are happy
  in 32% of CNM couples vs 45% of monogamous ones. Only if CNM people are assumed to be much more sexually active,
  with no happiness penalty, does the CNM figure rise to 25%.
- **Validation:** the GSS route puts the consensual share of past-year outside sex at 27%, matching NSSHB's 27%
  for straight men's current non-monogamy, which the model is not fitted to.
- **Failed check, reported as a finding:** a mix of NSSHB-like CNM and cheating couples would put 38% of HCMST's
  non-exclusive people at "excellent"; HCMST observes 12%. Many of these relationships look like they're coming
  apart, which also fits the 32% two-year breakup rate.
- **Not measured anywhere here:** CNM couples' total sex frequency, and how many cheaters hide it from a survey.
  The largest single driver of the cheating share is the GSS disapproval figure (n=89).

## Breakups: true CNM vs basically cheating (GSS panels, 2026-12-15)

GSS panels (2006, 2008, 2010, 2020) follow married people across waves two years apart. 21% of those with 2+
past-year partners were divorced or separated at the next wave, vs 3.8% of those with 0-1 (HCMST: 32% vs 3%). Among
those with outside partners, people who accept extramarital sex split 15% (3 of 20), people who condemn it 25%
(9 of 36). Separating these into true CNM and cheating with the Monte Carlo's assumptions (5-40% of CNM people and
66-90% of cheaters condemn it) gives about 10% (0-44%) for true CNM and 28% (14-45%) for cheating; cheating is
higher in 78% of draws. Only 56 transitions have outside partners and 30% of draws hit a bound, so the CNM figure is
barely identified. HCMST can't do this cut: wave 2 asked only whether the partner was expected to be exclusive.

## Partner-sex frequency by arrangement (HCMST 2022)

84% of the 13 open-both-ways men report sex with their partner once a month or less, vs 38% of monogamous men (90%
range 60-100%). One-sided men (40%) look like monogamous men, and the 5 open-both-ways women report more partner sex,
not less. An earlier quick table gave medians of 0.25 / 0.25 / 0.62 per week for one-sided / open both ways /
monogamous men; with the sex-frequency answer required the one-sided median is 0.625, the same as monogamous men.

## Which comes first, low partner sex or non-exclusivity? (HCMST panel, 2026-12-15)

Script: `cnm_timing_chart.py`. Among men who expected their partner to be exclusive in 2020 and stayed with the same
partner, 3.2% of those with low partner sex (once a month or less) in 2017 were non-exclusive by 2022, vs 1.1% of the
rest (6 of 210 vs 3 of 340); using 2020 sex, 2.1% vs 1.6%. Only 9 men switched, so this can't tell a 3x effect from
none. Men non-exclusive in 2022 already reported more low sex in 2017 (43% vs 32%), and the gap grew to 34 points by
2022 (73% vs 39%): consistent with low sex both preceding non-exclusivity and deepening after it. HCMST didn't ask
about exclusivity in 2017, so "earlier" isn't guaranteed to mean "before". The GSS panels can't test this (only the
2006-08 panel repeated the sex items: 487 married people, 2 new cases of outside partners). Literature: Previti &
Amato (2004, 17-year panel, N=1,475) find infidelity is both a cause and a consequence of declining marital quality.

## How many CNM couples are healthy? (2026-12-16)

Script: `cnm_healthy_cnm.py`. "Healthy" = looks like an average monogamous couple on happiness and sex. Two routes:
HCMST profile matching (7.9% of the openly non-exclusive vs 36.7% of monogamous people rate the relationship
excellent and have partner sex more than monthly; converted to a share of CNM couples) gives 43% (90% range
13-98%); Levine et al. 2018's happiness gaps (open relationships sit about two-thirds of the way from monogamous to
cheating couples) give 32% (0-81%). Pooled: about 38% (0-90%). A breakup route failed: exclusive couples rating their
relationship fair or poor in 2020 split only 9% of the time by 2022, far below the non-exclusive group's 32%, so the
data has no "troubled" rate that separates a healthy group. Healthy CNM couples modeled with monogamous-level
happiness and partner sex plus outside sex reach about 7 in 100 (5-10) happy and 3+ a week, vs about 5 for
monogamous couples: frequent sex is rare for everyone, so happiness alone moves the count little. Consistency: with
38% healthy, the troubled 62% must sit about 0.45 SD below monogamous couples, close to Levine's cheating couples.

## Kids and women's willingness (flowchart evidence, 2026-12-16)

Script: `cnm_flowchart.py`. No study found measures desire for children by relationship style; Moors, Gesselman &
Garcia (2021) say they didn't measure parenthood. In HCMST 2022 (ages 25-49), 53% of non-exclusive vs 51% of
monogamous respondents have children under 18 at home (weighted; age- and sex-adjusted odds ratio 0.72, 95% CI
0.34-1.5); this measures having kids, not wanting them, and the non-exclusive group is mostly cheating or troubled
couples. Polyamory community surveys find many parents (a Canadian 2016 survey: 23% living full-time with a child; a
3Fun app survey 2024: 56% parents; both self-selected). The kids step in the flowchart is a judgment call.
Women: 1.4% of partnered women in HCMST 2022 are in open-both-ways relationships (6 of 544, weighted). Moors et al.
report 16.8% of single US adults express some desire for polyamory (would consider, want to try, fantasize, or only
consider), with men about 3x as likely as women (OR 2.97); solving for the 57.9% women share gives roughly 10% of
single women and 26% of single men (approximate: the OR is adjusted).
Flowchart steps added later: "Is the only problem the sex?" rests on the healthy-CNM consistency check (troubled CNM
couples about as unhappy as cheating couples) and the HCMST breakup contrast; it is an inference, not a test of CNM
rescuing bad relationships. The jealousy step uses Moors et al. 2021's reasons among single adults who had tried
polyamory; the items are not exclusive, and "emotional side effects" is broader than jealousy. The kids step was
dropped because HCMST shows no difference in children at home.

## Who answers the exclusivity questions (2026-12-16)

HCMST interviews one person per couple. Both items are that person's answers about the same named partner ("Do YOU
expect to have sex only with [partner]?" and "Do you expect [partner] to have sexual activity only with you?"), asked
only of respondents with a spouse or main romantic partner, so roommates never enter. The partner is not
interviewed, so the partner's own view can't be checked. Co-residence differs a lot: among man-woman couples in 2022,
40% of open-both-ways respondents (n=20) live with their partner and 44% are married, vs 90% and 79% of monogamous
respondents (n=1,155), weighted. Living apart is inferred from the questions asked only of non-cohabiting couples.

## Him open vs her open (2026-12-16)

Script: `cnm_who_open_chart.py`. Man-woman couples in HCMST 2022 split by who is expected to have sex with others:
him only 1.9% of couples (n=20), her only 0.7% (n=8), both 1.9% (n=20). With 8 "her only" respondents, none of the
differences between the open groups is reliable; only the gap between each open group and monogamous couples is. Both
answers come from one partner, and who answers differs by group (13 of the 20 "him only" reports come from men, 6 of the
8 "her only" from women), so reporting style is mixed in with the arrangement. The breakup panel uses the 2020 wave,
which asked only about the partner: "she's open" there means a man reported she was open (his own status unknown),
3 of 10 split by 2022, vs 3 of 12 when a woman reported he was open.

## Split-up rates by who is open, and dead bedrooms (2026-12-16)

Script: `cnm_who_open_chart.py` (single `cnm_who_open_splits`). 2020 -> 2022 breakups, man-woman couples. The 2020 wave
asked only whether the partner is exclusive, so types are "he's open" (reported by her, 3 of 12 split) and "she's open"
(reported by him, 3 of 10); "both open" can't be separated. Monogamous comparisons are directly standardized to the
open couples' age bands (<35, 35-49, 50-64, 65+): all monogamous 3.2% (raw 3.0%), dead bedroom (partner exclusive, sex
monthly or less in 2020) 2.2% (raw 1.7%). Correction (same day): an earlier draft said dead bedrooms don't raise breakup risk in HCMST. That held only
when married and dating couples were pooled. Among married couples, 2017 sex frequency once a month or less, split by
2022, weighted logit: raw OR 1.36 (0.79-2.34), adjusted for age and age squared OR 2.51 (1.38-4.58), n = 904, 55
splits; this matches NSFH's 2.6x. Under 45 the married effect is weaker and imprecise here (13% vs 10.5%, 9 of 58 vs
18 of 188; adjusted OR 1.50, 0.59-3.81). Two reasons HCMST understates it: its lowest answer, "once a month or less",
holds 23% of married people under 45 (NSFH's zero-sex group is about 5%), so most of the bin isn't sexless; and
dating couples split for many other reasons. Pooling all partnered couples gives OR 1.07 after age adjustment.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `cnm_charts.py`

```python
"""Who is in a non-monogamous relationship, and how much of the high-body-count tail they make up.

Method
------
Data 1: How Couples Meet and Stay Together (HCMST) 2017-2022, v2.2 (Rosenfeld, Thomas & Hausen; Stanford),
wave 3 (2022 interview; wave 2 was 2020). Ipsos KnowledgePanel probability sample of US adults. Estimates use the wave-3 combined
weight (w3_combo_weight). Sample: men in a man-woman couple (w3_ppgender == 1, w3_same_sex_couple == 0) who
answered both exclusivity items:
  w3_monogamy   "Do YOU expect to have sex only with [partner]?"
  w3_p_monogamy "Do you expect [partner] to have sexual activity only with you?"
Classification:
  mutual (open both ways): no to both, i.e. neither partner is expected to be exclusive. This is the stricter
      consensual non-monogamy (CNM) measure.
  one-sided: no to exactly one. Mostly "I won't be exclusive, but she will" (13 of 15 men), which can be cheating
      or an unequal arrangement; the survey cannot tell consent apart.
Lifetime sexual partners = w3_past_partners_gender_1 + w3_past_partners_gender_2 (female + male partners; missing
only if both are missing). The top decile of men on lifetime partners, by weighted quantile, starts at 30.
Education: BA or higher (w3_ppeducat == 4) vs. less. Age: w3_ppage at the 2022 interview.
Whiskers in chart 2 panel B are 90% bootstrap intervals for the total (mutual + one-sided) share, from 2,000
resamples of respondents, with weights carried along.

Data 2: Aella's Big Kink Survey, public stratified subsample (15,511 rows of ~980k; ages 14-32 in this file).
Respondents under 18 are dropped. "Preferred relationship style" was released with Middle and Poly merged into
"Not monogamous". The survey has no direct libido item; "How horny have you been in the last 24 hours?" (four
levels) is the libido proxy. Biological sex is biomale. Unweighted (an opt-in internet sample).

Chart 3 (cnm_quality): three checks on how much of the non-exclusive group is consensual.
  A: HCMST wave 3, men and women in man-woman couples pooled (both exclusivity items answered): weighted share rating
     the relationship "excellent" (w3_rel_qual == 1 on a 5-point scale), by monogamous / open both ways / one-sided
     (either direction). 90% bootstrap intervals.
  B: HCMST prospective: respondents in man-woman couples at wave 2 (2020) who answered w2_p_monogamy ("Do you expect
     [partner] to have sexual activity only with you?"; wave 2 did not ask about the respondent's own exclusivity),
     followed into wave 3 (2022). Breakup = w3_relationship_end_combo in (divorce, separation/breakup); a partner's
     death is not a breakup. Weighted by w2_combo_weight, 90% bootstrap intervals.
  C: GSS 2000-2024, currently married men with no male partners since 18: XMARSEX ("a married person having sexual
     relations with someone other than the marriage partner" is always / almost always / sometimes / not wrong at all),
     for men with 2+ sex partners in the past 12 months (PARTNERS >= 2, a proxy for outside sex in the past year) vs.
     0-1. Weighted by WTSSPS (WTSSALL where missing). Men in open marriages should rarely call it "always wrong", so
     this bounds how much past-year outside sex is consensual.

Purpose: a reader argued that CNM people make up a disproportionate share of high-libido, high-body-count men.
This checks that against a probability sample (HCMST) and against Aella's survey for the libido link.

Writes ~/Desktop/Recent Projects/Substack Notes/cnm_who_wm.png, cnm_body_count_wm.png and cnm_quality_wm.png, the unwatermarked
originals under Unwatermarked graphs/, and cnm_results.csv plus cnm_quality_results.csv next to this script.

Run: uv run --with matplotlib,pillow,fonttools,pandas,pyarrow python notebooks/cnm/cnm_charts.py
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
DATA = HERE.parent / "us_public_data"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
W = "w3_combo_weight"
ONE_SIDED = "#b9b7b0"
rng = np.random.default_rng(20261213)

# ---------------------------------------------------------------- HCMST
h = pd.read_stata(DATA / "hcmst" / "hcmst_2017_2022_v2.2.dta", convert_categoricals=False)
h = h[(h.w3_ppgender == 1) & (h.w3_same_sex_couple == 0)
      & h.w3_monogamy.notna() & h.w3_p_monogamy.notna()].copy()
a, b = h.w3_past_partners_gender_1, h.w3_past_partners_gender_2
h["np"] = a.fillna(0) + b.fillna(0)
h.loc[a.isna() & b.isna(), "np"] = np.nan
h["mutual"] = ((h.w3_monogamy == 0) & (h.w3_p_monogamy == 0)).astype(float)
h["one"] = ((h.w3_monogamy == 0) ^ (h.w3_p_monogamy == 0)).astype(float)
h["any"] = h.mutual + h.one


def shares(g):
    w = g[W]
    return pd.Series({"n": len(g), "n_cnm": int(g["any"].sum()),
                      "mutual": np.average(g.mutual, weights=w) * 100,
                      "one": np.average(g.one, weights=w) * 100})


def boot_any(g, reps=2000):
    v, w = g["any"].to_numpy(), g[W].to_numpy()
    idx = rng.integers(0, len(g), (reps, len(g)))
    return np.percentile((v[idx] * w[idx]).sum(1) / w[idx].sum(1) * 100, [5, 95])


rows = []
edu = h.groupby(np.where(h.w3_ppeducat == 4, "BA or higher", "No BA")).apply(shares).loc[["No BA", "BA or higher"]]
age = h.groupby(pd.cut(h.w3_ppage, [17, 34, 49, 64, 120], labels=["18–34", "35–49", "50–64", "65+"]),
                observed=True).apply(shares)
hp = h[h.np.notna()]
s = hp.sort_values("np")
cw = s[W].cumsum() / s[W].sum()
P90 = s.np[cw >= 0.9].iloc[0]
bins = pd.cut(hp.np, [-1, 2, 9, 29, 10_000], labels=["0–2", "3–9", "10–29", "30+"])
bc = hp.groupby(bins, observed=True).apply(shares)
top = hp.np >= P90
td = pd.DataFrame({"Top 10%\n(30+ partners)": shares(hp[top]), "Other 90%": shares(hp[~top])}).T
ci = {"Top 10%\n(30+ partners)": boot_any(hp[top]), "Other 90%": boot_any(hp[~top])}

# ---------------------------------------------------------------- Aella BKS
k = pd.read_parquet(DATA / "Aella kink survey" / "BKSPublic.parquet")
R = "Personally, your preferred relationship style is: (4jib23m)"
HZ = "How horny have you been in the last 24 hours? (2hyrmvh)"
LEV = ["Not horny at all", "A little horny", "Moderately horny", "Real horny"]
k = k[k[R].isin(["Monogamous", "Not monogamous"]) & k[HZ].isin(LEV) & (k.age != "14-17")].copy()
k["nm"] = (k[R] == "Not monogamous") * 100.0
ak = k.groupby(["biomale", HZ]).nm.agg(["mean", "size"]).unstack(0)

for name, df in [("education", edu), ("age", age), ("partners", bc), ("top_decile", td)]:
    for lab, r in df.iterrows():
        rows.append(dict(panel=name, group=str(lab).replace("\n", " "), **r.to_dict()))
for lev in LEV:
    for sx, nm in [(1.0, "men"), (0.0, "women")]:
        rows.append(dict(panel="aella_horny", group=f"{nm}: {lev}", n=ak[("size", sx)][lev],
                         pref_nonmono=ak[("mean", sx)][lev]))
pd.DataFrame(rows).round(2).to_csv(HERE / "cnm_results.csv", index=False)

# ---------------------------------------------------------------- Chart 3 data: quality, breakups, attitudes
hh = pd.read_stata(DATA / "hcmst" / "hcmst_2017_2022_v2.2.dta", convert_categoricals=False)


def wshare(v, w, reps=2000):
    v, w = np.asarray(v, float), np.asarray(w, float)
    idx = rng.integers(0, len(v), (reps, len(v)))
    lo, hi = np.percentile((v[idx] * w[idx]).sum(1) / w[idx].sum(1) * 100, [5, 95])
    return np.average(v, weights=w) * 100, lo, hi, len(v)


q = hh[(hh.w3_same_sex_couple == 0) & hh.w3_monogamy.notna() & hh.w3_p_monogamy.notna() & hh.w3_rel_qual.notna()].copy()
q["cat"] = np.select([(q.w3_monogamy == 0) & (q.w3_p_monogamy == 0), (q.w3_monogamy == 0) | (q.w3_p_monogamy == 0)],
                     ["Open both ways", "One-sided"], "Monogamous")
QC = ["Monogamous", "Open both ways", "One-sided"]
qa = {c: wshare(q[q.cat == c].w3_rel_qual == 1, q[q.cat == c][W]) for c in QC}

f = hh[(hh.w2_same_sex_couple == 0) & hh.w2_p_monogamy.isin([1, 2])].copy()
f = f[f.w3_relationship_end_combo.notna() | f.w3_monogamy.notna() | f.w3_rel_qual.notna()]
f["ended"] = f.w3_relationship_end_combo.isin([1, 2])
QB = {"Expects partner\nto be exclusive": 1, "Expects partner\nto have others": 2}
qb = {k: wshare(f[f.w2_p_monogamy == v].ended, f[f.w2_p_monogamy == v].w2_combo_weight) for k, v in QB.items()}

g = pd.read_stata(DATA / "gss7224_r2.dta", convert_categoricals=False,
                  columns=["year", "sex", "marital", "nummen", "partners", "xmarsex", "wtssall", "wtssps"])
g = g[(g.sex == 1) & (g.year >= 2000) & (g.marital == 1) & ((g.nummen == 0) | g.nummen.isna())
      & g.partners.between(0, 8) & g.xmarsex.between(1, 4)].copy()
g["w"] = g.wtssps.fillna(g.wtssall)
XL = ["Always wrong", "Almost always", "Sometimes", "Not wrong at all"]
QG = {"2+ partners\nin past year": g[g.partners >= 2], "0–1 partners\nin past year": g[g.partners < 2]}
qc = {k: [np.average(x.xmarsex == i, weights=x.w) * 100 for i in (1, 2, 3, 4)] + [len(x)] for k, x in QG.items()}

out = [dict(panel="A_rel_excellent", group=k, share=v[0], lo=v[1], hi=v[2], n=v[3]) for k, v in qa.items()]
out += [dict(panel="B_breakup_2020_2022", group=k.replace("\n", " "), share=v[0], lo=v[1], hi=v[2], n=v[3])
        for k, v in qb.items()]
out += [dict(panel="C_gss_xmarsex", group=f"{k.replace(chr(10), ' ')}: {lab}", share=v[i], n=v[4])
        for k, v in qc.items() for i, lab in enumerate(XL)]
pd.DataFrame(out).round(2).to_csv(HERE / "cnm_quality_results.csv", index=False)

# ---------------------------------------------------------------- charts
pb.apply()


def stacked(ax, df, xlabels, mutual_col, one_col, top_note=True):
    x = np.arange(len(df))
    ax.bar(x, df.mutual, color=mutual_col, width=0.66)
    ax.bar(x, df.one, bottom=df.mutual, color=one_col, width=0.66)
    if top_note:
        for i, (_, r) in enumerate(df.iterrows()):
            ax.text(i, r.mutual + r.one + 0.35, f"{r.mutual + r.one:.1f}%", ha="center", va="bottom",
                    fontsize=10.5, fontweight=700, color=pb.INK)
            ax.text(i, -0.25, f"n={int(r.n)}", ha="center", va="top", fontsize=8.5, color=pb.MUTED)
    ax.set_xticks(x, xlabels)
    ax.tick_params(axis="x", length=0, pad=16)
    ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")


def head(fig, title, sub):
    fig.text(0.04, 0.945, title, fontsize=17, fontweight=700, color=pb.INK)
    fig.text(0.04, 0.903, sub, fontsize=11, color=pb.INK2, va="top", linespacing=1.4)


def legend(ax, x, y, c1, c2):
    for i, (c, t) in enumerate([(c1, "Open both ways"), (c2, "One-sided (mostly “me not, her yes”)")]):
        ax.add_patch(plt.Rectangle((x, y - i * 0.075), 0.03, 0.045, color=c, transform=ax.transAxes, clip_on=False))
        ax.text(x + 0.045, y - i * 0.075 + 0.022, t, transform=ax.transAxes, fontsize=9.5, color=pb.INK2, va="center")


def save(fig, stem):
    out = NOTES / "Unwatermarked graphs" / f"{stem}.png"
    wm = NOTES / f"{stem}_wm.png"
    fig.savefig(out, dpi=200, facecolor=pb.SURFACE)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)],
                   check=True)
    print("wrote", wm)


# Chart 1: who
fig, axs = plt.subplots(1, 3, figsize=(15, 6.4), gridspec_kw=dict(width_ratios=[2, 4, 4.6], wspace=0.28))
fig.subplots_adjust(left=0.05, right=0.98, top=0.76, bottom=0.17)
head(fig, "Non-monogamy is rarest among degree-holders and peaks in mid-life",
     "Men in man–woman couples, HCMST 2022 (A, B): share not expecting sexual exclusivity in their relationship.\n"
     "Aella's Big Kink Survey, adults 18–32 (C): share preferring a non-monogamous relationship style.")
ax = axs[0]
stacked(ax, edu, ["No BA", "BA+"], pb.NAVY, ONE_SIDED)
drop = 1 - edu["mutual"].add(edu["one"])["BA or higher"] / edu["mutual"].add(edu["one"])["No BA"]
ax.set_title("A  By education", loc="left", fontsize=12.5, fontweight=700, pad=12)
ax.text(0.68, 5.4, f"−{drop:.0%}", ha="center", fontsize=15, fontweight=700, color=pb.RED)
ax.set_ylim(0, 11)
ax = axs[1]
stacked(ax, age, list(age.index), pb.NAVY, ONE_SIDED)
ax.set_title("B  By age", loc="left", fontsize=12.5, fontweight=700, pad=12)
ax.set_ylim(0, 11)
legend(ax, 0.48, 0.93, pb.NAVY, ONE_SIDED)
ax = axs[2]
x = np.arange(len(LEV))
for off, sx, col, lab in [(-0.2, 1.0, pb.NAVY, "Men"), (0.2, 0.0, pb.GRAYS[0], "Women")]:
    v = ak[("mean", sx)][LEV]
    ax.bar(x + off, v, width=0.38, color=col)
    for xi, vi in zip(x + off, v):
        ax.text(xi, vi + 0.5, f"{vi:.0f}%", ha="center", va="bottom", fontsize=9.5, fontweight=700, color=pb.INK)
ax.set_xticks(x, ["Not at all", "A little", "Moderately", "Real horny"])
ax.tick_params(axis="x", length=0)
ax.set_xlabel("Horny in the last 24 hours (libido proxy)", fontsize=10, color=pb.INK2)
ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
ax.set_ylim(0, 42)
for i, (c, t) in enumerate([(pb.NAVY, "Men"), (pb.GRAYS[0], "Women")]):
    ax.add_patch(plt.Rectangle((0.03, 0.93 - i * 0.075), 0.03, 0.045, color=c, transform=ax.transAxes, clip_on=False))
    ax.text(0.075, 0.952 - i * 0.075, t, transform=ax.transAxes, fontsize=9.5, color=pb.INK2, va="center")
ax.set_title("C  Hornier men lean non-monogamous; women don't", loc="left", fontsize=12.5, fontweight=700, pad=12)
fig.text(0.04, 0.035,
         "Sources: HCMST 2017–2022 v2.2, wave 3 (Rosenfeld, Thomas & Hausen), weighted; Aella Big Kink Survey public "
         "subsample, unweighted opt-in sample; “not monogamous” merges middle and poly preferences.\n"
         "A and B: “open both ways” = neither partner expected to be exclusive; one-sided = only one is. Survey items "
         "ask about expectations, so one-sided answers can include planned cheating.",
         fontsize=8.5, color=pb.MUTED, va="bottom", linespacing=1.5)
save(fig, "cnm_who")

import singles  # noqa: E402

legend(axs[0], 0.03, 0.97, pb.NAVY, ONE_SIDED)
singles.export(fig, axs[0], "cnm_education", f"Non-monogamy is {drop:.0%} lower among men with a degree",
               "Share of men in man–woman couples not expecting sexual exclusivity, by education. HCMST 2022.",
               "Source: How Couples Meet and Stay Together 2017–2022 v2.2, wave 3 (2022), weighted; men in man–woman couples. Open both ways = neither partner expected to be exclusive; one-sided = only one is. Survey items ask about expectations, so one-sided answers can include planned cheating.", size=(6.5, 6.4), left=0.13, right=0.95)
singles.export(fig, axs[1], "cnm_age", "Non-monogamy peaks in mid-life and is near zero after 65",
               "Share of men in man–woman couples not expecting sexual exclusivity, by age. HCMST 2022.",
               "Source: How Couples Meet and Stay Together 2017–2022 v2.2, wave 3 (2022), weighted; men in man–woman couples. Open both ways = neither partner expected to be exclusive; one-sided = only one is. Survey items ask about expectations, so one-sided answers can include planned cheating." + " The 18–34 group has only 54 men.", size=(8, 6.4))
singles.export(fig, axs[2], "cnm_libido", "Hornier men lean non-monogamous; women don't",
               "Share preferring a non-monogamous relationship style, by how horny they've been in the last 24 hours "
               "(a libido proxy). Aella's Big Kink Survey, adults 18–32.",
               "Source: Aella Big Kink Survey public subsample, unweighted opt-in sample; “not monogamous” merges middle "
               "and poly preferences. The public file has no libido item, so recent horniness stands in.",
               size=(8.5, 6.4), panel_title="Prefer non-monogamy")

# Chart 2: body count
fig, axs = plt.subplots(1, 2, figsize=(13, 6.4), gridspec_kw=dict(width_ratios=[6, 2.6], wspace=0.22))
fig.subplots_adjust(left=0.06, right=0.97, top=0.76, bottom=0.2)
t_tot = td.mutual + td.one
head(fig, f"Men with 30+ partners are about {td.mutual.iloc[0] / td.mutual.iloc[1]:.0f}x as likely to be in an open relationship",
     "Men in man–woman couples, HCMST 2022: share not expecting sexual exclusivity, by lifetime sexual partners.\n"
     "Only about half of it is open both ways; the rest is one-sided, mostly men who expect only their partner to be exclusive.")
ax = axs[0]
stacked(ax, bc, list(bc.index), pb.NAVY, ONE_SIDED)
ax.set_xlabel("Lifetime sexual partners", fontsize=10.5, color=pb.INK2, labelpad=4)
ax.set_title("A  By lifetime partners", loc="left", fontsize=12.5, fontweight=700, pad=12)
ax.set_ylim(0, 20)
legend(ax, 0.03, 0.93, pb.NAVY, ONE_SIDED)
ax = axs[1]
xs = np.arange(2)
ax.bar(xs, td.mutual, color=[pb.RED, pb.GRAYS[1]], width=0.62)
ax.bar(xs, td.one, bottom=td.mutual, color=[pb.MUTE, ONE_SIDED], width=0.62)
for i, lab in enumerate(td.index):
    lo, hi = ci[lab]
    ax.plot([i + 0.38] * 2, [lo, hi], color=pb.INK2, lw=1.1)
    ax.text(i, t_tot.iloc[i] + 0.5, f"{t_tot.iloc[i]:.1f}%", ha="center", va="bottom", fontsize=11, fontweight=700,
            color=pb.INK)
    ax.text(i, td.mutual.iloc[i] / 2, f"{td.mutual.iloc[i]:.1f}%", ha="center", va="center", fontsize=9.5,
            fontweight=700, color="white")
    ax.text(i, -0.3, f"n={int(td.n.iloc[i])}", ha="center", va="top", fontsize=8.5, color=pb.MUTED)
ax.set_xticks(xs, list(td.index))
ax.tick_params(axis="x", length=0, pad=16)
ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
ax.set_ylim(0, 32)
ax.set_title("B  Top decile vs. the rest", loc="left", fontsize=12.5, fontweight=700, pad=12)
fig.text(0.04, 0.035,
         "Source: How Couples Meet and Stay Together 2017–2022 v2.2, wave 3 (2022), weighted. Partners = lifetime female "
         "plus male partners. Top decile cut (30+) is the weighted 90th percentile among these men.\n"
         "Whiskers: 90% bootstrap interval for the total. Inside labels: open both ways. Current arrangements only; "
         "“ever been non-monogamous” rates run about five times higher in other surveys.",
         fontsize=8.5, color=pb.MUTED, va="bottom", linespacing=1.5)
save(fig, "cnm_body_count")

singles.export(fig, axs[0], "cnm_partners", "The more lifetime partners, the more often men aren't exclusive",
               "Share of men in man–woman couples not expecting sexual exclusivity, by lifetime sexual partners. "
               "HCMST 2022.", "Source: How Couples Meet and Stay Together 2017–2022 v2.2, wave 3 (2022), weighted; men in man–woman couples. Open both ways = neither partner expected to be exclusive; one-sided = only one is. Survey items ask about expectations, so one-sided answers can include planned cheating." + " Partners = lifetime female plus male partners.", size=(8.5, 6.4))
singles.export(fig, axs[1], "cnm_top_decile",
               f"Men with 30+ partners are about {td.mutual.iloc[0] / td.mutual.iloc[1]:.0f}x as likely to be in an "
               "open relationship", "Share not expecting sexual exclusivity: the top 10% of men by lifetime partners vs "
               "the other 90%. Red: open both ways; light: one-sided. HCMST 2022.",
               "Source: How Couples Meet and Stay Together 2017–2022 v2.2, wave 3 (2022), weighted; men in man–woman couples. Open both ways = neither partner expected to be exclusive; one-sided = only one is. Survey items ask about expectations, so one-sided answers can include planned cheating." + " Whiskers: 90% bootstrap interval for the total. 66 men in the top decile.", size=(6.5, 6.6),
               left=0.15, right=0.93, xlab_room=0.95)

print(edu.round(2), age.round(2), bc.round(2), td.round(2), ci, ak.round(1), sep="\n\n")

# ---------------------------------------------------------------- Chart 3 plot
fig, axs = plt.subplots(1, 3, figsize=(15, 6.4), gridspec_kw=dict(width_ratios=[3, 2.4, 4.2], wspace=0.3))
fig.subplots_adjust(left=0.05, right=0.98, top=0.76, bottom=0.17)
head(fig, "Non-exclusive couples are unhappier and split far more; most married men with outside partners call it wrong",
     "HCMST (A, B): people in man–woman couples, weighted. GSS 2000–2024 (C): currently married men, weighted.\n"
     "The pattern fits troubled relationships and cheating better than contented, negotiated non-monogamy.")


def bars(ax, d, cols, ylim, fmt="{:.0f}%"):
    for i, (k, (v, lo, hi, n)) in enumerate(d.items()):
        ax.bar(i, v, color=cols[i], width=0.62)
        ax.plot([i + 0.36] * 2, [lo, hi], color=pb.INK2, lw=1.1)
        ax.text(i, v + ylim * 0.012, fmt.format(v), ha="center", va="bottom", fontsize=11, fontweight=700, color=pb.INK)
        ax.text(i, -ylim * 0.012, f"n={n}", ha="center", va="top", fontsize=8.5, color=pb.MUTED)
    ax.set_xticks(range(len(d)), list(d))
    ax.tick_params(axis="x", length=0, pad=16)
    ax.set_ylim(0, ylim)
    ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")


ax = axs[0]
bars(ax, qa, [pb.NAVY, pb.GRAYS[0], ONE_SIDED], 80)
ax.set_title("A  Rate their relationship “excellent”", loc="left", fontsize=12.5, fontweight=700, pad=12)
ax = axs[1]
bars(ax, qb, [pb.NAVY, pb.RED], 60)
ax.set_title("B  Broke up, 2020 → 2022", loc="left", fontsize=12.5, fontweight=700, pad=12)
ax = axs[2]
XC = [pb.GRAYS[2], pb.GRAYS[1], pb.GRAYS[0], pb.RED]
for j, (k, v) in enumerate(qc.items()):
    left = 0
    for i in range(4):
        ax.barh(j, v[i], left=left, color=XC[i], height=0.55)
        if v[i] >= 4:
            ax.text(left + v[i] / 2, j, f"{v[i]:.0f}%", ha="center", va="center", fontsize=10, fontweight=700,
                    color="white")
        left += v[i]
    ax.text(101, j, f"n={v[4]}", va="center", fontsize=8.5, color=pb.MUTED)
ax.set_yticks(range(2), list(qc))
ax.invert_yaxis()
ax.set_xlim(0, 108)
ax.xaxis.set_major_formatter(lambda v, _: f"{v:.0f}%" if v <= 100 else "")
ax.tick_params(axis="y", length=0)
ax.grid(axis="y", visible=False)
for i, lab in enumerate(XL):
    ax.add_patch(plt.Rectangle((0.0 + i * 0.25, 1.02), 0.025, 0.04, color=XC[i], transform=ax.transAxes, clip_on=False))
    ax.text(0.032 + i * 0.25, 1.04, lab, transform=ax.transAxes, fontsize=9, color=pb.INK2, va="center")
ax.set_title("C  Married men's view of extramarital sex", loc="left", fontsize=12.5, fontweight=700, pad=30)
fig.text(0.04, 0.035,
         "A: HCMST wave 3 (2022), one-sided = only one partner expected to be exclusive, either direction. B: HCMST wave 2 "
         "(2020) asked only whether the partner was expected to be exclusive; breakups by the 2022 interview.\n"
         "C: GSS men with no male partners; 2+ partners in the past year is a proxy for outside sex. Whiskers: 90% "
         "bootstrap intervals. Small groups: read as direction, not precise rates.",
         fontsize=8.5, color=pb.MUTED, va="bottom", linespacing=1.5)
save(fig, "cnm_quality")

k_mono, k_ne = list(qb)
singles.export(fig, axs[0], "cnm_excellent", "Non-exclusive couples rarely rate their relationship excellent",
               f"Share rating their relationship “excellent”: {qa['Monogamous'][0]:.0f}% of monogamous people vs "
               f"{qa['Open both ways'][0]:.0f}% open both ways. HCMST 2022, people in man–woman couples.",
               "Source: How Couples Meet and Stay Together, wave 3 (2022), weighted. One-sided = only one partner expected "
               "to be exclusive, either direction. Whiskers: 90% bootstrap intervals. Small groups: read as direction, "
               "not precise rates.", size=(7, 6.4), left=0.12, xlab_room=0.95)
singles.export(fig, axs[1], "cnm_breakup_hcmst",
               f"People expecting a non-exclusive partner split up {qb[k_ne][0] / qb[k_mono][0]:.0f}x as often",
               "Broke up or divorced between 2020 and 2022, by whether they expected their partner to be exclusive in "
               "2020. HCMST, people in man–woman couples.",
               "Source: How Couples Meet and Stay Together, waves 2 (2020) and 3 (2022), weighted. Wave 2 asked only "
               "whether the partner was expected to be exclusive. A partner's death isn't counted. Whiskers: 90% "
               "bootstrap intervals; only 24 people expected a non-exclusive partner.", size=(6.5, 6.4), left=0.14,
               xlab_room=0.95)
k2 = list(qc)[0]
singles.export(fig, axs[2], "cnm_gss_attitudes",
               f"{qc[k2][0] + qc[k2][1]:.0f}% of married men with outside partners call extramarital sex wrong",
               "Currently married men's view of extramarital sex, by number of sex partners in the past year. "
               "GSS 2000–2024.",
               "Source: General Social Survey 2000–2024, weighted; men with no male partners. 2+ partners in the past "
               "year is a proxy for outside sex. Newlyweds' premarital partners also count.", size=(8.5, 5.6),
               left=0.2, right=0.93, title_room=0.95, xlab_room=0.5)
print(qa, qb, qc, sep="\n")
```

### `inputs.py`

```python
"""Observed inputs for the CNM Monte Carlo, computed from HCMST 2017-2022 v2.2 and the GSS 1972-2024 R2 file.

Writes inputs.json (point values), inputs_boot.npz (bootstrap draws), data-profile.md (data preflight) and small
extracts of the public analysis samples under extracts/, so a reviewer can recompute the observed claims.
Run: uv run --with pandas,numpy python runs/2026-12-13-cnm-montecarlo/inputs.py
"""
import hashlib
import json
from pathlib import Path

import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
DATA = HERE.parents[1] / "notebooks" / "us_public_data"
HCMST = DATA / "hcmst" / "hcmst_2017_2022_v2.2.dta"
GSS = DATA / "gss7224_r2.dta"
B = 4000
rng = np.random.default_rng(1213)
prof = ["# Data profile", "", "Produced by `inputs.py` (same folder). Seed 1213, 4,000 bootstrap resamples of respondents.", ""]


def sha(p, n=2**24):
    with open(p, "rb") as f:
        return hashlib.sha256(f.read(n)).hexdigest()[:16]


def wmean(v, w):
    return float(np.average(np.asarray(v, float), weights=np.asarray(w, float)))


def boot(df, fn, b=B):
    n = len(df)
    return [fn(df.iloc[rng.integers(0, n, n)]) for _ in range(b)]


# ------------------------------------------------------------------ HCMST
h = pd.read_stata(HCMST, convert_categoricals=False)
cols = ["w3_ppgender", "w3_same_sex_couple", "w3_monogamy", "w3_p_monogamy", "w3_past_partners_gender_1",
        "w3_past_partners_gender_2", "w3_rel_qual", "w3_weekly_sex_frequency", "w3_combo_weight"]
prof += ["## HCMST 2017-2022 v2.2", f"File `{HCMST.name}`, first-16MiB sha256 prefix `{sha(HCMST)}`. Producer: Rosenfeld, "
         "Thomas & Hausen, Stanford. Wave 3 fielded 2022 (wave 2 2020, wave 1 2017).",
         f"Rows {len(h)}, columns {h.shape[1]}. Key: respondent (one row per person); `CaseID` duplicates: "
         f"{int(h.CaseID.duplicated().sum()) if 'CaseID' in h else 'n/a'}.", "",
         "| column | dtype | non-missing | min | max |", "| --- | --- | --- | --- | --- |"]
for c in cols:
    s = h[c]
    prof.append(f"| {c} | {s.dtype} | {int(s.notna().sum())} | {s.min():g} | {s.max():g} |")
s = h[cols].dropna(subset=["w3_monogamy"])
prof += ["", "Raw rows (start, middle, end of the analysis sample):", "", "```",
         pd.concat([s.head(4), s.iloc[len(s) // 2:len(s) // 2 + 3], s.tail(3)]).to_string(), "```", ""]

m = h[(h.w3_same_sex_couple == 0) & h.w3_monogamy.notna() & h.w3_p_monogamy.notna()].copy()
a, b = m.w3_past_partners_gender_1, m.w3_past_partners_gender_2
m["np"] = a.fillna(0) + b.fillna(0)
m.loc[a.isna() & b.isna(), "np"] = np.nan
m["navy"] = ((m.w3_monogamy == 0) & (m.w3_p_monogamy == 0)).astype(float)
m["gray"] = ((m.w3_monogamy == 0) ^ (m.w3_p_monogamy == 0)).astype(float)
m["me_not_her_yes"] = ((m.w3_monogamy == 0) & (m.w3_p_monogamy == 1)).astype(float)
m["me_yes_him_not"] = ((m.w3_monogamy == 1) & (m.w3_p_monogamy == 0)).astype(float)
W = "w3_combo_weight"
men = m[m.w3_ppgender == 1]
women = m[m.w3_ppgender == 2]
top = men[men.np >= 30]
prof += [f"Analysis samples: men in man-woman couples answering both items n={len(men)}; with partner count "
         f"n={int(men.np.notna().sum())}; top decile (30+) n={len(top)}; women n={len(women)}.",
         f"Lifetime partners (men): median {men.np.median():g}, p90 {men.np.quantile(.9):g}, max {men.np.max():g} "
         "(top-coded values up to 1000 kept; only the 30+ threshold is used).", ""]

inp, bt = {}, {}
inp["top_navy"] = wmean(top.navy, top[W])
inp["top_gray"] = wmean(top.gray, top[W])
tb = boot(top, lambda d: (wmean(d.navy, d[W]), wmean(d.gray, d[W])))
bt["top_navy_boot"] = [x[0] for x in tb]
bt["top_gray_boot"] = [x[1] for x in tb]
inp["top_n"], inp["top_n_navy"], inp["top_n_gray"] = len(top), int(top.navy.sum()), int(top.gray.sum())

# women's mirror: share of women saying "I'm exclusive, he isn't" over share of men saying "I'm not, she is"
inp["men_me_not_her_yes"] = wmean(men.me_not_her_yes, men[W])
inp["women_me_yes_him_not"] = wmean(women.me_yes_him_not, women[W])
mb = boot(men, lambda d: wmean(d.me_not_her_yes, d[W]))
wb = boot(women, lambda d: wmean(d.me_yes_him_not, d[W]))
bt["mirror_k_boot"] = [w_ / m_ if m_ > 0 else np.nan for w_, m_ in zip(wb, mb)]
inp["mirror_k"] = inp["women_me_yes_him_not"] / inp["men_me_not_her_yes"]
inp["mirror_n_men"], inp["mirror_n_women"] = int(men.me_not_her_yes.sum()), int(women.me_yes_him_not.sum())

# relationship quality and sex frequency, both sexes pooled (man-woman couples)
mq = m[m.w3_rel_qual.notna()]
mono = mq[(mq.navy == 0) & (mq.gray == 0)]
ne = mq[(mq.navy == 1) | (mq.gray == 1)]
inp["mono_excellent"] = wmean(mono.w3_rel_qual == 1, mono[W])
inp["ne_excellent"] = wmean(ne.w3_rel_qual == 1, ne[W])
inp["ne_n"] = len(ne)
bt["ne_excellent_boot"] = boot(ne, lambda d: wmean(d.w3_rel_qual == 1, d[W]))
ms = mono[mono.w3_weekly_sex_frequency.notna()]
inp["mono_3plus"] = wmean(ms.w3_weekly_sex_frequency >= 3, ms[W])
hi = ms[ms.w3_weekly_sex_frequency >= 3]
inp["mono_excellent_given_3plus"] = wmean(hi.w3_rel_qual == 1, hi[W])
inp["mono_n_3plus"] = len(hi)
CATS = [0.25, 0.625, 1.5, 4.5, 8.0]


def cat_weights(d):
    tot = d[W].sum()
    return [float(d[W][d.w3_weekly_sex_frequency.round(3) == c].sum() / tot) for c in CATS]


inp["mono_sexfreq_values"] = CATS
inp["mono_sexfreq_weights"] = cat_weights(ms)
bt["mono_sexfreq_weights_boot"] = boot(ms, cat_weights)
bt["mono_excellent_boot"] = boot(mono, lambda d: wmean(d.w3_rel_qual == 1, d[W]))
bt["mono_excellent_given_3plus_boot"] = boot(hi, lambda d: wmean(d.w3_rel_qual == 1, d[W]))

# independent observed check for bet 1: non-exclusive respondents both "excellent" and 3+/week partner sex
nes = ne[ne.w3_weekly_sex_frequency.notna()]
inp["ne_excellent_and_3plus"] = wmean((nes.w3_rel_qual == 1) & (nes.w3_weekly_sex_frequency >= 3), nes[W])
inp["ne_excellent_and_3plus_n"] = len(nes)
inp["ne_excellent_and_3plus_count"] = int(((nes.w3_rel_qual == 1) & (nes.w3_weekly_sex_frequency >= 3)).sum())
inp["mono_excellent_and_3plus"] = wmean((ms.w3_rel_qual == 1) & (ms.w3_weekly_sex_frequency >= 3), ms[W])

# prospective breakups: wave 2 (2020) partner-exclusivity expectation -> breakup by wave 3 (2022)
f2 = h[(h.w2_same_sex_couple == 0) & h.w2_p_monogamy.isin([1, 2])].copy()
f2 = f2[f2.w3_relationship_end_combo.notna() | f2.w3_monogamy.notna() | f2.w3_rel_qual.notna()]
f2["ended"] = f2.w3_relationship_end_combo.isin([1, 2]).astype(float)
for code, lab in [(1, "excl"), (2, "nonexcl")]:
    x = f2[f2.w2_p_monogamy == code]
    inp[f"breakup_{lab}"] = wmean(x.ended, x.w2_combo_weight)
    inp[f"breakup_{lab}_n"], inp[f"breakup_{lab}_count"] = len(x), int(x.ended.sum())

EX = HERE / "extracts"
EX.mkdir(exist_ok=True)
f2[["w2_ppgender", "w2_p_monogamy", "w3_relationship_end_combo", "ended", "w2_combo_weight"]].to_csv(
    EX / "hcmst_w2_to_w3_breakups.csv", index=False)
prof += ["### Prospective breakups (wave 2, 2020 -> wave 3, 2022)",
         "Value labels from the HCMST v2.2 codebook:",
         "- `w2_p_monogamy` (\"Do you expect [partner] to have sexual activity only with you?\"): 1 = Yes, I expect that "
         "[partner] will only have sex with me; 2 = No, I expect [partner] to have sex with other people besides me. "
         "(Wave 3 recodes the same item 0/1.)",
         "- `w3_relationship_end_combo` (wave 3 reports of relationships ending): 0 = no report of breakup or partner "
         "death; 1 = got divorced; 2 = separated/broke up; 3 = partner died. Breakup = 1 or 2; a partner's death is "
         "not a breakup.",
         f"Sample: wave-2 respondents in man-woman couples (`w2_same_sex_couple` == 0) answering `w2_p_monogamy`, "
         f"followed into wave 3 (any of `w3_relationship_end_combo`, `w3_monogamy`, `w3_rel_qual` non-missing): "
         f"n={len(f2)}. Weight `w2_combo_weight`. Extract: extracts/hcmst_w2_to_w3_breakups.csv.", ""]
m[["w3_ppgender", "w3_monogamy", "w3_p_monogamy", "np", "w3_rel_qual", "w3_weekly_sex_frequency", W]].to_csv(
    EX / "hcmst_w3_man_woman_couples.csv", index=False)
prof += ["Weekly sex frequency with partner (`w3_weekly_sex_frequency`, per week), monogamous: distinct values "
         f"{sorted(ms.w3_weekly_sex_frequency.round(3).unique().tolist())}; weighted share 3+/week "
         f"{inp['mono_3plus']:.3f}.", ""]

# ------------------------------------------------------------------ GSS
g = pd.read_stata(GSS, convert_categoricals=False,
                  columns=["year", "sex", "marital", "nummen", "numwomen", "partners", "xmarsex", "wtssall", "wtssps"])
prof += ["## GSS cumulative 1972-2024 R2", f"File `{GSS.name}`, first-16MiB sha256 prefix `{sha(GSS)}`. NORC.",
         f"Rows read {len(g)} (9 columns). Years {int(g.year.min())}-{int(g.year.max())}.", "",
         "| column | non-missing | min | max |", "| --- | --- | --- | --- |"]
for c in g.columns:
    prof.append(f"| {c} | {int(g[c].notna().sum())} | {g[c].min():g} | {g[c].max():g} |")
g = g[(g.sex == 1) & (g.year >= 2000) & (g.marital == 1) & ((g.nummen == 0) | g.nummen.isna())
      & g.partners.between(0, 8) & g.xmarsex.between(1, 4)].copy()
g["w"] = g.wtssps.fillna(g.wtssall)
act = g[g.partners >= 2]
prof += ["", f"Analysis sample: currently married men 2000-2024, no male partners, PARTNERS 0-8 (9 = 'some, "
         f"number unknown' and missing excluded), XMARSEX 1-4: n={len(g)}; with 2+ past-year partners n={len(act)}.",
         "Rows per year in the 2+ group: " + ", ".join(f"{int(k)}:{v}" for k, v in act.year.value_counts().sort_index().items()),
         "", "Raw rows (2+ group):", "", "```", act.head(6).to_string(), "```", ""]
inp["gss_act_n"] = len(act)
inp["gss_act_disapprove"] = wmean(act.xmarsex <= 2, act.w)
inp["gss_act_not_wrong"] = wmean(act.xmarsex == 4, act.w)
bt["gss_act_disapprove_boot"] = boot(act, lambda d: wmean(d.xmarsex <= 2, d.w))
# benchmark for the hidden-cheating tension: married men with 30+ female partners since 18 and 2+ past-year partners
t30 = g[g.numwomen.between(30, 988)]
inp["gss_top30_married_n"] = len(t30)
inp["gss_top30_married_2plus_pastyear"] = wmean(t30.partners >= 2, t30.w)
prof += [f"Top-decile benchmark: currently married men in this sample with NUMWOMEN 30-988 (989+ = top-code/missing "
         f"excluded): n={len(t30)}; weighted share with 2+ partners in the past year "
         f"{inp['gss_top30_married_2plus_pastyear']:.3f}.", ""]
g[["year", "numwomen", "partners", "xmarsex", "w"]].to_csv(EX / "gss_married_men_2000_2024.csv", index=False)
inp["gss_faithful_disapprove"] = wmean(g[g.partners < 2].xmarsex <= 2, g[g.partners < 2].w)

(HERE / "inputs.json").write_text(json.dumps(inp, indent=1))
np.savez_compressed(HERE / "inputs_boot.npz", **{k: np.asarray(v, float) for k, v in bt.items()})
(HERE / "data-profile.md").write_text("\n".join(prof) + "\n")
print({k: (round(v, 4) if isinstance(v, float) else v) for k, v in inp.items() if not isinstance(v, list)})
```

### `model.py`

```python
"""Monte Carlo: how much HCMST non-exclusivity is consensual, and how many CNM couples beat a matched monogamous one.

Model (see assumptions.md for every input, its range and source):

A. Consensual share among men with actual outside sex (GSS route).
   Among currently married GSS men with 2+ partners in the past year, a share p_dis calls extramarital sex always
   or almost always wrong. That group mixes consensual (C) and cheating (X) men:
       p_dis = s * a_C + (1 - s) * a_X   =>   s = (a_X - p_dis) / (a_X - a_C), clipped to [0, 1]
   where a_C, a_X are the disapproval rates within each class.

B. Convert to the HCMST non-exclusive group. Every consensual man answers "non-exclusive", but a share h of men
   having affairs still says he expects to be exclusive, so they're missing from the HCMST bars. With r the ratio of
   past-year outside-sex rates (consensual / cheating),
       odds(consensual | HCMST non-exclusive) = odds(s) / r / (1 - h).
   Second, independent route: NSSHB 2012 heterosexual men (Levine et al. 2018) report open 3% vs. cheating
   ("supposedly monogamous") 8%; the same 1/(1-h) correction converts it.

C. Split into navy (both not exclusive) and gray (one-sided): navy's consensual odds are m times gray's, solved so
   the weighted mix matches route A's overall share for the top decile.

D. Bet 1, among real CNM couples: P(couple happy and 3+/week total sex)
       = P(total sex >= 3/wk) * min(1, q_C * kappa * lift)
   q_C = Phi(Phi^-1(HCMST monogamous "excellent" share) + d), d the CNM-vs-monogamous shift in SD units;
   kappa = P(partner also excellent | respondent excellent); lift = P(excellent | 3+/wk) / P(excellent).
   Total sex = partner sex (HCMST monogamous distribution times f) + outside sex for the share p_act who are active
   in a given week-average sense, lognormal with median mu_out per week.

E. Per 100 partnered top-decile men: monogamous, cheating-type, consensual, and happy sex-rich CNM (consensual x
   bet 1).

Run: uv run --with numpy,scipy python runs/2026-12-13-cnm-montecarlo/model.py
Writes results.json, sensitivity.csv, draws_summary.csv. Seed 20261213, 200,000 draws.
"""
import csv
import json
from pathlib import Path

import numpy as np
from scipy.stats import norm

HERE = Path(__file__).resolve().parent
N = 200_000
SEED = 20261213

# assumed ranges (low, high); 'log' marks log-uniform. Mirrors assumptions.md.
PRIORS = {
    "a_C": (0.05, 0.40, "lin"),      # consensual outside-sex men calling extramarital sex (almost) always wrong
    "a_X": (0.66, 0.90, "lin"),      # cheaters calling it (almost) always wrong; faithful married men: 0.93
    "r": (0.5, 2.0, "log"),          # past-year outside-sex rate, consensual / cheating
    "h": (0.4, 0.8, "lin"),          # share of men having affairs who still tell HCMST they expect exclusivity
    "m": (1.5, 6.0, "log"),          # navy vs gray odds ratio of being consensual
    "d": (-0.5, 0.0, "lin"),         # happiness shift of real CNM vs monogamous, SD units
    "kappa": (0.55, 0.80, "lin"),    # P(partner excellent | respondent excellent)
    "f": (0.7, 1.2, "lin"),          # CNM partner-sex frequency relative to monogamous
    "p_act": (0.3, 0.7, "lin"),      # share of CNM men with ongoing outside sex
    "mu_out": (0.15, 0.8, "log"),    # median outside-sex frequency per week among the active
    "lift_u": (0.0, 1.0, "lin"),     # lift = 1 + lift_u * (observed monogamous lift - 1)
}
SIGMA_OUT = 0.8
# HCMST w3_sex_frequency answer options, stored as one point each (0.25, 0.625, 1.5, 4.5, 8.0 per week).
# Main ("contiguous"): bins meet at the midpoints of the gaps between answer options, so frequencies between 2 and 3
# per week are possible, and "3+/week" means a total that would be reported as "3 to 6 times a week" or more, i.e.
# >= 2.5 under this convention. This keeps the benchmark exact: with no outside sex and f = 1 it reproduces the
# observed 12.1%. Alternative ("gapped"): the literal answer ranges with a threshold of 3.0 (sensitivity row).
CATS = [0.25, 0.625, 1.5, 4.5, 8.0]
BINS = {"contiguous": ([(0.0, 0.375), (0.375, 0.875), (0.875, 2.5), (2.5, 6.5), (6.5, 9.0)], 2.5),
        "gapped": ([(0.0, 0.25), (0.5, 0.75), (1.0, 2.0), (3.0, 6.0), (7.0, 9.0)], 3.0)}
DISCRETIZATION = "contiguous"
# Generous structural alternative (reported separately, not the main estimate): CNM men are high-libido and active.
GENEROUS = {"f": 1.5, "p_act": 0.8, "mu_out": 1.5, "d": 0.0, "kappa": 0.8}
LEVINE = dict(open=0.03, ncnm=0.08, n_nonmono=110)  # heterosexual men, NSSHB 2012; n approx (see assumptions)


def load_inputs():
    inp = json.loads((HERE / "inputs.json").read_text())
    with np.load(HERE / "inputs_boot.npz") as z:
        inp.update({k: z[k] for k in z.files})
    return inp


def draw_priors(rng, n, fixed=None):
    out = {}
    for k, (lo, hi, kind) in PRIORS.items():
        if fixed and k in fixed:
            out[k] = np.full(n, fixed[k], float)
        elif kind == "log":
            out[k] = np.exp(rng.uniform(np.log(lo), np.log(hi), n))
        else:
            out[k] = rng.uniform(lo, hi, n)
    return out


def share_consensual_active(p_dis, a_C, a_X):
    """Route A: consensual share among men with 2+ past-year partners (outside-sex proxy). Returns (s, clipped)."""
    raw = (a_X - p_dis) / (a_X - a_C)
    return np.clip(raw, 0.0, 1.0), (raw < 0) | (raw > 1)


def to_nonexclusive(s, r, h):
    """Consensual share among HCMST non-exclusive, from the consensual share among the past-year active."""
    s = np.clip(s, 1e-9, 1 - 1e-9)
    odds = s / (1 - s) / r / (1 - h)
    return odds / (1 + odds)


def split_navy_gray(c_all, navy, gray, m, iters=60):
    """Find gray consensual share x so that (navy*c_navy + gray*c_gray)/(navy+gray) = c_all, c_navy odds = m*odds(x)."""
    lo, hi = np.zeros_like(c_all), np.ones_like(c_all)
    for _ in range(iters):
        x = (lo + hi) / 2
        cn = m * x / (1 - x + m * x)
        mix = (navy * cn + gray * x) / (navy + gray)
        too_high = mix > c_all
        hi = np.where(too_high, x, hi)
        lo = np.where(too_high, lo, x)
    x = (lo + hi) / 2
    return m * x / (1 - x + m * x), x


def spread_categories(cat_w, mode=DISCRETIZATION, k=21):
    """Spread the five category weights (1-D, or 2-D with one row per draw) uniformly over each bin.
    Returns (values, weights, threshold); weights keep the leading draw dimension if given."""
    bins, thr = BINS[mode]
    cat_w = np.atleast_2d(np.asarray(cat_w, float))
    vals = np.concatenate([lo + (np.arange(k) + 0.5) * (hi - lo) / k for lo, hi in bins])  # sub-interval midpoints
    wts = np.repeat(cat_w / k, k, axis=1)
    return vals, (wts[0] if wts.shape[0] == 1 else wts), thr


def p_sex_3plus(vals, wts, f, p_act, mu_out, thr=3.0):
    """P(total weekly sex >= thr): partner sex from the monogamous distribution scaled by f, plus lognormal outside
    sex for the active share. Vectorised over draws; wts may be one distribution or one row per draw."""
    v = np.asarray(vals)[None, :] * f[:, None]
    w = np.asarray(wts)
    w = w[None, :] if w.ndim == 1 else w
    need = np.maximum(thr - v, 0.0)
    p_out = np.where(need <= 0, 1.0, norm.sf((np.log(np.maximum(need, 1e-12)) - np.log(mu_out[:, None])) / SIGMA_OUT))
    inactive = (v >= thr).astype(float)
    return ((1 - p_act[:, None]) * inactive * w + p_act[:, None] * p_out * w).sum(1)


def bet1(mono_exc, lift, d, kappa, psex):
    q_c = norm.cdf(norm.ppf(mono_exc) + d)
    return psex * np.minimum(1.0, q_c * kappa * lift), q_c


def per100(navy, gray, c_navy, c_gray, b1, h):
    """Per 100 partnered top-decile men. 'cheating' is the visible kind (in the HCMST bars); 'hidden_cheating' is the
    implied number of cheaters who tell HCMST they expect to be exclusive (visible * h / (1 - h)), capped at the
    self-reported monogamous count."""
    ne = 100 * (navy + gray)
    cons = 100 * (navy * c_navy + gray * c_gray)
    vis = ne - cons
    hidden = np.minimum(vis * h / (1 - h), 100 - ne)
    return dict(self_reported_monogamous=100 - ne, monogamous=100 - ne - hidden, cheating=vis,
                hidden_cheating=hidden, total_cheating=vis + hidden, consensual=cons, happy_rich=cons * b1)


def simulate(inp, n=N, seed=SEED, fixed=None):
    rng = np.random.default_rng(seed)
    pr = draw_priors(rng, n, fixed)
    ib = rng.integers(0, len(inp["top_navy_boot"]), n)
    navy = np.asarray(inp["top_navy_boot"])[ib]
    gray = np.asarray(inp["top_gray_boot"])[ib]
    p_dis = np.asarray(inp["gss_act_disapprove_boot"])[rng.integers(0, len(inp["gss_act_disapprove_boot"]), n)]
    if fixed and "p_dis" in fixed:
        p_dis = np.full(n, fixed["p_dis"])
    s, clipped = share_consensual_active(p_dis, pr["a_C"], pr["a_X"])
    c_all = to_nonexclusive(s, pr["r"], pr["h"])
    ok = (navy + gray) > 0
    c_navy, c_gray = np.full(n, np.nan), np.full(n, np.nan)
    c_navy[ok], c_gray[ok] = split_navy_gray(c_all[ok], navy[ok], gray[ok], pr["m"][ok])
    # route B: NSSHB (independent data), same 1/(1-h) correction
    rounding = rng.uniform(-0.005, 0.005, (2, n))
    lev_open = np.clip(LEVINE["open"] + rounding[0], 1e-4, None)
    lev_ncnm = np.clip(LEVINE["ncnm"] + rounding[1], 1e-4, None)
    s_lev = rng.beta(lev_open / (lev_open + lev_ncnm) * LEVINE["n_nonmono"] + 1,
                     lev_ncnm / (lev_open + lev_ncnm) * LEVINE["n_nonmono"] + 1)
    c_all_lev = to_nonexclusive(s_lev, np.ones(n), pr["h"])
    # monogamous HCMST inputs: one bootstrap replicate per draw
    jb = rng.integers(0, len(inp["mono_excellent_boot"]), n)
    mono_exc = np.asarray(inp["mono_excellent_boot"])[jb]
    mono_exc3 = np.asarray(inp["mono_excellent_given_3plus_boot"])[jb]
    cat_w = np.asarray(inp["mono_sexfreq_weights_boot"])[jb]
    mode = (fixed or {}).get("disc", DISCRETIZATION)
    sv, sw, thr = spread_categories(cat_w, mode)
    psex = p_sex_3plus(sv, sw, pr["f"], pr["p_act"], pr["mu_out"], thr)
    mono_3plus = cat_w[:, 3] + cat_w[:, 4]
    lift = 1 + pr["lift_u"] * (mono_exc3 / mono_exc - 1)
    b1, q_c = bet1(mono_exc, lift, pr["d"], pr["kappa"], psex)
    # like-for-like monogamous comparison at the couple level (same kappa)
    mono_couple_cond = np.minimum(1.0, mono_exc3 * pr["kappa"])          # both happy | 3+/week
    mono_couple_uncond = mono_3plus * mono_couple_cond                  # both happy and 3+/week
    cnm_couple_cond = np.minimum(1.0, q_c * pr["kappa"] * lift)          # both happy | 3+/week, real CNM
    # four-way couple outcomes per 100 couples (both happy x 3+/week); same kappa for both groups
    mono_happy = np.minimum(1.0, mono_exc * pr["kappa"])
    cnm_happy = np.minimum(1.0, q_c * pr["kappa"])
    quad = {}
    for g, happy, p3, joint in (("mono", mono_happy, mono_3plus, mono_couple_uncond), ("cnm", cnm_happy, psex, b1)):
        quad[f"couples_{g}_happy_rich"] = 100 * joint
        quad[f"couples_{g}_rich_not_happy"] = 100 * (p3 - joint)
        quad[f"couples_{g}_happy_not_rich"] = 100 * np.maximum(happy - joint, 0)
        quad[f"couples_{g}_neither"] = 100 - quad[f"couples_{g}_happy_rich"] - quad[f"couples_{g}_rich_not_happy"] \
            - quad[f"couples_{g}_happy_not_rich"]
    p100 = per100(navy, gray, np.nan_to_num(c_navy), np.nan_to_num(c_gray), b1, pr["h"])
    p100_lev = per100(navy, gray, c_all_lev, c_all_lev, b1, pr["h"])     # route B carried to the per-100 counts
    return dict(s_active=s, clipped=clipped, c_all=c_all, c_all_levine=c_all_lev, s_levine=s_lev,
                c_navy=c_navy, c_gray=c_gray, cheat_all=1 - c_all, cheat_all_levine=1 - c_all_lev,
                cheat_navy=1 - c_navy, cheat_gray=1 - c_gray, psex=psex, q_c=q_c, bet1=b1,
                mono_couple_uncond=mono_couple_uncond, mono_couple_cond=mono_couple_cond,
                cnm_couple_cond=cnm_couple_cond,
                **quad,
                **{f"per100_{k}": v for k, v in p100.items()},
                **{f"per100lev_{k}": v for k, v in p100_lev.items()},
                mirror_violation=c_gray > np.asarray(inp["mirror_k_boot"])[rng.integers(0, len(inp["mirror_k_boot"]), n)])


def summ(x):
    x = np.asarray(x, float)
    x = x[np.isfinite(x)]
    return dict(median=float(np.median(x)), p05=float(np.quantile(x, .05)), p95=float(np.quantile(x, .95)),
                p10=float(np.quantile(x, .10)), p90=float(np.quantile(x, .90)), mean=float(x.mean()))


KEYS = ["s_active", "s_levine", "c_all", "c_all_levine", "cheat_all", "cheat_all_levine", "cheat_navy", "cheat_gray",
        "psex", "q_c", "bet1", "mono_couple_uncond", "cnm_couple_cond", "mono_couple_cond",
        "per100_self_reported_monogamous", "per100_monogamous", "per100_cheating", "per100_hidden_cheating",
        "per100_total_cheating", "per100_consensual", "per100_happy_rich",
        "per100lev_cheating", "per100lev_hidden_cheating", "per100lev_consensual", "per100lev_happy_rich",
        *[f"couples_{g}_{k}" for g in ("mono", "cnm") for k in ("happy_rich", "happy_not_rich", "rich_not_happy",
                                                                 "neither")]]


def main():
    inp = load_inputs()
    sim = simulate(inp)
    res = {k: summ(sim[k]) for k in KEYS}
    res["share_clipped_routeA"] = float(sim["clipped"].mean())
    res["share_mirror_violation"] = float(np.nanmean(sim["mirror_violation"]))
    res["P_cheat_gray_gt_50"] = float(np.nanmean(sim["cheat_gray"] > .5))
    res["P_cheat_navy_gt_50"] = float(np.nanmean(sim["cheat_navy"] > .5))
    res["P_cheat_all_gt_50"] = float(np.nanmean(sim["cheat_all"] > .5))
    res["P_happy_rich_lt_4"] = float(np.mean(sim["per100_happy_rich"] < 4))
    res["P_bet1_lt_40"] = float(np.mean(sim["bet1"] < .4))
    # posterior predictive check: HCMST non-exclusive "excellent" implied by a C/X mixture with Levine's NCNM shift
    rng = np.random.default_rng(SEED + 1)
    d_x = rng.uniform(-0.6, -0.25, N)  # Levine NCNM: -0.69 points on SD ~1.6 => about -0.44 SD
    q_x = norm.cdf(norm.ppf(np.asarray(inp["mono_excellent_boot"])[rng.integers(0, len(inp["mono_excellent_boot"]), N)]) + d_x)
    res["ppc_ne_excellent_implied"] = summ(sim["c_all"] * sim["q_c"] + (1 - sim["c_all"]) * q_x)
    res["ppc_ne_excellent_observed"] = summ(inp["ne_excellent_boot"])
    res["observed_ne_excellent_and_3plus"] = inp["ne_excellent_and_3plus"]
    res["observed_mono_excellent_and_3plus"] = inp["mono_excellent_and_3plus"]
    gen = simulate(inp, n=50_000, seed=SEED + 3, fixed=GENEROUS)
    res["generous_bet1"] = summ(gen["bet1"])
    res["generous_psex"] = summ(gen["psex"])
    res["generous_cnm_couple_cond"] = summ(gen["cnm_couple_cond"])
    res["generous_per100_happy_rich"] = summ(gen["per100_happy_rich"])
    res["meta"] = dict(n=N, seed=SEED, priors={k: list(v) for k, v in PRIORS.items()}, sigma_out=SIGMA_OUT, levine=LEVINE,
                       discretization=DISCRETIZATION, bins=BINS)
    (HERE / "results.json").write_text(json.dumps(res, indent=1))
    with open(HERE / "draws_summary.csv", "w", newline="") as fh:
        w = csv.writer(fh)
        w.writerow(["quantity", "median", "p05", "p95"])
        for k in KEYS:
            w.writerow([k, round(res[k]["median"], 4), round(res[k]["p05"], 4), round(res[k]["p95"], 4)])

    # one-at-a-time sensitivity: fix each assumed input at its low and high end, everything else drawn
    outs = ["cheat_all", "cheat_gray", "cheat_navy", "bet1", "per100_happy_rich", "per100_total_cheating"]
    rows = []
    for k, (lo, hi, _) in list(PRIORS.items()) + [("p_dis", (0.53, 0.73, None))]:
        r_lo = simulate(inp, n=40_000, seed=SEED + 7, fixed={k: lo})
        r_hi = simulate(inp, n=40_000, seed=SEED + 7, fixed={k: hi})
        for o in outs:
            rows.append([k, lo, hi, o, round(float(np.nanmedian(r_lo[o])), 4), round(float(np.nanmedian(r_hi[o])), 4)])
    r_g = simulate(inp, n=40_000, seed=SEED + 7, fixed={"disc": "gapped"})
    r_c = simulate(inp, n=40_000, seed=SEED + 7, fixed={"disc": "contiguous"})
    for o in outs:
        rows.append(["discretization", "contiguous", "gapped", o, round(float(np.nanmedian(r_c[o])), 4),
                     round(float(np.nanmedian(r_g[o])), 4)])
    with open(HERE / "sensitivity.csv", "w", newline="") as fh:
        w = csv.writer(fh)
        w.writerow(["input", "low", "high", "output", "output_at_low", "output_at_high"])
        w.writerows(rows)
    for k in KEYS:
        print(f"{k:22s} median {res[k]['median']:.3f}  90% [{res[k]['p05']:.3f}, {res[k]['p95']:.3f}]")
    for k in ["share_clipped_routeA", "share_mirror_violation", "P_cheat_gray_gt_50", "P_cheat_navy_gt_50",
              "P_cheat_all_gt_50", "P_happy_rich_lt_4", "P_bet1_lt_40"]:
        print(f"{k:22s} {res[k]:.3f}")
    for k in ["generous_bet1", "generous_psex", "generous_cnm_couple_cond", "generous_per100_happy_rich"]:
        print(f"{k:26s} median {res[k]['median']:.3f}  90% [{res[k]['p05']:.3f}, {res[k]['p95']:.3f}]")
    print("PPC NE excellent implied", {k: round(v, 3) for k, v in res["ppc_ne_excellent_implied"].items()},
          "observed", {k: round(v, 3) for k, v in res["ppc_ne_excellent_observed"].items()})


if __name__ == "__main__":
    main()
```

### `cnm_montecarlo_chart.py`

```python
"""Monte Carlo results: cheating vs consensual non-monogamy among men with 30+ lifetime partners.

Method
------
Plots the results of the rigor-kit Working run in runs/2026-12-13-cnm-montecarlo/ (model.py, 200,000 draws, seed
20261213; reviewed by Gemini gemini-4-neon, verdict pass). That run's model.py docstring and assumptions.md hold the
full method; in brief:

- Data: HCMST 2017-2022 v2.2 (men in man-woman couples, 2022 wave: who expects sexual exclusivity, lifetime
  partners, relationship quality, sex frequency); GSS 2000-2024 (married men with 2+ partners in the past year and
  their view of extramarital sex); NSSHB 2012 via Levine et al. (2018) as a second, held-out route.
- Cheating vs consensual: the GSS attitudes of married men with past-year outside partners are split into
  consensual and cheating classes using assumed disapproval rates for each, then converted to HCMST's openly
  non-exclusive group allowing for cheaters who hide it (assumed 40-80%) and different activity rates.
- Happy and sex-rich: a real CNM couple's chance that both partners rate the relationship "excellent" (from
  HCMST's monogamous rate shifted by NSSHB's open-relationship happiness gap) times its chance of 3+ sex acts a week
  in total (HCMST partner-sex distribution plus assumed outside sex). The monogamous comparison uses the same
  couple-level basis.

Panel A: per 100 partnered men with 30+ lifetime partners (HCMST's top decile). Squares use Monte Carlo means so
they add to 100; labels give 90% intervals. Panel B: share of couples both happy and having sex 3+ times a week,
monogamous vs real CNM, plus a generous scenario (CNM couples assumed much more sexually active, no happiness
penalty). Panel C: share of HCMST's openly non-exclusive men whose arrangement is basically cheating, by type, with
the NSSHB route. Whiskers are 90% intervals.

Writes ~/Desktop/Recent Projects/Substack Notes/cnm_montecarlo_wm.png and the unwatermarked original under
Unwatermarked graphs/.
Run: uv run --with matplotlib,pillow,fonttools python notebooks/cnm/cnm_montecarlo_chart.py
"""
import json
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
RUN = HERE.parents[1] / "runs" / "2026-12-13-cnm-montecarlo"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
R = json.loads((RUN / "results.json").read_text())
LIGHT = "#b9b7b0"

pb.apply()
fig = plt.figure(figsize=(15, 7.2))
gs = fig.add_gridspec(1, 3, width_ratios=[4.3, 2.6, 3.4], wspace=0.32, left=0.04, right=0.97, top=0.75, bottom=0.17)
fig.text(0.04, 0.945, "Among men with 30+ partners, cheating is far more common than happy open relationships",
         fontsize=17, fontweight=700, color=pb.INK)
fig.text(0.04, 0.905, "Monte Carlo combining HCMST 2022, GSS 2000–2024 and NSSHB 2012 (200,000 draws). Ranges are "
         "90% intervals.\nA happy, sex-rich couple is one where both partners rate the relationship excellent and have "
         "sex 3+ times a week.", fontsize=11, color=pb.INK2, va="top", linespacing=1.4)

# ---------------------------------------------------------------- A: waffle
ax = fig.add_subplot(gs[0])
groups = [("Truly monogamous", "per100_monogamous", pb.NAVY),
          ("Say they're exclusive,\nbut cheating in secret", "per100_hidden_cheating", pb.GRAYS[2]),
          ("Openly non-exclusive,\nbasically cheating", "per100_cheating", pb.GRAYS[1]),
          ("Consensual open\nrelationship", "per100_consensual", LIGHT)]
means = np.array([R[k]["mean"] for _, k, _ in groups])
counts = np.floor(means).astype(int)
for i in np.argsort(-(means - counts))[: 100 - counts.sum()]:
    counts[i] += 1
cells = [c for (_, _, c), n in zip(groups, counts) for _ in range(n)]
for idx, col in enumerate(cells):
    r, c = divmod(idx, 10)
    ax.add_patch(plt.Rectangle((c, 9 - r), 0.88, 0.88, color=col, lw=0))
# the happy, sex-rich share: a red sliver of the last consensual square, sized to its mean
hr = R["per100_happy_rich"]["mean"]
r, c = divmod(99, 10)
ax.add_patch(plt.Rectangle((c, 9 - r), 0.88 * hr, 0.88, color=pb.RED, lw=0))
ax.set_xlim(-0.1, 18.2)
ax.set_ylim(-1.2, 10)
ax.set_aspect("equal")
ax.set_anchor("N")
ax.axis("off")
ys = [8.4, 6.0, 3.6, 1.2]
for (lab, k, col), n, y in zip(groups, counts, ys):
    q = R[k]
    ax.add_patch(plt.Rectangle((10.35, y - 0.3), 0.6, 0.6, color=col, lw=0))
    ax.text(11.25, y, f"{n}", fontsize=15, fontweight=700, color=pb.INK, va="center")
    ax.text(12.6, y + 0.08, lab, fontsize=10, color=pb.INK, va="bottom", linespacing=1.15)
    ax.text(12.6, y - 0.08, f"range {q['p05']:.0f}–{q['p95']:.0f}", fontsize=8.5, color=pb.MUTED, va="top")
q = R["per100_happy_rich"]
ax.annotate(f"Happy, sex-rich open relationship:\n{hr:.1f} in 100 (range {q['p05']:.1f}–{q['p95']:.1f})",
            xy=(9 + 0.88 * hr / 2, 0.44), xytext=(12.6, -0.55), fontsize=10, fontweight=700, color=pb.RED,
            va="center", arrowprops=dict(arrowstyle="-", color=pb.RED, lw=1, connectionstyle="angle,angleA=0,angleB=90"),
            annotation_clip=False)
ax.set_title("A  Out of 100 partnered men with 30+ partners", loc="left", fontsize=12.5, fontweight=700, pad=12)

# ---------------------------------------------------------------- B: happy and 3+/week
ax = fig.add_subplot(gs[1])
bars = [("Monogamous\ncouples", R["mono_couple_uncond"], pb.NAVY, False),
        ("Real CNM\ncouples", R["bet1"], pb.GRAYS[0], False),
        ("CNM, if they had\nmuch more sex", R["generous_bet1"], pb.GRAYS[0], True)]
for i, (lab, q, col, ghost) in enumerate(bars):
    v, lo, hi = (q[x] * 100 for x in ("median", "p05", "p95"))
    if ghost:
        ax.bar(i, v, width=0.62, facecolor="none", edgecolor=col, lw=1.4, hatch="///")
    else:
        ax.bar(i, v, width=0.62, color=col)
        ax.plot([i + 0.36] * 2, [lo, hi], color=pb.INK2, lw=1.1)
    ax.text(i, max(v, hi if not ghost else v) + 0.6, f"{v:.0f}%" if v >= 10 else f"{v:.1f}%", ha="center",
            va="bottom", fontsize=11.5, fontweight=700, color=pb.INK)
ax.set_xticks(range(3), [b[0] for b in bars])
ax.tick_params(axis="x", length=0, labelsize=9.5)
ax.set_ylim(0, 32)
ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
ax.set_title("B  Happy and having sex 3+ a week:\n     about 1 in 20 couples either way", loc="left", fontsize=12.5,
             fontweight=700, pad=12)
ax.text(2, R["generous_bet1"]["median"] * 100 + 3.2, "assumption,\nnot data", ha="center", fontsize=8.5,
        color=pb.MUTED, linespacing=1.2)

# ---------------------------------------------------------------- C: cheating share
ax = fig.add_subplot(gs[2])
rows = [("One-sided\n(gray bars)", R["cheat_gray"], pb.GRAYS[2]),
        ("Open both ways\n(navy bars)", R["cheat_navy"], pb.GRAYS[0]),
        ("All openly\nnon-exclusive", R["cheat_all"], pb.GRAYS[1]),
        ("Same, second route\n(NSSHB survey)", R["cheat_all_levine"], LIGHT)]
for j, (lab, q, col) in enumerate(rows):
    v, lo, hi = (q[x] * 100 for x in ("median", "p05", "p95"))
    ax.barh(j, v, height=0.58, color=col)
    ax.plot([lo, hi], [j + 0.38] * 2, color=pb.INK2, lw=1.1, marker="|", ms=6)
    ax.text(3, j, f"{v:.0f}%", va="center", fontsize=11, fontweight=700, color="white" if col != LIGHT else pb.INK)
ax.axvline(50, color=pb.MUTED, lw=0.8, ls=(0, (3, 3)))
ax.text(50.8, 3.68, "half", fontsize=8.5, color=pb.MUTED, va="center")
ax.set_yticks(range(len(rows)), [r[0] for r in rows])
ax.set_ylim(3.8, -0.5)
ax.set_xlim(0, 100)
ax.xaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
ax.tick_params(axis="y", length=0, labelsize=9.5)
ax.grid(axis="y", visible=False)
ax.set_title("C  Share of openly non-exclusive men\n     whose arrangement is basically cheating", loc="left",
             fontsize=12.5, fontweight=700, pad=12)

fig.text(0.04, 0.03,
         "Sources: How Couples Meet and Stay Together 2017–2022 (Rosenfeld et al.), weighted; General Social Survey "
         "2000–2024; Levine et al. 2018 (NSSHB 2012). Whiskers are 90% intervals.\n"
         "Real CNM = both partners openly agreed either may have sex with others. Basically cheating = not agreed by "
         "both: secret or tolerated affairs, or both straying without discussing it.\n"
         "Secret cheating rests on an assumption that 40–80% of cheaters tell surveys they're exclusive. No dataset "
         "measures CNM couples' total sex; B's hatched bar shows a generous assumption.",
         fontsize=8.5, color=pb.MUTED, va="bottom", linespacing=1.5)

out = NOTES / "Unwatermarked graphs" / "cnm_montecarlo.png"
wm = NOTES / "cnm_montecarlo_wm.png"
fig.savefig(out, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)], check=True)
print("wrote", wm)

# single-panel versions
import singles  # noqa: E402

MC = ("Monte Carlo, 200,000 draws, combining How Couples Meet and Stay Together 2022, the General Social Survey "
      "2000–2024 and Levine et al. 2018 (NSSHB 2012). Real CNM = both partners openly agreed either may have sex with "
      "others. Basically cheating = not agreed by both: secret or tolerated affairs, or both straying without "
      "discussing it.")
a1, a2, a3 = fig.axes[:3]
singles.export(fig, a1, "cnm_mc_per100", "Out of 100 partnered men with 30+ partners, fewer than 1 is in a happy, "
               "sex-rich open relationship", "Monte Carlo estimate. Happy, sex-rich = both partners rate the "
               "relationship excellent and have sex 3+ times a week. Ranges are 90% intervals.",
               MC + " Secret cheating rests on an assumption that 40–80% of cheaters tell surveys they're exclusive.",
               size=(8.5, 6.6), left=0.05, right=0.98, xlab_room=0.35)
singles.export(fig, a2, "cnm_mc_happy_sex", "Open or monogamous, about 1 in 20 couples is happy and having sex 3+ "
               "times a week", "Share of couples where both partners rate the relationship excellent and have sex 3+ "
               "times a week (CNM couples counting outside partners). Monte Carlo estimate.",
               MC + " No dataset measures CNM couples' total sex; the hatched bar shows a generous assumption. Whiskers "
               "are 90% intervals.", size=(6.8, 6.6), left=0.13, xlab_room=0.75)
a3.set_yticks(range(4), ["One-sided\n(only one partner)", "Open both ways", "All openly\nnon-exclusive",
                         "Same, second route\n(NSSHB survey)"])
singles.export(fig, a3, "cnm_mc_cheating_share", "About half of openly non-exclusive men with 30+ partners are "
               "basically cheating", "Share of men in HCMST 2022 who don't expect sexual exclusivity whose arrangement "
               "isn't agreed by both partners. Monte Carlo estimate; whiskers are 90% intervals.",
               MC + " One-sided = only one partner expected to be exclusive; open both ways = neither.",
               size=(8, 6.2), left=0.25, right=0.95, xlab_room=0.45)
```

### `cnm_couples_waffle.py`

```python
"""Of 100 monogamous couples vs 100 consensually non-monogamous (CNM) couples: happy, having frequent sex, both, neither.

Method
------
Plots the couple-level outcomes from the rigor-kit Working run in runs/2026-12-13-cnm-montecarlo/ (model.py,
200,000 draws, seed 20261213; reviewed by Gemini gemini-4-neon, verdict pass). See that run's assumptions.md for the
full register. Each couple falls into one of four groups: both partners rate the relationship "excellent" (happy) or
not, crossed with 3+ sex acts a week in total or not.

- Monogamous couples: HCMST 2022 men and women in man-woman couples who expect exclusivity. P(respondent excellent)
  = 52% and P(excellent | 3+/week) = 67% are observed; the share with partner sex 3+/week (12%) is observed from the
  five answer categories, spread over contiguous ranges. P(partner also excellent | respondent excellent) = kappa,
  assumed 0.55-0.80, because HCMST interviews one partner per couple.
- Real CNM couples (both openly agreed either may have sex with others): happiness is the monogamous rate shifted by
  d (-0.5 to 0 SD; Levine et al. 2018 NSSHB open relationships about -0.28 SD; Anderson et al. 2025 meta-analysis
  g = -0.05), times the same kappa. Total sex = partner sex (monogamous distribution scaled by f, 0.7-1.2) plus
  outside sex for the active share (p_act 0.3-0.7, median 0.15-0.8 times a week, lognormal). Frequent sex lifts
  happiness by up to the monogamous lift (lift_u 0-1).
- Squares are Monte Carlo means; the happy-and-frequent count is rounded on its own and the other three share the rest by largest remainder; labels give 90% intervals.

No dataset measures CNM couples' total sex frequency; if CNM couples are assumed much more sexually active with no
happiness penalty, the happy-and-frequent share rises to about 25% (the run's "generous" scenario).

Writes ~/Desktop/Recent Projects/Substack Notes/cnm_couples_waffle_wm.png and the unwatermarked original under
Unwatermarked graphs/.
Run: uv run --with matplotlib,pillow,fonttools python notebooks/cnm/cnm_couples_waffle.py
"""
import json
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
RUN = HERE.parents[1] / "runs" / "2026-12-13-cnm-montecarlo"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
R = json.loads((RUN / "results.json").read_text())
LIGHT = "#dcdad4"

CATS = [("happy_rich", "Both happy and having\nsex 3+ times a week", pb.RED),
        ("happy_not_rich", "Both happy,\nless sex", pb.NAVY),
        ("rich_not_happy", "Sex 3+ times a week,\nnot both happy", pb.GRAYS[1]),
        ("neither", "Neither", LIGHT)]


def counts(group):
    # the red count is rounded on its own (both groups average 5.4, so largest-remainder rounding of all four
    # could show 5 vs 6, a difference the model doesn't find); the rest share what's left by largest remainder
    m = np.array([R[f"couples_{group}_{k}"]["mean"] for k, _, _ in CATS])
    c = np.floor(m).astype(int)
    c[0] = int(round(m[0]))
    rest = m[1:] * (100 - c[0]) / m[1:].sum()
    c[1:] = np.floor(rest).astype(int)
    for i in np.argsort(-(rest - c[1:]))[: 100 - c.sum()]:
        c[1 + i] += 1
    return c


pb.apply()
fig = plt.figure(figsize=(12, 6.3))
gs = fig.add_gridspec(1, 2, wspace=0.08, left=0.04, right=0.98, top=0.70, bottom=0.2)
fig.text(0.04, 0.935, "Open or monogamous, about 5 in 100 couples are happy and having lots of sex", fontsize=17,
         fontweight=700, color=pb.INK)
fig.text(0.04, 0.885, "Of 100 man-woman couples of each kind. Happy = both partners rate the relationship excellent. "
         "CNM couples have more sex,\ncounting outside partners, but fewer are happy, so they end up in the same place.",
         fontsize=11, color=pb.INK2, va="top", linespacing=1.4)

for col, (group, title) in enumerate([("mono", "A  100 monogamous couples"),
                                      ("cnm", "B  100 consensually non-monogamous couples")]):
    ax = fig.add_subplot(gs[col])
    c = counts(group)
    cells = [colr for (_, _, colr), n in zip(CATS, c) for _ in range(n)]
    for idx, colr in enumerate(cells):
        r, cc = divmod(idx, 10)
        ax.add_patch(plt.Rectangle((cc, 9 - r), 0.88, 0.88, color=colr, lw=0))
    # labels beside the grid, one per group
    for (k, lab, colr), n, y in zip(CATS, c, [8.7, 6.2, 3.7, 1.2]):
        q = R[f"couples_{group}_{k}"]
        ax.add_patch(plt.Rectangle((10.35, y - 0.3), 0.6, 0.6, color=colr, lw=0))
        ax.text(11.25, y, f"{n}", fontsize=15, fontweight=700, color=pb.RED if k == "happy_rich" else pb.INK,
                va="center")
        ax.text(12.55, y + 0.08, lab, fontsize=9.5, color=pb.INK, va="bottom", linespacing=1.15)
        ax.text(12.55, y - 0.08, f"range {q['p05']:.0f}–{q['p95']:.0f}", fontsize=8.5, color=pb.MUTED, va="top")
    ax.set_xlim(-0.1, 18.6)
    ax.set_ylim(-0.3, 10)
    ax.set_aspect("equal")
    ax.set_anchor("N")
    ax.axis("off")
    ax.set_title(title, loc="left", fontsize=12.5, fontweight=700, pad=12)

fig.text(0.04, 0.03,
         "Monte Carlo, 200,000 draws: How Couples Meet and Stay Together 2022 (monogamous happiness and sex frequency, "
         "weighted), Levine et al. 2018 (NSSHB 2012) and Anderson et al. 2025\n(CNM happiness gap). CNM = both partners "
         "openly agreed either may have sex with others; cheating couples are excluded. Ranges are 90% intervals.\n"
         "No dataset measures CNM couples' total sex: if they're assumed to have much more of it with no happiness "
         "penalty, B's red count rises to about 25.",
         fontsize=8.5, color=pb.MUTED, va="bottom", linespacing=1.5)

out = NOTES / "Unwatermarked graphs" / "cnm_couples_waffle.png"
wm = NOTES / "cnm_couples_waffle_wm.png"
fig.savefig(out, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)], check=True)
print("wrote", wm)

# single-panel versions
import singles  # noqa: E402

CW = ("Monte Carlo, 200,000 draws: How Couples Meet and Stay Together 2022 (monogamous happiness and sex frequency, "
      "weighted), Levine et al. 2018 (NSSHB 2012) and Anderson et al. 2025 (CNM happiness gap). Happy = both partners "
      "rate the relationship excellent. Ranges are 90% intervals.")
singles.export(fig, fig.axes[0], "cnm_couples_mono", "Of 100 monogamous couples, about 5 are happy and having sex 3+ "
               "times a week", "Most happy monogamous couples have sex less often; most couples are neither.",
               CW, size=(8, 6.2), left=0.05, right=0.98, xlab_room=0.2)
singles.export(fig, fig.axes[1], "cnm_couples_cnm", "Of 100 consensually non-monogamous couples, about 5 are happy and "
               "having sex 3+ times a week", "Counting outside partners, CNM couples have more sex than monogamous "
               "ones, but fewer are happy, so they end up at about the same place.",
               CW + " CNM = both partners openly agreed either may have sex with others. No dataset measures CNM "
               "couples' total sex: if they're assumed to have much more of it with no happiness penalty, the red count "
               "rises to about 25.", size=(8, 6.2), left=0.05, right=0.98, xlab_room=0.2)
```

### `cnm_sexfreq_chart.py`

```python
"""How often people in exclusive vs non-exclusive man-woman couples have sex with their partner (HCMST 2022).

Data: How Couples Meet and Stay Together 2017-2022 v2.2, wave 3 (2022), respondents in man-woman couples
(w3_same_sex_couple == 0) who answered both exclusivity items and the partner-sex question. Weighted by
w3_combo_weight. Extract: runs/2026-12-13-cnm-montecarlo/extracts/hcmst_w3_man_woman_couples.csv (built by that run's
inputs.py).

- Groups: w3_monogamy "Do YOU expect to have sex only with [partner]?" and w3_p_monogamy "Do you expect [partner] to
  have sexual activity only with you?". Open both ways = no to both; one-sided = no to exactly one; monogamous = yes
  to both.
- Sex frequency: w3_sex_frequency "During the last 12 months, about how often did you have sex with [partner]?"
  1 once a day or more, 2 three to six times a week, 3 once or twice a week, 4 two to three times a month, 5 once a
  month or less (HCMST's weekly coding: 8, 4.5, 1.5, 0.625, 0.25).
- Bars are weighted shares of each answer. Groups are tiny outside monogamy (13-15 men, 5-13 women), so the
  non-exclusive bars are illustrative; whiskers are not drawn on stacked shares, but the 90% bootstrap interval for
  "once a month or less" is printed and listed in the footnote.

Writes ~/Desktop/Recent Projects/Substack Notes/cnm_sexfreq_wm.png and the unwatermarked original under
Unwatermarked graphs/, plus notebooks/cnm/cnm_sexfreq_results.csv.
Run: uv run --with matplotlib,pillow,fonttools,pandas python notebooks/cnm/cnm_sexfreq_chart.py
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

HERE = Path(__file__).resolve().parent
EXTRACT = HERE.parents[1] / "runs" / "2026-12-13-cnm-montecarlo" / "extracts" / "hcmst_w3_man_woman_couples.csv"
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"

FREQ = [(0.25, "Once a month or less", pb.RED), (0.625, "2–3 times a month", "#c9c7c1"),
        (1.5, "1–2 times a week", "#8fa9cf"), (4.5, "3–6 times a week", "#4a6ea3"), (8.0, "Daily or more", "#1a3263")]
GROUPS = [("mono", "Monogamous"), ("both", "Open both ways"), ("one", "One-sided")]

d = pd.read_csv(EXTRACT)
d = d[d.w3_weekly_sex_frequency.notna() & d.w3_monogamy.notna() & d.w3_p_monogamy.notna()].copy()
d["g"] = np.select([(d.w3_monogamy == 0) & (d.w3_p_monogamy == 0), (d.w3_monogamy == 0) | (d.w3_p_monogamy == 0)],
                   ["both", "one"], "mono")
rng = np.random.default_rng(20261215)
rows = []
for sex, sexlab in [(1, "Men"), (2, "Women")]:
    for g, glab in GROUPS:
        x = d[(d.w3_ppgender == sex) & (d.g == g)]
        w = x.w3_combo_weight.to_numpy()
        v = x.w3_weekly_sex_frequency.to_numpy()
        shares = {f: w[v == f].sum() / w.sum() for f, _, _ in FREQ}
        boot = []
        for _ in range(4000):
            i = rng.integers(0, len(x), len(x))
            boot.append(w[i][v[i] == 0.25].sum() / w[i].sum())
        lo, hi = np.quantile(boot, [.05, .95])
        rows.append(dict(sex=sexlab, group=glab, n=len(x), **{lab: shares[f] for f, lab, _ in FREQ},
                         monthly_or_less_p05=lo, monthly_or_less_p95=hi))
res = pd.DataFrame(rows)
res.to_csv(HERE / "cnm_sexfreq_results.csv", index=False)
print(res.round(3).to_string())

pb.apply()
fig, axes = plt.subplots(1, 2, figsize=(13, 5.6))
fig.subplots_adjust(left=0.12, right=0.98, top=0.68, bottom=0.27, wspace=0.3)
men_both = res[(res.sex == "Men") & (res.group == "Open both ways")].iloc[0]
men_mono = res[(res.sex == "Men") & (res.group == "Monogamous")].iloc[0]
fig.text(0.02, 0.94, f"{men_both['Once a month or less']:.0%} of men in open-both-ways relationships have sex with "
         f"their partner once a month or less", fontsize=16.5, fontweight=700, color=pb.INK)
fig.text(0.02, 0.895, f"vs {men_mono['Once a month or less']:.0%} of monogamous men. One-sided men look like "
         "monogamous men, and women don't show the pattern. Tiny samples: treat the\nnon-exclusive bars as "
         "illustrative. HCMST 2022, people in man-woman couples, weighted.", fontsize=11, color=pb.INK2, va="top",
         linespacing=1.4)
for ax, (sexlab, letter) in zip(axes, [("Men", "A"), ("Women", "B")]):
    sub = res[res.sex == sexlab].reset_index(drop=True)
    for j, r in sub.iterrows():
        left = 0
        for f, lab, col in FREQ:
            wdt = r[lab] * 100
            ax.barh(j, wdt, left=left, height=0.62, color=col, lw=0)
            if wdt >= 7:
                ax.text(left + wdt / 2, j, f"{wdt:.0f}%", ha="center", va="center", fontsize=9.5, fontweight=700,
                        color="white" if col in (pb.RED, "#4a6ea3", "#1a3263") else pb.INK)
            left += wdt
    ax.set_yticks(range(len(sub)), [f"{g}\n(n={n})" for g, n in zip(sub.group, sub.n)])
    ax.invert_yaxis()
    ax.set_xlim(0, 100)
    ax.xaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
    ax.tick_params(axis="y", length=0, labelsize=10)
    ax.grid(axis="y", visible=False)
    ax.set_title(f"{letter}  {sexlab}: sex with their partner, past year", loc="left", fontsize=12.5,
                 fontweight=700, pad=10)
handles = [plt.Rectangle((0, 0), 1, 1, color=c) for _, _, c in FREQ]
fig.legend(handles, [lab for _, lab, _ in FREQ], loc="lower left", bbox_to_anchor=(0.13, 0.125), ncol=5,
           frameon=False, fontsize=10, handlelength=1.2, columnspacing=1.6)
ci = "; ".join(f"{r.sex.lower()} {r.group.lower()} {r.monthly_or_less_p05:.0%}–{r.monthly_or_less_p95:.0%}"
               for r in res.itertuples() if r.group != "Monogamous")
fig.text(0.02, 0.025,
         "Source: How Couples Meet and Stay Together 2017–2022 (Rosenfeld et al.), wave 3 (2022), weighted. Open both "
         "ways = neither partner expected to be exclusive; one-sided = only one is.\nQuestion: “During the last 12 "
         "months, about how often did you have sex with [partner]?” Sex with other people isn't counted. 90% "
         f"bootstrap ranges for once a month or less:\n{ci}.",
         fontsize=8.5, color=pb.MUTED, va="bottom", linespacing=1.5)

out = NOTES / "Unwatermarked graphs" / "cnm_sexfreq.png"
wm = NOTES / "cnm_sexfreq_wm.png"
fig.savefig(out, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)], check=True)
print("wrote", wm)

# single-panel versions
import singles  # noqa: E402

SF = ("Source: How Couples Meet and Stay Together 2017–2022 (Rosenfeld et al.), wave 3 (2022), weighted; people in "
      "man–woman couples. Open both ways = neither partner expected to be exclusive; one-sided = only one is. Question: "
      "“During the last 12 months, about how often did you have sex with [partner]?” Sex with other people isn't "
      "counted. Tiny non-exclusive groups: read as illustrative.")
men_one = res[(res.sex == "Men") & (res.group == "One-sided")].iloc[0]
wom_both = res[(res.sex == "Women") & (res.group == "Open both ways")].iloc[0]
lg = fig.legends[0]
lg.set_bbox_to_anchor((0.04, 0.13), transform=fig.transFigure)
singles.export(fig, axes[0], "cnm_sexfreq_men", f"{men_both['Once a month or less']:.0%} of men in open-both-ways "
               "relationships have sex with their partner once a month or less",
               f"vs {men_mono['Once a month or less']:.0%} of monogamous men and {men_one['Once a month or less']:.0%} "
               f"of one-sided men. 90% range for open-both-ways men: {men_both.monthly_or_less_p05:.0%}–"
               f"{men_both.monthly_or_less_p95:.0%} (13 men).", SF, size=(9, 6.2), left=0.17, right=0.96,
               xlab_room=0.95, legend=lg)
singles.export(fig, axes[1], "cnm_sexfreq_women", "Women in open relationships don't report less sex with their "
               "partner", f"{wom_both['Once a month or less']:.0%} of open-both-ways women have sex with their partner "
               f"once a month or less, vs 39% of monogamous women. Only 5 open-both-ways women.", SF, size=(9, 6.2),
               left=0.17, right=0.96, xlab_room=0.95, legend=lg)
```

### `gss_panel_breakups.py`

```python
"""GSS panels 2006-2014 and 2016/18-2020: do married people with outside partners who accept extramarital sex split
up less often than those who condemn it?

Data: GSS panel files (2006, 2008, 2010 three-wave panels, waves two years apart; 2020 panel, 2016 or 2018 -> 2020).
Unit: a person-transition from wave t to the next wave. At wave t the respondent is married (MARITAL = 1) and
answered PARTNERS (sex partners in the past 12 months) and XMARSEX (extramarital sex is 1 always wrong, 2 almost
always wrong, 3 wrong only sometimes, 4 not wrong at all). Outcome: divorced or separated at the next wave (MARITAL 3
or 4); widowed and missing excluded. Outside-sex proxy: 2+ partners in the past year while married. Unweighted
(panel weights differ across files); people can contribute two transitions.
Writes notebooks/cnm/gss_panel_breakups.csv (transition-level extract) and prints the cut.
"""
from pathlib import Path

import numpy as np
import pandas as pd

ROOT = Path(__file__).resolve().parents[1] / "us_public_data" / "gss_panel"
FILES = {"2006": ("GSS_2006_Panel_Stata/GSS_panel06w123_R6a - Stata.dta", [("1", "2"), ("2", "3")]),
         "2008": ("GSS_2008_Panel_stata/GSS_panel08w123_R6 - stata.dta", [("1", "2"), ("2", "3")]),
         "2010": ("GSS_2010_Panel_stata/GSS_panel2010w123_R6 - stata.dta", [("1", "2"), ("2", "3")]),
         "2020": ("GSS_2020_panel_stata_1a/gss2020panel_r1a.dta", [("1a", "2"), ("1b", "2")])}
rows = []
for panel, (f, pairs) in FILES.items():
    cols = [f"{v}_{w}" for v in ("marital", "partners", "xmarsex", "sex", "evstray") for p in pairs for w in p]
    d = pd.read_stata(ROOT / f, columns=sorted(set(cols)), convert_categoricals=False)
    for a, b in pairs:
        t = pd.DataFrame({"panel": panel, "from_wave": a, "sex": d[f"sex_{a}"], "partners": d[f"partners_{a}"],
                          "xmarsex": d[f"xmarsex_{a}"], "evstray": d[f"evstray_{a}"], "marital_t": d[f"marital_{a}"],
                          "marital_next": d[f"marital_{b}"]})
        rows.append(t)
x = pd.concat(rows, ignore_index=True)
x = x[(x.marital_t == 1) & x.marital_next.isin([1, 3, 4]) & x.partners.between(0, 8) & x.xmarsex.between(1, 4)].copy()
x["split"] = x.marital_next.isin([3, 4]).astype(int)
x["outside"] = (x.partners >= 2).astype(int)
x["condemn"] = x.xmarsex.isin([1, 2]).astype(int)
x.to_csv(Path(__file__).with_name("gss_panel_breakups.csv"), index=False)
if __name__ == "__main__":
    g = x.groupby(["outside", "condemn"]).split.agg(["sum", "count", "mean"])
    print(g)
    print(x[x.outside == 1].groupby(["sex", "condemn"]).split.agg(["sum", "count", "mean"]))
    print(x.groupby("outside").split.agg(["sum", "count", "mean"]))
```

### `cnm_breakup_chart.py`

```python
"""Two-year breakup rates: married people with outside partners, split into true CNM vs basically cheating.

Data: GSS panels (2006, 2008, 2010 three-wave panels; 2020 panel), built by gss_panel_breakups.py. Unit: a
person-transition between waves two years apart. At the first wave the respondent is married and answered PARTNERS
(past-year sex partners) and XMARSEX; outcome is divorced or separated at the next wave. Men and women pooled,
unweighted. Outside partners = 2+ sex partners in the past year while married.

Panel A (observed): breakup rate for married people with 0-1 past-year partners, and for those with outside partners
split by attitude: accepting (extramarital sex "wrong only sometimes" or "not wrong at all") vs condemning ("always" or
"almost always wrong"). 90% intervals from Beta(k+1, n-k+1).

Panel B (separated, Monte Carlo, 200,000 draws, seed 20261215): each attitude group is a mix of true CNM and cheating.
Using the same assumptions as the CNM Monte Carlo run (runs/2026-12-13-cnm-montecarlo, assumptions.md):
- a_C ~ U(0.05, 0.40): share of true-CNM people who still condemn extramarital sex;
- a_X ~ U(0.66, 0.90): share of cheaters who condemn it;
- p ~ Beta: observed condemning share among those with outside partners (36 of 56).
The consensual share is s = (a_X - p) / (a_X - a_C), clipped to [0, 1]. The CNM share of the condemning group is
s a_C / p and of the accepting group s (1 - a_C) / (1 - p). With the two observed group breakup rates (Beta draws),
two equations give the breakup rate of true CNM and of cheating couples, each clipped to [0, 1]. Draws where the two
groups' compositions differ by less than 5 points (s near 0) are dropped, since they carry no information.

Caveats: 56 transitions with outside partners (12 breakups); the CNM rate is barely identified. Attitudes are a proxy
for which kind of arrangement someone is in, not a measure of it. Two-year horizon matches HCMST's 2020-2022
breakups (32% of people expecting a non-exclusive partner vs 3%).

Writes ~/Desktop/Recent Projects/Substack Notes/cnm_breakups_wm.png, the unwatermarked original under Unwatermarked
graphs/, and notebooks/cnm/cnm_breakup_results.csv.
Run: uv run --with matplotlib,pillow,fonttools,pandas python notebooks/cnm/cnm_breakup_chart.py
"""
import subprocess
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
sys.path.insert(0, str(HERE))
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402
from gss_panel_breakups import x  # noqa: E402

NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
N, SEED = 200_000, 20261215


def counts(mask):
    s = x[mask]
    return int(s.split.sum()), len(s)


k0, n0 = counts(x.outside == 0)
ka, na = counts((x.outside == 1) & (x.condemn == 0))
kc, nc = counts((x.outside == 1) & (x.condemn == 1))

rng = np.random.default_rng(SEED)
p = rng.beta(nc + 1, na + 1, N)
b_con = rng.beta(kc + 1, nc - kc + 1, N)
b_acc = rng.beta(ka + 1, na - ka + 1, N)
b_none = rng.beta(k0 + 1, n0 - k0 + 1, N)
a_C = rng.uniform(0.05, 0.40, N)
a_X = rng.uniform(0.66, 0.90, N)
s = np.clip((a_X - p) / (a_X - a_C), 0, 1)
w_con = s * a_C / p
w_acc = np.minimum(s * (1 - a_C) / (1 - p), 1)
ok = (w_acc - w_con) > 0.05
diff = (b_acc - b_con) / np.where(ok, w_acc - w_con, 1)
b_X = b_con - w_con * diff
b_C = b_X + diff
clipped = ((b_C < 0) | (b_C > 1) | (b_X < 0) | (b_X > 1)) & ok
b_C, b_X = np.clip(b_C, 0, 1)[ok], np.clip(b_X, 0, 1)[ok]


def q(v):
    return dict(median=float(np.median(v)), p05=float(np.quantile(v, .05)), p95=float(np.quantile(v, .95)))


res = {"No outside partners": dict(k=k0, n=n0, **q(b_none)),
       "Outside partners, accepting": dict(k=ka, n=na, **q(b_acc)),
       "Outside partners, condemning": dict(k=kc, n=nc, **q(b_con)),
       "True CNM (separated)": dict(k=None, n=None, **q(b_C)),
       "Basically cheating (separated)": dict(k=None, n=None, **q(b_X))}
out_csv = pd.DataFrame(res).T
out_csv["observed_rate"] = [k0 / n0, ka / na, kc / nc, np.nan, np.nan]
out_csv.to_csv(HERE / "cnm_breakup_results.csv")
extra = dict(dropped=float(1 - ok.mean()), clipped=float(clipped[ok].mean()),
             P_cheat_gt_cnm=float((b_X > b_C).mean()))
print(out_csv.round(3).to_string())
print(extra)

pb.apply()
fig, axes = plt.subplots(1, 2, figsize=(12.5, 6.6), gridspec_kw=dict(width_ratios=[3, 2.3]))
fig.subplots_adjust(left=0.05, right=0.98, top=0.72, bottom=0.25, wspace=0.22)
fig.text(0.02, 0.945, "Married people with outside partners split up 5x as often, and cheating looks worse than open "
         "arrangements", fontsize=16, fontweight=700, color=pb.INK)
fig.text(0.02, 0.9, "Divorced or separated two years later. GSS panels 2006–2014 and 2016/18–2020, married men and "
         "women. Outside partners = 2+ sex partners in the past year.\nWhiskers are 90% intervals.", fontsize=11,
         color=pb.INK2, va="top", linespacing=1.4)


def bars(ax, items, ymax):
    for i, (lab, key, col) in enumerate(items):
        r = res[key]
        v, lo, hi = r["median"] * 100, r["p05"] * 100, r["p95"] * 100
        if r["k"] is not None:
            v = r["k"] / r["n"] * 100
        ax.bar(i, v, width=0.6, color=col)
        ax.plot([i + 0.36] * 2, [lo, hi], color=pb.INK2, lw=1.1, marker="_", ms=6)
        ax.text(i, v + 1.0, f"{v:.0f}%", ha="center", va="bottom", fontsize=12, fontweight=700, color=pb.INK)
        sub = f"\n{r['k']} of {r['n']:,}" if r["k"] is not None else ""
        ax.text(i, -2.2, lab + sub, ha="center", va="top", fontsize=9.5, color=pb.INK, linespacing=1.25)
    ax.set_xticks([])
    ax.set_ylim(0, ymax)
    ax.set_xlim(-0.6, len(items) - 0.4)
    ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")


ax = axes[0]
bars(ax, [("No outside\npartners", "No outside partners", pb.NAVY),
          ("Outside partners,\naccepts affairs", "Outside partners, accepting", pb.GRAYS[0]),
          ("Outside partners,\ncondemns affairs", "Outside partners, condemning", pb.GRAYS[2])], 50)
ax.set_title("A  Observed: by attitude to extramarital sex", loc="left", fontsize=12.5, fontweight=700, pad=12)

ax = axes[1]
bars(ax, [("True CNM", "True CNM (separated)", pb.GRAYS[0]),
          ("Basically\ncheating", "Basically cheating (separated)", pb.RED)], 50)
ax.axhline(res["No outside partners"]["k"] / res["No outside partners"]["n"] * 100, color=pb.NAVY, lw=1,
           ls=(0, (3, 3)))
ax.text(1.62, res["No outside partners"]["k"] / res["No outside partners"]["n"] * 100 + 0.8, "no outside\npartners",
        fontsize=8.5, color=pb.NAVY, ha="right", va="bottom", linespacing=1.15)
ax.set_title("B  Separated: true CNM vs basically cheating", loc="left", fontsize=12.5, fontweight=700, pad=12)

fig.text(0.02, 0.025,
         f"Source: General Social Survey panels (NORC), unweighted person-transitions. B separates A's two attitude "
         f"groups into true CNM and cheating using the CNM Monte Carlo's assumptions: 5–40% of\npeople in agreed open "
         f"relationships and 66–90% of cheaters condemn extramarital sex. Cheating is higher than CNM in "
         f"{extra['P_cheat_gt_cnm']:.0%} of draws. Only {na + nc} transitions have outside partners, so the CNM range "
         f"is wide.\nHCMST shows the same gap: 32% of people expecting a non-exclusive partner in 2020 had split by "
         f"2022, vs 3% of the rest.",
         fontsize=8.5, color=pb.MUTED, va="bottom", linespacing=1.5)

out = NOTES / "Unwatermarked graphs" / "cnm_breakups.png"
wm = NOTES / "cnm_breakups_wm.png"
fig.savefig(out, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(out), str(wm)], check=True)
print("wrote", wm)

# single-panel versions
import singles  # noqa: E402

BF = ("Source: General Social Survey panels 2006–2014 and 2016/18–2020 (NORC), unweighted person-transitions; married "
      "men and women. Divorced or separated at the next wave, two years later. Outside partners = 2+ sex partners in "
      "the past year. Whiskers are 90% intervals.")
singles.export(fig, axes[0], "cnm_breakup_attitude", "Married people with outside partners split up about 5x as often",
               "Divorced or separated two years later, by outside partners and attitude to extramarital sex.",
               BF + " Accepts = extramarital sex wrong only sometimes or not at all.", size=(8, 6.4), left=0.1,
               xlab_room=0.85)
singles.export(fig, axes[1], "cnm_breakup_cnm_vs_cheating",
               f"Cheating couples split up about {res['Basically cheating (separated)']['median']:.0%} of the time in "
               f"two years; true CNM couples about {res['True CNM (separated)']['median']:.0%}",
               "Estimated two-year breakup rates, separated from the attitude groups. The dashed line is married "
               "people without outside partners.",
               BF + f" Separation uses the CNM Monte Carlo's assumptions: 5–40% of people in agreed open relationships "
               f"and 66–90% of cheaters condemn extramarital sex. Cheating is higher in {extra['P_cheat_gt_cnm']:.0%} "
               f"of draws. Only {na + nc} transitions have outside partners, so the CNM range is wide.",
               size=(6.8, 6.4), left=0.13, xlab_room=0.6)
```

### `cnm_timing_chart.py`

```python
"""Which comes first, low partner sex or non-exclusivity? Two single charts from the HCMST panel.

Data: How Couples Meet and Stay Together 2017-2022 v2.2 (Rosenfeld et al.), men in man-woman couples. Partner-sex
frequency was asked in all three waves (2017, 2020, 2022): "During the last 12 months, about how often did you have
sex with [partner]?", 1 once a day or more ... 5 once a month or less. "Low sex" = once a month or less. Exclusivity:
wave 2 (2020) asked only w2_p_monogamy ("Do you expect [partner] to have sexual activity only with you?"); wave 3
(2022) asked that and w3_monogamy ("Do YOU expect to have sex only with [partner]?"). Non-exclusive in 2022 = no to
either. Same couple = no breakup or partner death reported in wave 3 (w3_relationship_end_combo == 0).

1. Forward test (cnm_timing_forward): men who in 2020 expected their partner to be exclusive and were with the same
   partner in 2022. Share non-exclusive in 2022, by whether they reported low sex in 2017 or in 2020. Weighted by
   w3_combo_weight; 90% intervals from 4,000 bootstrap resamples of men. Caveat: the 2020 item asks only about the
   partner's expected exclusivity, so a man already planning to stray himself in 2020 counts as "exclusive".
2. Trajectory (cnm_timing_trajectory): men in man-woman couples in 2022, same partner, split by 2022 exclusivity.
   Weighted share reporting low sex at each wave they answered (weight w3_combo_weight). HCMST didn't ask about
   exclusivity in 2017, so some of the 2022 non-exclusive men may already have been non-exclusive then; the 2017 gap
   is "at least five years earlier", not proof that low sex came first.

Writes ~/Desktop/Recent Projects/Substack Notes/CNM single graphs/cnm_timing_forward_wm.png and
cnm_timing_trajectory_wm.png (unwatermarked under Unwatermarked graphs/CNM single graphs/), and
notebooks/cnm/cnm_timing_results.csv.
Run: uv run --with matplotlib,pillow,fonttools,pandas,numpy python notebooks/cnm/cnm_timing_chart.py
"""
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402
import singles  # noqa: E402

DTA = HERE.parent / "us_public_data" / "hcmst" / "hcmst_2017_2022_v2.2.dta"
COLS = ["w3_ppgender", "w2_same_sex_couple", "w3_same_sex_couple", "w2_p_monogamy", "w3_monogamy", "w3_p_monogamy",
        "w3_relationship_end_combo", "w1_sex_frequency", "w2_sex_frequency", "w3_sex_frequency", "w3_combo_weight"]
h = pd.read_stata(DTA, columns=COLS, convert_categoricals=False)
rng = np.random.default_rng(20261215)


def wrate(y, w, reps=4000):
    y, w = np.asarray(y, float), np.asarray(w, float)
    i = rng.integers(0, len(y), (reps, len(y)))
    b = (y[i] * w[i]).sum(1) / w[i].sum(1)
    return np.average(y, weights=w), *np.quantile(b, [.05, .95])


rows = []
# 1. forward test
f = h[(h.w3_ppgender == 1) & (h.w2_same_sex_couple == 0) & (h.w2_p_monogamy == 1)
      & (h.w3_relationship_end_combo == 0) & h.w3_monogamy.notna() & h.w3_p_monogamy.notna()].copy()
f["ne3"] = ((f.w3_monogamy == 0) | (f.w3_p_monogamy == 0)).astype(int)
for lead, yr in [("w1", 2017), ("w2", 2020)]:
    g = f[f[f"{lead}_sex_frequency"].between(1, 5)]
    for low in (1, 0):
        x = g[(g[f"{lead}_sex_frequency"] == 5) == bool(low)]
        r, lo, hi = wrate(x.ne3, x.w3_combo_weight)
        rows.append(dict(chart="forward", year=yr, group="low sex" if low else "more sex", k=int(x.ne3.sum()),
                         n=len(x), rate=r, p05=lo, p95=hi))
# 2. trajectory
t = h[(h.w3_ppgender == 1) & (h.w3_same_sex_couple == 0) & h.w3_monogamy.notna() & h.w3_p_monogamy.notna()
      & (h.w3_relationship_end_combo.fillna(0) == 0)].copy()
t["ne3"] = ((t.w3_monogamy == 0) | (t.w3_p_monogamy == 0)).astype(int)
for w, yr in [("w1", 2017), ("w2", 2020), ("w3", 2022)]:
    for ne in (1, 0):
        x = t[(t.ne3 == ne) & t[f"{w}_sex_frequency"].between(1, 5)]
        r, lo, hi = wrate(x[f"{w}_sex_frequency"] == 5, x.w3_combo_weight)
        rows.append(dict(chart="trajectory", year=yr, group="non-exclusive 2022" if ne else "exclusive 2022",
                         k=int((x[f"{w}_sex_frequency"] == 5).sum()), n=len(x), rate=r, p05=lo, p95=hi))
res = pd.DataFrame(rows)
res.to_csv(HERE / "cnm_timing_results.csv", index=False)
print(res.round(3).to_string())

pb.apply()
SRC = ("Source: How Couples Meet and Stay Together 2017–2022 v2.2 (Rosenfeld et al.), weighted; men in man–woman "
       "couples still with the same partner in 2022. Low sex = sex with their partner once a month or less in the "
       "past year. Non-exclusive = not expecting themselves or their partner to be exclusive.")

# ---- chart 1: forward
fw = res[res.chart == "forward"]
fig, ax = plt.subplots(figsize=(8, 6.4))
for j, yr in enumerate([2017, 2020]):
    for k, (grp, col) in enumerate([("low sex", pb.RED), ("more sex", pb.NAVY)]):
        r = fw[(fw.year == yr) & (fw.group == grp)].iloc[0]
        xpos = j * 2.6 + k * 1.0
        ax.bar(xpos, r.rate * 100, width=0.8, color=col)
        ax.plot([xpos + 0.48] * 2, [r.p05 * 100, r.p95 * 100], color=pb.INK2, lw=1.1, marker="_", ms=6)
        ax.text(xpos, r.rate * 100 + 0.25, f"{r.rate:.1%}", ha="center", va="bottom", fontsize=12, fontweight=700,
                color=pb.INK)
        ax.text(xpos, -0.3, f"{'Low sex' if grp == 'low sex' else 'More sex'}\n{r.k} of {r.n}", ha="center",
                va="top", fontsize=9.5, color=pb.INK, linespacing=1.3)
    ax.text(j * 2.6 + 0.5, -1.55, f"Sex frequency in {yr}", ha="center", va="top", fontsize=10.5, fontweight=700,
            color=pb.INK2)
ax.set_xticks([])
ax.set_xlim(-0.7, 4.3)
ax.set_ylim(0, 8)
ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
ax.set_title("Became non-exclusive by 2022", loc="left", fontsize=12.5, fontweight=700, pad=12)
low17 = fw[(fw.year == 2017) & (fw.group == "low sex")].iloc[0]
hi17 = fw[(fw.year == 2017) & (fw.group == "more sex")].iloc[0]
singles.export(fig, ax, "cnm_timing_forward",
               "Exclusive men having little sex were somewhat more likely to stop being exclusive, but only 9 switched",
               f"Men who expected their partner to be exclusive in 2020: share non-exclusive by 2022, by earlier sex "
               f"with their partner. With 2017 sex: {low17.rate:.1%} vs {hi17.rate:.1%}. Whiskers are 90% intervals.",
               SRC + " The 2020 item asks only about the partner's exclusivity, so men already planning to stray in "
               "2020 count as exclusive.", size=(8, 6.6), left=0.1, xlab_room=0.85)
plt.close(fig)

# ---- chart 2: trajectory
tr = res[res.chart == "trajectory"]
fig, ax = plt.subplots(figsize=(8, 6.4))
for grp, col, lab in [("exclusive 2022", pb.NAVY, "Exclusive in 2022"), ("non-exclusive 2022", pb.RED,
                                                                        "Non-exclusive in 2022")]:
    d = tr[tr.group == grp].sort_values("year")
    ax.fill_between(d.year, d.p05 * 100, d.p95 * 100, color=col, alpha=0.12, lw=0)
    ax.plot(d.year, d.rate * 100, color=col, lw=2.4, marker="o", ms=7)
    for r in d.itertuples():
        ax.text(r.year, r.rate * 100 + (3 if grp.startswith("non") else -3.2), f"{r.rate:.0%}", ha="center",
                va="bottom" if grp.startswith("non") else "top", fontsize=11.5, fontweight=700, color=pb.INK)
    last = d.iloc[-1]
    ax.text(2022.25, last.rate * 100, f"{lab}\n(n={int(d.n.min())}–{int(d.n.max())})", va="center", fontsize=10,
            color=pb.INK, fontweight=700, linespacing=1.25)
ax.set_xticks([2017, 2020, 2022])
ax.set_xlim(2016.5, 2024.2)
ax.set_ylim(0, 100)
ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
ax.tick_params(axis="x", length=0)
ax.set_title("Sex with their partner once a month or less", loc="left", fontsize=12.5, fontweight=700, pad=12)
n17, x17 = tr[(tr.year == 2017) & (tr.group == "non-exclusive 2022")].iloc[0], \
    tr[(tr.year == 2017) & (tr.group == "exclusive 2022")].iloc[0]
n22, x22 = tr[(tr.year == 2022) & (tr.group == "non-exclusive 2022")].iloc[0], \
    tr[(tr.year == 2022) & (tr.group == "exclusive 2022")].iloc[0]
singles.export(fig, ax, "cnm_timing_trajectory",
               "Non-exclusive men's low-sex gap was there five years earlier, then tripled",
               f"Men in man–woman couples, grouped by whether they were exclusive in 2022. The gap in low sex was "
               f"{(n17.rate - x17.rate) * 100:.0f} points in 2017 and {(n22.rate - x22.rate) * 100:.0f} points in 2022. "
               "Shading is 90% intervals.",
               SRC + " HCMST didn't ask about exclusivity in 2017, so some of these men may already have been "
               "non-exclusive then.", size=(8, 6.6), left=0.1, right=0.97, xlab_room=0.45)
plt.close(fig)
```

### `cnm_healthy_cnm.py`

```python
"""How many CNM couples are "healthy", and how do healthy CNM couples do on happiness and sex?

Question: consensually non-monogamous (CNM) couples are a mix of (a) troubled couples (unhappy, little partner sex,
high breakup) and (b) healthy couples with no real problems who chose CNM. What share are healthy, and how often are
healthy CNM couples both happy and having sex 3+ times a week?

"Healthy" = looks like the average monogamous couple. Two independent routes, each a Monte Carlo (200,000 draws,
seed 20261216):

A. HCMST 2022 profile matching. Among people in man-woman couples, 7.9% of the openly non-exclusive (4 of 46) both
   rate their relationship "excellent" and have partner sex more than once a month, vs 36.7% of monogamous people
   (392 of 1,110), weighted. If healthy non-exclusive couples show this profile at the monogamous rate and troubled ones
   at 0-3% (uniform), the healthy share of the non-exclusive group is (p_NE - t) / (p_mono - t). Converted to a share
   of CNM couples by dividing by the consensual share of the non-exclusive group (Beta(13.1, 13.7): median 49%, 90%
   35-66%, the NSSHB route of runs/2026-12-13-cnm-montecarlo) and multiplying by the share of healthy-looking
   non-exclusive people who are consensual rather than cheating (uniform 0.7-1.0). Clipped to [0, 1].
B. Levine et al. 2018 (NSSHB 2012, probability sample). Adjusted relationship-happiness gaps vs monogamous: open
   relationships -0.47 (95% CI -0.87 to -0.07), nonconsensual non-monogamy (cheating) -0.69 (-0.98 to -0.40), drawn as
   normals. If healthy CNM couples are as happy as monogamous ones and troubled CNM couples as unhappy as cheating
   couples, the healthy share is 1 - gap_open / gap_cheating. Clipped to [0, 1].
A third route, breakups, was tried and dropped: exclusive couples rating their relationship fair or poor in 2020
split up only 9% of the time by 2022 (9 of 86), far below the non-exclusive group's 32%, so no data-based "troubled"
breakup rate can separate a healthy group (the only bound is healthy share <= 70%).

Healthy CNM couples' outcomes: the run's model.py with d = 0 (monogamous-level happiness) and f = 1 (monogamous-level
partner sex), other assumptions as in the run, including outside sex for the active share. 100,000 draws.
Consistency: with 38% healthy at d = 0, the troubled 62% must sit about 0.45 SD below monogamous couples to produce
the overall open-relationship gap (about -0.28 SD), close to Levine's cheating couples (about -0.44 SD).

Writes two single charts to ~/Desktop/Recent Projects/Substack Notes/CNM single graphs/ (cnm_healthy_share_wm.png,
cnm_couples_healthy_cnm_wm.png; unwatermarked under Unwatermarked graphs/CNM single graphs/) and
notebooks/cnm/cnm_healthy_results.csv.
Run: uv run --with matplotlib,pillow,fonttools,pandas,numpy,scipy python notebooks/cnm/cnm_healthy_cnm.py
"""
import json
import sys
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
RUN = HERE.parents[1] / "runs" / "2026-12-13-cnm-montecarlo"
sys.path.insert(0, str(Path.home() / "_watermark"))
sys.path.insert(0, str(RUN))
import pb_style as pb  # noqa: E402
import singles  # noqa: E402
import model as M  # noqa: E402

rng = np.random.default_rng(20261216)
N = 200_000
c = rng.beta(13.1, 13.7, N)
p_ne = rng.beta(4 + 1, 46 - 4 + 1, N)
p_mono = rng.beta(392 + 1, 1110 - 392 + 1, N)
t = rng.uniform(0, 0.03, N)
q = rng.uniform(0.7, 1.0, N)
pi_ne = np.clip((p_ne - t) / (p_mono - t), 0, 1)
h_a = np.clip(pi_ne * q / c, 0, 1)
d_open = rng.normal(-0.47, 0.204, N)
d_x = rng.normal(-0.69, 0.148, N)
h_b = np.clip(1 - d_open / d_x, 0, 1)
h_all = np.concatenate([h_a, h_b])


def summ(v):
    return dict(median=float(np.median(v)), p05=float(np.quantile(v, .05)), p95=float(np.quantile(v, .95)),
                mean=float(np.mean(v)))


R = {"healthy_routeA_hcmst": summ(h_a), "healthy_routeB_levine": summ(h_b), "healthy_pooled": summ(h_all),
     "healthy_share_of_nonexclusive_hcmst": summ(pi_ne)}
inp = M.load_inputs()
sim = M.simulate(inp, n=100_000, seed=M.SEED + 7, fixed={"d": 0.0, "f": 1.0})
CATS = ["happy_rich", "happy_not_rich", "rich_not_happy", "neither"]
for k in CATS:
    R[f"healthy_cnm_{k}"] = summ(sim[f"couples_cnm_{k}"])
base = json.loads((RUN / "results.json").read_text())
pd.DataFrame(R).T.to_csv(HERE / "cnm_healthy_results.csv")
print(pd.DataFrame(R).T.round(3).to_string())

pb.apply()
SRC_A = ("Route 1: How Couples Meet and Stay Together 2022, weighted: 7.9% of openly non-exclusive people in man–woman "
         "couples (4 of 46) rate their relationship excellent and have partner sex more than monthly, vs 36.7% of "
         "monogamous people. Route 2: Levine et al. 2018 (NSSHB 2012): open relationships' happiness gap vs monogamy "
         "is about two-thirds of cheating couples' gap.")

# ---- chart 1: healthy share
fig, ax = plt.subplots(figsize=(8, 6))
rows = [("HCMST profile matching", R["healthy_routeA_hcmst"], pb.GRAYS[0]),
        ("NSSHB happiness gaps\n(Levine et al. 2018)", R["healthy_routeB_levine"], pb.GRAYS[1]),
        ("Both routes pooled", R["healthy_pooled"], pb.RED)]
for j, (lab, r, col) in enumerate(rows):
    ax.barh(j, r["median"] * 100, height=0.56, color=col)
    ax.plot([r["p05"] * 100, r["p95"] * 100], [j + 0.36] * 2, color=pb.INK2, lw=1.1, marker="|", ms=6)
    ax.text(2, j, f"{r['median']:.0%}", va="center", fontsize=12, fontweight=700, color="white")
ax.set_yticks(range(3), [r[0] for r in rows])
ax.set_ylim(2.75, -0.5)
ax.set_xlim(0, 100)
ax.xaxis.set_major_formatter(lambda v, _: f"{v:.0f}%")
ax.tick_params(axis="y", length=0, labelsize=10)
ax.grid(axis="y", visible=False)
ax.set_title("Share of CNM couples that look healthy", loc="left", fontsize=12.5, fontweight=700, pad=12)
hp = R["healthy_pooled"]
singles.export(fig, ax, "cnm_healthy_share",
               f"Best guess: about {round(hp['median'] * 10)} in 10 consensually non-monogamous couples look healthy, but the "
               "range is wide",
               f"Estimated share of CNM couples that look like an average monogamous couple on happiness and sex: "
               f"about {hp['median']:.0%}, with a 90% range of {hp['p05']:.0%}–{hp['p95']:.0%}. Two independent "
               "routes; whiskers are 90% intervals.",
               SRC_A + " Monte Carlo, 200,000 draws per route; assumptions on the methods page.",
               size=(8, 6.2), left=0.27, right=0.95, xlab_room=0.45)
plt.close(fig)

# ---- chart 2: 100 healthy CNM couples
LIGHT = "#dcdad4"
CAT = [("happy_rich", "Both happy and having\nsex 3+ times a week", pb.RED),
       ("happy_not_rich", "Both happy,\nless sex", pb.NAVY),
       ("rich_not_happy", "Sex 3+ times a week,\nnot both happy", pb.GRAYS[1]),
       ("neither", "Neither", LIGHT)]
m = np.array([R[f"healthy_cnm_{k}"]["mean"] for k, _, _ in CAT])
cnt = np.floor(m).astype(int)
cnt[0] = int(round(m[0]))
rest = m[1:] * (100 - cnt[0]) / m[1:].sum()
cnt[1:] = np.floor(rest).astype(int)
for i in np.argsort(-(rest - cnt[1:]))[: 100 - cnt.sum()]:
    cnt[1 + i] += 1
fig, ax = plt.subplots(figsize=(8, 6))
cells = [col for (_, _, col), n in zip(CAT, cnt) for _ in range(n)]
for idx, col in enumerate(cells):
    r_, c_ = divmod(idx, 10)
    ax.add_patch(plt.Rectangle((c_, 9 - r_), 0.88, 0.88, color=col, lw=0))
for (k, lab, col), n, y in zip(CAT, cnt, [8.7, 6.2, 3.7, 1.2]):
    s = R[f"healthy_cnm_{k}"]
    ax.add_patch(plt.Rectangle((10.35, y - 0.3), 0.6, 0.6, color=col, lw=0))
    ax.text(11.25, y, f"{n}", fontsize=15, fontweight=700, color=pb.RED if k == "happy_rich" else pb.INK,
            va="center")
    ax.text(12.55, y + 0.08, lab, fontsize=9.5, color=pb.INK, va="bottom", linespacing=1.15)
    ax.text(12.55, y - 0.08, f"range {s['p05']:.0f}–{s['p95']:.0f}", fontsize=8.5, color=pb.MUTED, va="top")
ax.set_xlim(-0.1, 18.6)
ax.set_ylim(-0.3, 10)
ax.set_aspect("equal")
ax.set_anchor("N")
ax.axis("off")
ax.set_title("100 healthy CNM couples", loc="left", fontsize=12.5, fontweight=700, pad=12)
mono = base["couples_mono_happy_rich"]["mean"]
singles.export(fig, ax, "cnm_couples_healthy_cnm",
               f"Even healthy CNM couples rarely clear the bar: about {cnt[0]} in 100 are happy and having sex 3+ "
               "times a week",
               f"Healthy = as happy as monogamous couples, with as much partner sex, plus outside partners. Monogamous "
               f"couples: about {mono:.0f} in 100. Frequent sex is rare for everyone, so happiness alone doesn't move "
               "the red count much.",
               "Monte Carlo, 100,000 draws: How Couples Meet and Stay Together 2022 (monogamous happiness and sex "
               "frequency, weighted) plus assumed outside sex for the 30–70% of CNM people with active outside "
               "partners. Happy = both partners rate the relationship excellent. CNM = both partners openly agreed "
               "either may have sex with others. Ranges are 90% intervals. If CNM couples are also assumed to have "
               "much more sex overall, the red count rises to about 25.",
               size=(8, 6.2), left=0.05, right=0.98, xlab_room=0.2)
plt.close(fig)
```

### `cnm_flowchart.py`

```python
"""Flowchart: should you try consensual non-monogamy (CNM)? Each step is annotated with the evidence behind it.

Not a model output; a decision guide built on the CNM analysis in this folder and runs/2026-12-13-cnm-montecarlo.
Evidence per step (all man-woman couples unless noted):
- Libido: Aella's Big Kink Survey (adults 18-32, opt-in): 35% of the hornier men vs 20% of the least horny prefer a
  non-monogamous relationship style (cnm_charts.py, chart 1 C).
- Happy and frequent sex: Monte Carlo, about 5 in 100 monogamous couples have both partners rating the relationship
  excellent and sex 3+ times a week (cnm_couples_waffle.py).
- Kids (dropped from the chart 2026-12-16 because the data shows no difference): No study found measures desire for children by relationship style (Moors,
  Gesselman & Garcia 2021 note they didn't measure it). HCMST 2022, ages 25-49: 53% of non-exclusive vs 51% of
  monogamous respondents have children under 18 at home (weighted; age- and sex-adjusted odds ratio 0.72, 95% CI
  0.34-1.5). Polyamory community surveys find many parents (Canadian 2016 survey: 23% living full-time with a child;
  3Fun app 2024: 56% parents; both self-selected).
- Only the sex?: cnm_healthy_cnm.py: with about 38% of CNM couples healthy, the troubled rest must sit about 0.45 SD
  below monogamous couples on happiness, close to Levine et al.'s cheating couples. HCMST: exclusive couples rating the
  relationship fair or poor in 2020 split by 2022 only 9% of the time (9 of 86) vs 32% of non-exclusive couples.
- Jealousy: Moors et al. 2021, among single adults who had engaged in polyamory: 32.8% found the emotional side effects
  too difficult, 21.1% found themselves too possessive, 29.3% would not do it again (Table 2).
- Partner: HCMST 2022, 1.4% of partnered women (6 of 544, weighted) are in open-both-ways relationships. Moors et al.
  2021 (Singles in America, N=3,438 single US adults): 16.8% express some desire for polyamory (would consider, want to
  try, fantasize, or only consider), men about 3x as likely as women (OR 2.97), which implies roughly 10% of single
  women. One-sided non-exclusivity is basically cheating: estimated two-year breakup about 28% (GSS panels,
  cnm_breakup_chart.py).
- Try CNM: about 4 in 10 CNM couples look healthy (cnm_healthy_cnm.py, 90% range 0-90%); true CNM couples' estimated
  two-year breakup about 10% (0-44%); healthy CNM couples about 7 in 100 happy and 3+ a week (cnm_healthy_cnm.py).

Writes ~/Desktop/Recent Projects/Substack Notes/CNM single graphs/cnm_flowchart_wm.png (unwatermarked under
Unwatermarked graphs/CNM single graphs/).
Run: uv run --with matplotlib,pillow,fonttools python notebooks/cnm/cnm_flowchart.py
"""
import sys
from pathlib import Path

import matplotlib.pyplot as plt
from matplotlib.patches import FancyBboxPatch

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402
import singles  # noqa: E402

pb.apply()
fig, ax = plt.subplots(figsize=(9, 11))
ax.set_xlim(0, 100)
ax.set_ylim(0, 120)
ax.axis("off")

QX, OX = 27, 76           # question column, outcome column
QW, QH, OW, OH = 40, 8.6, 38, 8.6


def box(x, y, w, h, text, kind):
    face, edge, ink, weight = {"q": ("white", pb.NAVY, pb.INK, 700),
                               "out": ("#eeedea", "#eeedea", pb.INK, 700),
                               "go": (pb.RED, pb.RED, "white", 700)}[kind]
    ax.add_patch(FancyBboxPatch((x - w / 2, y - h / 2), w, h, boxstyle="round,pad=0.4,rounding_size=1.8",
                                fc=face, ec=edge, lw=1.6))
    ax.text(x, y, text, ha="center", va="center", fontsize=11.5, fontweight=weight, color=ink, linespacing=1.25)


def arrow(x1, y1, x2, y2, label=None, lx=0, ly=0):
    ax.annotate("", xy=(x2, y2), xytext=(x1, y1),
                arrowprops=dict(arrowstyle="-|>", color=pb.INK2, lw=1.3, mutation_scale=14, shrinkA=0, shrinkB=0))
    if label:
        ax.text((x1 + x2) / 2 + lx, (y1 + y2) / 2 + ly, label, ha="center", va="center", fontsize=10,
                fontweight=700, color=pb.INK2, bbox=dict(fc=pb.SURFACE, ec="none", pad=1.5))


def note(x, y, text, ha="center"):
    ax.text(x, y, text, ha=ha, va="top", fontsize=8.6, color=pb.INK2, linespacing=1.35)


ys = [112, 92, 72, 52, 32]
qs = ["How high is your libido?", "Is your relationship happy,\nwith sex 3+ times a week?",
      "Is the only problem the sex?", "Could you handle your partner\nsleeping with other people?",
      "Does your partner genuinely\nwant it too?"]
answers = [("High", "Low"), ("No", "Yes"), ("Yes", "No"), ("Yes", "No"), ("Yes", "No")]
outs = ["Monogamy is the\neasy default", "Stay put: you're one of\nthe ~5 in 100 couples",
        "Fix the relationship,\nor leave it", "Stay monogamous",        "Don't. One-sided is\nbasically cheating"]
qnotes = ["Hornier men are likelier to prefer non-monogamy:\n35% of the hornier vs 20% of the least horny (Aella).",
          "Only about 5 in 100 monogamous couples\nare both happy and having sex 3+ a week.",
          "Troubled CNM couples look about as unhappy\nas cheating couples: opening up doesn't\nseem to rescue a bad relationship.",
          "The top reported problem: a third of those\nwho tried polyamory found the emotional side\neffects too hard (Moors et al. 2021).",
          "1.4% of partnered women are in open-both-ways\nrelationships; ~10% of single women say they'd\n"
          "consider or want to try polyamory."]
onotes = ["", "", "Unhappy exclusive couples split up only\n9% in two years; non-exclusive, 32%.",
          "21% found themselves too possessive;\n29% wouldn't do it again.", "Cheating couples: about 28% split\nup within two years."]
for i, (y, q) in enumerate(zip(ys, qs)):
    box(QX, y, QW, QH, q, "q")
    note(QX + 3.5, y - QH / 2 - 1.6, qnotes[i])
    box(OX, y, OW, OH, outs[i], "out")
    if onotes[i]:
        note(OX, y - OH / 2 - 1.6, onotes[i])
    arrow(QX + QW / 2 + 0.4, y, OX - OW / 2 - 0.4, y, answers[i][1])
    nxt = ys[i + 1] if i < len(ys) - 1 else 10
    ax_x = QX - QW / 2 + 3.5
    arrow(ax_x, y - QH / 2 - 0.6, ax_x, nxt + QH / 2 + 0.6, answers[i][0], lx=-3.6)
box(QX, 10, QW, QH, "Try CNM", "go")
note(OX - OW / 2 - 1, 13.5, "About 4 in 10 CNM couples look healthy. True CNM\ncouples split up about 10% of the time "
     "in two years.\nEven healthy ones: about 7 in 100 are happy and\nhaving sex 3+ a week (vs 5 monogamous).",
     ha="left")

singles.export(fig, ax, "cnm_flowchart", "Should you try consensual non-monogamy? A flowchart",
               "The path to a good open relationship is narrow: high libido, a relationship whose only problem is "
               "the sex, no serious jealousy, and a partner who genuinely wants it. Notes under each step give the evidence.",
               "Sources: How Couples Meet and Stay Together 2022 (weighted); Aella Big Kink Survey (opt-in, ages 18–32); "
               "Moors, Gesselman & Garcia 2021 (Singles in America); GSS panels 2006–2020; Levine et al. 2018 (NSSHB). "
               "Couple figures are Monte Carlo estimates with wide ranges.",
               size=(9, 13.2), left=0.03, right=0.99, title_room=0.13, xlab_room=0.075, panel_title="")
```

### `cnm_who_open_chart.py`

```python
"""Who is open? Man-woman couples split by which partner is expected to have sex with others.

Data: How Couples Meet and Stay Together (HCMST) 2017-2022 v2.2, man-woman couples (w3_same_sex_couple == 0).
One respondent per couple answers both exclusivity items about the same named partner, in wave 3 (2022):
w3_monogamy ("Do YOU expect to have sex only with [partner]?") and w3_p_monogamy ("Do you expect [partner] to have
sexual activity only with you?"); 0 = no. The respondent's sex (w3_ppgender, 1 = male) maps the two answers onto
him and her: "him only" = he is expected to have sex with others and she is not, "her only" the reverse, "both" and
"neither". Weighted by w3_combo_weight.

Outcomes (2022, weighted): relationship quality excellent (w3_rel_qual == 1); sex drought, partner sex once a month or
less (w3_sex_frequency == 5); living together, inferred as not being asked the questions put only to couples who live
apart (w3_why_not_cohab, w3_how_often). Breakups (panel D) use a different definition because wave 2 (2020) asked
only about the partner (w2_p_monogamy, 2 = no): men reporting that she is open vs women reporting that he is open,
split by 2022 (w3_relationship_end_combo 1 or 2; partner deaths dropped), weighted by w2_combo_weight. The
respondent's own exclusivity is unknown in that panel.
Whiskers: 90% Wilson intervals on the Kish effective sample size. With 8 "her only" respondents, every comparison
here is suggestive at best.

Writes cnm_who_open_results.csv and ~/Desktop/Recent Projects/Substack Notes/CNM single graphs/cnm_who_open_wm.png.
Run: uv run --with matplotlib,pillow,fonttools,pandas,numpy python notebooks/cnm/cnm_who_open_chart.py
"""
import subprocess
import sys
import textwrap
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402
import singles  # noqa: E402

HERE = Path(__file__).resolve().parent
h = pd.read_stata(HERE.parent / "us_public_data" / "hcmst" / "hcmst_2017_2022_v2.2.dta", convert_categoricals=False)


def wprop(x, w, z=1.645):
    x, w = np.asarray(x, float), np.asarray(w, float)
    p = np.average(x, weights=w)
    n = w.sum() ** 2 / (w ** 2).sum()
    c = (p + z * z / (2 * n)) / (1 + z * z / n)
    hw = z * np.sqrt(p * (1 - p) / n + z * z / (4 * n * n)) / (1 + z * z / n)
    return p, max(c - hw, 0), min(c + hw, 1)


t = h[(h.w3_same_sex_couple == 0) & h.w3_monogamy.notna() & h.w3_p_monogamy.notna()].copy()
male = t.w3_ppgender == 1
him = np.where(male, t.w3_monogamy == 0, t.w3_p_monogamy == 0)
her = np.where(male, t.w3_p_monogamy == 0, t.w3_monogamy == 0)
t["grp"] = np.select([him & her, him, her], ["Both open", "Him only", "Her only"], default="Neither (monogamous)")
t["exc"] = t.w3_rel_qual == 1
t["drought"] = t.w3_sex_frequency == 5
t["together"] = ~(t.w3_why_not_cohab.notna() | t.w3_how_often.notna())
ORDER = ["Neither (monogamous)", "Him only", "Her only", "Both open"]
COL = {"Neither (monogamous)": pb.NAVY, "Him only": pb.GRAYS[2], "Her only": pb.RED, "Both open": pb.GRAYS[0]}

rows = []
for g in ORDER:
    d = t[t.grp == g]
    share = np.average(t.grp == g, weights=t.w3_combo_weight)
    for k, col in [("exc", "exc"), ("drought", "drought"), ("together", "together")]:
        dd = d[d[col].notna()] if k != "drought" else d[d.w3_sex_frequency.notna()]
        p, lo, hi = wprop(dd[col], dd.w3_combo_weight)
        rows.append(dict(panel=k, group=g, n=len(dd), share_of_couples=share, p=p, lo=lo, hi=hi))

b = h[(h.w2_same_sex_couple == 0) & h.w2_p_monogamy.isin([1, 2]) & h.w3_relationship_end_combo.isin([0, 1, 2])].copy()
b["split"] = b.w3_relationship_end_combo.isin([1, 2])
bm = b.w3_ppgender == 1
for g, m in [("Neither (monogamous)", b.w2_p_monogamy == 1), ("Him only", (~bm) & (b.w2_p_monogamy == 2)),
             ("Her only", bm & (b.w2_p_monogamy == 2))]:
    d = b[m]
    p, lo, hi = wprop(d.split, d.w2_combo_weight)
    rows.append(dict(panel="split", group=g, n=len(d), share_of_couples=np.nan, p=p, lo=lo, hi=hi))
res = pd.DataFrame(rows)
res.to_csv(HERE / "cnm_who_open_results.csv", index=False)
print(res.round(3).to_string())

pb.apply()
fig, axes = plt.subplots(2, 2, figsize=(10, 8.6))
PANELS = [("exc", "A  Rates the relationship excellent"), ("drought", "B  Sex with partner monthly or less"),
          ("together", "C  Lives with partner"), ("split", "D  Split up 2020–22, by which partner\n"
                                                           "     the other reported as open")]
for ax, (k, ttl) in zip(axes.flat, PANELS):
    r = res[res.panel == k].set_index("group").reindex([g for g in ORDER if g in set(res[res.panel == k].group)])
    y = np.arange(len(r))[::-1]
    ax.barh(y, r.p * 100, color=[COL[g] for g in r.index], height=0.62)
    ax.errorbar(r.p * 100, y, xerr=[(r.p - r.lo) * 100, (r.hi - r.p) * 100], fmt="none", ecolor=pb.INK2,
                elinewidth=1, capsize=3)
    for yi, (g, rr) in zip(y, r.iterrows()):
        ax.text(rr.hi * 100 + 2, yi, f"{rr.p * 100:.0f}%", va="center", fontsize=10, fontweight=700, color=pb.INK)
    ax.set_yticks(y)
    lab = ({"Neither (monogamous)": "Partner exclusive", "Him only": "He's open", "Her only": "She's open"}
           if k == "split" else {g: g.replace(" (monogamous)", "") for g in ORDER})
    ax.set_yticklabels([f"{lab[g]}  (n={int(rr.n):,})" for g, rr in r.iterrows()], fontsize=9.5)
    ax.set_xlim(0, 112)
    ax.set_xticks([0, 25, 50, 75, 100])
    ax.set_xticklabels([f"{v}%" for v in [0, 25, 50, 75, 100]], fontsize=9)
    ax.grid(axis="x", color=pb.GRID, lw=0.8)
    ax.set_axisbelow(True)
    ax.tick_params(axis="y", length=0)
    ax.set_title(ttl, loc="left", fontsize=11, fontweight=700, pad=8)

sh = res[res.panel == "exc"].set_index("group").share_of_couples
title = "When only one partner is open, it's usually him, and neither version looks happy"
sub = (f"Man–woman couples by who is expected to have sex with others: him only {sh['Him only'] * 100:.1f}% of couples, "
       f"her only {sh['Her only'] * 100:.1f}%, both {sh['Both open'] * 100:.1f}%. Whiskers are 90% intervals; "
       "with 8 'her only' couples the gaps between the open groups are not reliable.")
foot = ("Source: How Couples Meet and Stay Together 2017–2022 (Rosenfeld, Thomas & Hausen), 2022 wave, weighted. One "
        "partner answers about both. Panel D uses the 2020 wave, which asked only about the partner, so 'she's open' "
        "means men reporting she is open (his own status unknown), and vice versa; 3 of 10 and 3 of 12 split. "
        "Living together is inferred from questions asked only of couples living apart.")
W, H = 10, 8.6
fig.text(0.05, 1 - 0.32 / H, textwrap.fill(title, 80), fontsize=15, fontweight=700, color=pb.INK, va="top")
fig.text(0.05, 1 - 0.68 / H, textwrap.fill(sub, 118), fontsize=10.5, color=pb.INK2, va="top", linespacing=1.4)
fig.text(0.05, 0.2 / H, textwrap.fill(foot, 150), fontsize=8, color=pb.MUTED, va="bottom", linespacing=1.5)
fig.subplots_adjust(left=0.2, right=0.97, top=0.79, bottom=0.14, wspace=0.75, hspace=0.45)

raw, wm = singles.RAW / "cnm_who_open.png", singles.OUT / "cnm_who_open_wm.png"
fig.savefig(raw, dpi=200, facecolor=pb.SURFACE)
subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(raw), str(wm),
                "--methods", singles.SLUG], check=True, capture_output=True)
print("wrote", wm)

# ------------------------------------------------------------------ single: how common each arrangement is
# Share of man-woman couples (2022, weighted) in each open arrangement; 90% weighted bootstrap (2,000 draws, seed
# 20261216). Appended to cnm_who_open_results.csv as panel "incidence".
rng = np.random.default_rng(20261216)
INC = [("Both open", "Both open"), ("Him only", "Only he's open\n(she's exclusive)"),
       ("Her only", "Only she's open\n(he's exclusive)")]
w = t.w3_combo_weight.to_numpy(float)
idx = rng.integers(0, len(t), (2000, len(t)))
inc = []
for g, lab in INC:
    x = (t.grp == g).to_numpy(float)
    bs = (x[idx] * w[idx]).sum(1) / w[idx].sum(1)
    inc.append(dict(panel="incidence", group=g, n=int(x.sum()), share_of_couples=np.nan,
                    p=np.average(x, weights=w), lo=np.quantile(bs, .05), hi=np.quantile(bs, .95)))
inc = pd.DataFrame(inc)
pd.concat([res, inc]).to_csv(HERE / "cnm_who_open_results.csv", index=False)
print(inc.round(4).to_string())

fig2, ax2 = plt.subplots(figsize=(8, 5))
y = np.arange(len(inc))[::-1]
ax2.barh(y, inc.p * 100, color=[COL[g] for g in inc.group], height=0.6)
ax2.errorbar(inc.p * 100, y, xerr=[(inc.p - inc.lo) * 100, (inc.hi - inc.p) * 100], fmt="none", ecolor=pb.INK2,
             elinewidth=1, capsize=3)
for yi, (_, rr) in zip(y, inc.iterrows()):
    ax2.text(rr.hi * 100 + 0.08, yi, f"{rr.p * 100:.1f}%", va="center", fontsize=11, fontweight=700, color=pb.INK)
ax2.set_yticks(y)
ax2.set_yticklabels([f"{lab}\n{int(rr.n)} of {len(t):,} couples" for (_, lab), (_, rr) in zip(INC, inc.iterrows())],
                    fontsize=10)
ax2.set_xlim(0, 3.6)
ax2.set_xticks([0, 1, 2, 3])
ax2.set_xticklabels(["0%", "1%", "2%", "3%"])
ax2.grid(axis="x", color=pb.GRID, lw=0.8)
ax2.set_axisbelow(True)
ax2.tick_params(axis="y", length=0)
ax2.set_title("Share of man–woman couples", loc="left", fontsize=12, fontweight=700, pad=10)
singles.export(fig2, ax2, "cnm_who_open_incidence",
               "When only one partner is open, it's him about three times as often as her",
               f"Share of man–woman couples in each open arrangement, 2022. About {inc.p.sum() * 100:.1f}% of couples "
               "have any open arrangement; the rest expect each other to be exclusive. Whiskers are 90% intervals.",
               "Source: How Couples Meet and Stay Together 2017–2022 (Rosenfeld, Thomas & Hausen), 2022 wave, "
               "weighted. One partner answers for both: whether they expect to have sex only with their partner, and "
               "whether they expect the partner to. 'Only she's open' rests on 8 couples, so the 3x ratio is rough.",
               size=(8, 5.6), left=0.3, right=0.95, title_room=0.5, xlab_room=0.45, panel_title="Share of man–woman couples")

# ------------------------------------------------------------------ single: split-up rates by type, with comparisons
# 2020 -> 2022 breakups (w3_relationship_end_combo 1 or 2; partner deaths dropped), weighted by w2_combo_weight.
# Types from the 2020 wave, which asked only whether the partner is expected to be exclusive (w2_p_monogamy):
# "he's open" = a woman reported he is open; "she's open" = a man reported she is open (the reporter's own status is
# unknown, so "both open" can't be split out). Comparisons: monogamous (partner exclusive) and dead-bedroom monogamous
# (partner exclusive, partner sex once a month or less in 2020, w2_sex_frequency == 5), both directly standardized to
# the age distribution of the open couples (four bands of w2_ppage, open couples' survey weights).
# 90% intervals: weighted bootstrap, 2,000 draws.
b = h[(h.w2_same_sex_couple == 0) & h.w2_p_monogamy.isin([1, 2]) & h.w3_relationship_end_combo.isin([0, 1, 2])].copy()
b["split"] = b.w3_relationship_end_combo.isin([1, 2]).astype(float)
bm2 = b.w2_ppgender == 1
b["typ"] = np.select([b.w2_p_monogamy == 1, (~bm2) & (b.w2_p_monogamy == 2)], ["mono", "he"], default="she")
b["dead"] = (b.typ == "mono") & (b.w2_sex_frequency == 5)
b["band"] = pd.cut(b.w2_ppage, [0, 34, 49, 64, 120], labels=False)
op = b[b.typ != "mono"]
std_w = op.groupby("band").w2_combo_weight.sum() / op.w2_combo_weight.sum()


def split_rate(d, standardize):
    if not standardize:
        return np.average(d.split, weights=d.w2_combo_weight)
    r = d.groupby("band").apply(lambda x: np.average(x.split, weights=x.w2_combo_weight))
    return float((r.reindex(std_w.index).fillna(0) * std_w).sum())


SPL = [("mono", "Monogamous\n(age-matched)", b[b.typ == "mono"], True),
       ("dead", "Monogamous, dead bedroom\n(sex monthly or less; age-matched)", b[b.dead], True),
       ("he", "He's open\n(reported by her)", b[b.typ == "he"], False),
       ("she", "She's open\n(reported by him)", b[b.typ == "she"], False)]
COL2 = {"mono": pb.NAVY, "dead": "#8fa9cf", "he": pb.GRAYS[2], "she": pb.RED}
spl = []
for key, lab, d, stdz in SPL:
    bs = [split_rate(d.iloc[rng.integers(0, len(d), len(d))], stdz) for _ in range(2000)]
    spl.append(dict(panel="split_by_type", group=key, n=len(d), share_of_couples=np.nan, p=split_rate(d, stdz),
                    lo=np.quantile(bs, .05), hi=np.quantile(bs, .95), events=int(d.split.sum()),
                    raw=split_rate(d, False)))
spl = pd.DataFrame(spl)
pd.concat([res, inc, spl]).to_csv(HERE / "cnm_who_open_results.csv", index=False)
print(spl.round(4).to_string())

fig3, ax3 = plt.subplots(figsize=(8, 5))
y = np.arange(len(spl))[::-1]
ax3.barh(y, spl.p * 100, color=[COL2[k] for k in spl.group], height=0.6)
ax3.errorbar(spl.p * 100, y, xerr=[(spl.p - spl.lo) * 100, (spl.hi - spl.p) * 100], fmt="none", ecolor=pb.INK2,
             elinewidth=1, capsize=3)
for yi, (_, rr) in zip(y, spl.iterrows()):
    ax3.text(rr.hi * 100 + 1.2, yi, f"{rr.p * 100:.0f}%", va="center", fontsize=11, fontweight=700, color=pb.INK)
ax3.set_yticks(y)
ax3.set_yticklabels([f"{lab}\n{int(rr.events)} of {int(rr.n):,} split" for (_, lab, _, _), (_, rr)
                     in zip(SPL, spl.iterrows())], fontsize=9.5)
ax3.set_xlim(0, 85)
ax3.set_xticks([0, 20, 40, 60, 80])
ax3.set_xticklabels([f"{v}%" for v in [0, 20, 40, 60, 80]])
ax3.grid(axis="x", color=pb.GRID, lw=0.8)
ax3.set_axisbelow(True)
ax3.tick_params(axis="y", length=0)
ax3.set_title("Split up within two years", loc="left", fontsize=12, fontweight=700, pad=10)
m_raw, d_raw = spl.set_index("group").loc[["mono", "dead"], "raw"]
singles.export(fig3, ax3, "cnm_who_open_splits",
               "Open couples split up far more often than monogamous ones, even those in a dead bedroom",
               "Share of man–woman couples that split up between 2020 and 2022, by whether one partner said the other "
               "was open in 2020. The monogamous comparisons are adjusted to the open couples' ages. "
               "Whiskers are 90% intervals.",
               "Source: How Couples Meet and Stay Together 2017–2022 (Rosenfeld, Thomas & Hausen), weighted. The 2020 "
               "wave asked only about the partner, so the reporter's own status is unknown and 'both open' can't be "
               "separated. Dead bedroom = partner exclusive and sex once a month or less in 2020. Before age "
               f"matching: monogamous {m_raw * 100:.1f}%, dead bedroom {d_raw * 100:.1f}%. Among married couples, adjusting "
               "for age, low sex does raise the odds of splitting about 2.5x (2017–22), in line with NSFH; it is "
               "diluted here by dating couples and by the survey's lowest answer including monthly sex. Open groups "
               "rest on 12 and 10 couples.",
               size=(8, 6.2), left=0.36, right=0.95, title_room=0.5, xlab_room=0.45)


# ------------------------------------------------------------------ singles of panels A-C of the four-panel chart
FOOT = ("Source: How Couples Meet and Stay Together 2017–2022 (Rosenfeld, Thomas & Hausen), 2022 wave, weighted. One "
        "partner answers for both: whether they expect to have sex only with their partner, and whether they expect "
        "the partner to. 'Her only' rests on 8 couples, so gaps between the open groups are not reliable.")
for ax, name, title, sub in [
        (axes[0, 0], "cnm_who_open_excellent", "Open couples rarely rate their relationship excellent",
         "Share rating their relationship excellent, man–woman couples in 2022, by who is expected to have sex with "
         "others. Whiskers are 90% intervals."),
        (axes[0, 1], "cnm_who_open_sexmonthly", "Sex droughts are most common when both partners are open",
         "Share having sex with their partner once a month or less, man–woman couples in 2022, by who is expected "
         "to have sex with others. Whiskers are 90% intervals."),
        (axes[1, 0], "cnm_who_open_together", "Open couples are much less likely to live together",
         "Share living with their partner, man–woman couples in 2022, by who is expected to have sex with others. "
         "Living together is inferred from questions asked only of couples living apart. Whiskers are 90% "
         "intervals.")]:
    singles.export(fig, ax, name, title, sub, FOOT, size=(8, 5.8), left=0.3, right=0.95, title_room=0.5,
                   xlab_room=0.45)
```
