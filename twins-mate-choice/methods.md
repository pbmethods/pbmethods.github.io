# Identical twins share almost everything except who they fall for: twin studies of mate choice and taste

<p class="meta">Methodology for a chart from <a href="https://performativebafflement.substack.com/">Performative Bafflement</a>. Updated 2026-11-30.</p>

![chart 1](chart.png)

<p class="ai">For AI fact-checking: the plain-text version of this page is at <a href="methods.md">https://pbmethods.github.io/twins-mate-choice/methods.md</a>. It contains the full method, the result tables and the complete code that produced the chart.</p>

## Method

### `twins_mate_choice_chart.py`

```text
Identical twins share almost everything except who they fall for: three twin-study results in one chart.

All numbers are transcribed from published tables (no microdata); they are also written to twins_mate_choice_data.csv.

Panel A. Lykken & Tellegen (1993), "Is human mating adventitious or the result of lawful choice? A twin study of
  mate selection", Journal of Personality and Social Psychology 65(1):56-68, Tables 4 and 5. Minnesota Twin Registry,
  married twins aged 35-55. A one-page "Choices" questionnaire asked each twin how their own choices compared with
  their cotwin's (clothes, household furnishings: almost identical / quite similar = "similar"; not very similar /
  very different = "dissimilar") and how they felt about the cotwin's vacations and job (would love / like it =
  "liked"; ho-hum / hate it = "disliked"), and how they felt about the cotwin's fiance(e) when the twin first
  decided to marry ("could have fallen for" / "really liked" = liked; "would not have chosen" / "would rather have
  stayed single" = disliked; the neutral "no strong feeling" is the remainder). Shown: identical (MZ) twins, both
  sexes pooled, 288 MZ twins (DZ: 259). Percentages exclude "can't answer". The bottom row is Table 5: the spouses
  of MZ twins (n = 233) describing how they felt about their partner's identical twin when they first met.
  DZ values (for the footnote): clothes 40/32, furnishings 41/31, vacations 61/10, job 42/27, cotwin's spouse 37/40;
  spouses of DZ twins about the DZ cotwin 25/44.

Panel B. Zietsch, Verweij, Heath & Martin (2011), "Variation in human mate choice: simultaneously investigating
  heritability, parental influence, sexual imprinting, and assortative mating", American Naturalist 177(5):605-616,
  Tables 2 and 4. Australian Twin Registry, 1988-90 surveys, 22,861 twins, parents and partners. For each trait:
  the correlation between identical twins themselves (Table 2), and the correlation between the partners of a pair
  of identical twins, raw (Table 4, not adjusted for assortative mating) - i.e., how alike the two people an
  identical-twin pair chose are. Female and male MZ pairs are pooled with inverse-variance weights from the
  reported standard errors; same-sex DZ pairs likewise. "All 13 traits": twins = simple mean of the 13 MZ trait
  correlations; partners = the paper's "Overall" estimate, pooled. Partner resemblance is partly assortative
  mating (each twin picks someone like themselves, and the twins are alike); after regressing out the twin's own
  trait values the overall partner correlation falls to .05-.10 (Table 4 lower half).

Panel C. Share of individual differences explained by additive genes (A, from twin models):
  - Height 75%, extraversion 46%, neuroticism 39%: Zietsch et al. 2011 Table 3 (uncorrected for assortative mating).
  - Face-identity recognition ability 68%: Germine et al. (2015), Current Biology 25:2684-2689, citing the same
    registry (Wilmer et al. 2010).
  - Individual taste in facial attractiveness 22%: Germine et al. 2015, 547 MZ + 214 DZ pairs rating 200 faces;
    "taste" = the part of a person's ratings not shared with the crowd mean (MZ r = .22, DZ r = .09; AE model).
  - Individual impressions of attractiveness 30%, trustworthiness 29%: Sutherland et al. (2020), PNAS
    117(19):10218-10224, Table 1, best-fit AE models, 333 MZ + 157 DZ pairs.
  - Who you actually end up with ("mate choice") ~5%: Zietsch et al. 2011, overall heritability of mate choice
    across 13 partner traits, 4% (men) and 6% (women), not significant; familial effects < 13% at the upper bound.
  The remainder in the taste rows is personal (non-shared) environment plus measurement error; shared family
  environment was ~0 in both face studies.

Not charted (in CAVEATS.md): Rushton & Bons (2005, Psychological Science) reported a larger genetic component in
partner similarity (~34%) from 174 MZ and 148 DZ pairs; Zietsch et al. note their own figures imply ~18%, not
significant. Waller & Shaver (1994, Psychological Science) found romantic love styles to be essentially not
heritable, unlike other personality traits.

Run: uv run --with matplotlib,pillow,fonttools,pandas python twins_mate_choice_chart.py
Writes ~/Desktop/Recent Projects/Substack Notes/Dating/twins_mate_choice_wm.png (original in Unwatermarked graphs/).
```

## Results

### `twins_mate_choice_data.csv`

| panel | item | measure | mz_positive_pct | mz_negative_pct | mz_twin_r | mz_partners_r | dz_partners_r | stranger_age_school_r | stranger_age_school_trait_r | genetic_share_pct | kind | source |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| A | Their clothes | similar to mine | 76.000 | 8.000 |  |  |  |  |  |  |  |  |
| A | Their home furnishings | similar to mine | 64.000 | 16.000 |  |  |  |  |  |  |  |  |
| A | Their vacations | liked | 80.000 | 6.000 |  |  |  |  |  |  |  |  |
| A | Their job | liked | 59.000 | 16.000 |  |  |  |  |  |  |  |  |
| A | Their choice of spouse | liked | 39.000 | 38.000 |  |  |  |  |  |  |  |  |
| A | Spouse's view of the partner's identical twin | liked | 39.000 | 30.000 |  |  |  |  |  |  |  |  |
| B | Height |  |  |  | 0.855 | 0.150 | -0.084 | 0.035 | 0.069 |  |  |  |
| B | Body mass index |  |  |  | 0.694 | 0.095 | -0.148 | 0.034 | 0.108 |  |  |  |
| B | Education |  |  |  | 0.650 | 0.326 | 0.215 | 0.357 | 0.357 |  |  |  |
| B | Religiosity |  |  |  | 0.620 | 0.364 | 0.331 | 0.011 | 0.490 |  |  |  |
| B | Social attitudes |  |  |  | 0.630 | 0.286 | 0.233 | 0.021 | 0.282 |  |  |  |
| B | Income |  |  |  | 0.374 | 0.245 | 0.333 | 0.097 | 0.112 |  |  |  |
| B | Average of these 6 |  |  |  | 0.637 | 0.244 | 0.147 | 0.093 | 0.236 |  |  |  |
| C | Height |  |  |  |  |  |  |  |  | 75.000 | body | Zietsch 2011 |
| C | Recognising faces (ability) |  |  |  |  |  |  |  |  | 68.000 | body | Germine 2015 |
| C | Extraversion |  |  |  |  |  |  |  |  | 46.000 | body | Zietsch 2011 |
| C | Neuroticism |  |  |  |  |  |  |  |  | 39.000 | body | Zietsch 2011 |
| C | Your own taste in faces |  |  |  |  |  |  |  |  | 22.000 | taste | Germine 2015 |
| C | Whose face looks attractive |  |  |  |  |  |  |  |  | 30.000 | taste | Sutherland 2020 |
| C | Whose face looks trustworthy |  |  |  |  |  |  |  |  | 29.000 | taste | Sutherland 2020 |
| C | Who you end up with |  |  |  |  |  |  |  |  | 5.000 | choice | Zietsch 2011 |

## Notes and caveats

# Caveats

- **Panel A is recalled feelings from decades later.** Lykken & Tellegen's twins were 35–55 and were asked how they
  felt about their twin's fiancé(e) when the twin first decided to marry. Memory of that feeling may be coloured by
  how the marriage turned out. The spouses' row was asked about the moment they first met their partner's twin, also
  in retrospect. "Liked" and "disliked" do not add to 100%: the remainder chose "no strong feeling".
- **A 1993 sample of established marriages.** All panel A respondents were married Minnesota twins, recruited from a
  registry. Short relationships and people who never married are not represented. The same applies, with
  relationships from one month to 60 years, to panel B.
- **Panel B partner correlations are raw.** They include assortative mating: each twin tends to pick someone like
  themselves, and the twins are alike, so their partners end up somewhat alike for that reason alone. Net of that,
  the overall correlation between identical twins' partners is .05–.10 (Zietsch et al. 2011, Table 4). Female and male
  pairs are pooled with inverse-variance weights from the reported standard errors. "All 13 traits" for the twins is
  a simple mean of the 13 trait correlations; for partners it is the paper's own overall estimate.
- **Panel B measures traits, not people.** Partners could differ on height, education and personality and still be
  "the same type" on something unmeasured, such as faces or smell. Zietsch et al. raise this themselves. Panel A,
  where twins judged the actual person, points the same way.
- **The genetic shares in panel C are from different studies, samples and methods.** Height and personality come from
  the same Australian registry as panel B. The face-taste numbers are from smaller samples (547 + 214 and 333 + 157
  twin pairs) with wide intervals: Germine et al. report 22% (95% CI 14–29%), Sutherland et al. 30% (20–39%) for
  attractiveness. The ~5% for mate choice is the overall heritability of partners' traits, 4% for men and 6% for
  women, not significantly different from zero; familial effects are below 13% at the upper bound.
- **"Taste" is measured carefully.** In the face studies, a person's taste is the part of their ratings that the
  crowd average doesn't explain, and it is reliable (test–retest .52–.75). So the low genetic share is not just
  noise: most of the reliable part comes from each person's own experience. Unreliable measurement does inflate the
  non-genetic share somewhat.
- **There is a dissenting study.** Rushton & Bons (2005, Psychological Science; 174 identical and 148 fraternal pairs)
  reported that about a third of the tendency to pick similar partners and friends was genetic. Zietsch et al. note
  that Rushton & Bons's own partner correlations imply about 18%, not significant, and their sample is far smaller.
  Rushton's wider body of work is controversial; the 2005 paper is cited here only for completeness.
- **Related but not charted.** Waller & Shaver (1994, Psychological Science) found that romantic "love styles"
  (Lee's six styles) are essentially not heritable, unlike most personality traits, which fits the same picture.
  Germine et al. (2015) also report that about half of the variation in face ratings is shared across people and
  half is individual.

## Code

Run in the order listed. Data paths point at the author's local copies of the public datasets named in each docstring.

### `twins_mate_choice_chart.py`

```python
"""Identical twins share almost everything except who they fall for: three twin-study results in one chart.

All numbers are transcribed from published tables (no microdata); they are also written to twins_mate_choice_data.csv.

Panel A. Lykken & Tellegen (1993), "Is human mating adventitious or the result of lawful choice? A twin study of
  mate selection", Journal of Personality and Social Psychology 65(1):56-68, Tables 4 and 5. Minnesota Twin Registry,
  married twins aged 35-55. A one-page "Choices" questionnaire asked each twin how their own choices compared with
  their cotwin's (clothes, household furnishings: almost identical / quite similar = "similar"; not very similar /
  very different = "dissimilar") and how they felt about the cotwin's vacations and job (would love / like it =
  "liked"; ho-hum / hate it = "disliked"), and how they felt about the cotwin's fiance(e) when the twin first
  decided to marry ("could have fallen for" / "really liked" = liked; "would not have chosen" / "would rather have
  stayed single" = disliked; the neutral "no strong feeling" is the remainder). Shown: identical (MZ) twins, both
  sexes pooled, 288 MZ twins (DZ: 259). Percentages exclude "can't answer". The bottom row is Table 5: the spouses
  of MZ twins (n = 233) describing how they felt about their partner's identical twin when they first met.
  DZ values (for the footnote): clothes 40/32, furnishings 41/31, vacations 61/10, job 42/27, cotwin's spouse 37/40;
  spouses of DZ twins about the DZ cotwin 25/44.

Panel B. Zietsch, Verweij, Heath & Martin (2011), "Variation in human mate choice: simultaneously investigating
  heritability, parental influence, sexual imprinting, and assortative mating", American Naturalist 177(5):605-616,
  Tables 2 and 4. Australian Twin Registry, 1988-90 surveys, 22,861 twins, parents and partners. For each trait:
  the correlation between identical twins themselves (Table 2), and the correlation between the partners of a pair
  of identical twins, raw (Table 4, not adjusted for assortative mating) - i.e., how alike the two people an
  identical-twin pair chose are. Female and male MZ pairs are pooled with inverse-variance weights from the
  reported standard errors; same-sex DZ pairs likewise. "All 13 traits": twins = simple mean of the 13 MZ trait
  correlations; partners = the paper's "Overall" estimate, pooled. Partner resemblance is partly assortative
  mating (each twin picks someone like themselves, and the twins are alike); after regressing out the twin's own
  trait values the overall partner correlation falls to .05-.10 (Table 4 lower half).

Panel C. Share of individual differences explained by additive genes (A, from twin models):
  - Height 75%, extraversion 46%, neuroticism 39%: Zietsch et al. 2011 Table 3 (uncorrected for assortative mating).
  - Face-identity recognition ability 68%: Germine et al. (2015), Current Biology 25:2684-2689, citing the same
    registry (Wilmer et al. 2010).
  - Individual taste in facial attractiveness 22%: Germine et al. 2015, 547 MZ + 214 DZ pairs rating 200 faces;
    "taste" = the part of a person's ratings not shared with the crowd mean (MZ r = .22, DZ r = .09; AE model).
  - Individual impressions of attractiveness 30%, trustworthiness 29%: Sutherland et al. (2020), PNAS
    117(19):10218-10224, Table 1, best-fit AE models, 333 MZ + 157 DZ pairs.
  - Who you actually end up with ("mate choice") ~5%: Zietsch et al. 2011, overall heritability of mate choice
    across 13 partner traits, 4% (men) and 6% (women), not significant; familial effects < 13% at the upper bound.
  The remainder in the taste rows is personal (non-shared) environment plus measurement error; shared family
  environment was ~0 in both face studies.

Not charted (in CAVEATS.md): Rushton & Bons (2005, Psychological Science) reported a larger genetic component in
partner similarity (~34%) from 174 MZ and 148 DZ pairs; Zietsch et al. note their own figures imply ~18%, not
significant. Waller & Shaver (1994, Psychological Science) found romantic love styles to be essentially not
heritable, unlike other personality traits.

Run: uv run --with matplotlib,pillow,fonttools,pandas python twins_mate_choice_chart.py
Writes ~/Desktop/Recent Projects/Substack Notes/Dating/twins_mate_choice_wm.png (original in Unwatermarked graphs/).
"""
import subprocess
import sys
import textwrap
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

HERE = Path(__file__).resolve().parent
NOTES = Path.home() / "Desktop" / "Recent Projects" / "Substack Notes"
SUB = "Dating"
sys.path.insert(0, str(Path.home() / "_watermark"))
import pb_style as pb  # noqa: E402

pb.apply()
INK, INK2, MUTED = pb.INK, pb.INK2, pb.MUTED
GRID, PALE = "#e4e3df", "#c9c7c1"

# ---- Panel A: Lykken & Tellegen 1993, Tables 4-5 (MZ, % positive, % negative) -----------------------------------
LYKKEN = [
    ("Their clothes", "similar to mine", 76, 8),
    ("Their home furnishings", "similar to mine", 64, 16),
    ("Their vacations", "liked", 80, 6),
    ("Their job", "liked", 59, 16),
    ("Their choice of spouse", "liked", 39, 38),
    ("Spouse's view of the\npartner's identical twin", "liked", 39, 30),
]

# ---- Panel B: Zietsch et al. 2011, Table 2 (twins) and Table 4 raw (partners); (r, se) female, male ------------
TRAITS = ["BMI", "Height", "Education", "Income", "Religiosity", "Attitudes", "Neuroticism", "Extraversion",
          "Psychoticism", "Harm avoidance", "Novelty seeking", "Reward dependence", "Persistence"]
MZ_TWIN = {"BMI": [(.69, .01), (.71, .02)], "Height": [(.84, .01), (.87, .01)],
           "Education": [(.64, .01), (.69, .02)], "Income": [(.32, .03), (.47, .04)],
           "Religiosity": [(.62, .01), (.62, .02)], "Attitudes": [(.64, .01), (.59, .02)],
           "Neuroticism": [(.42, .02), (.36, .03)], "Extraversion": [(.45, .02), (.51, .03)],
           "Psychoticism": [(.35, .02), (.37, .03)], "Harm avoidance": [(.42, .02), (.44, .03)],
           "Novelty seeking": [(.40, .02), (.40, .03)], "Reward dependence": [(.37, .02), (.37, .03)],
           "Persistence": [(.35, .02), (.35, .03)]}
MZ_PARTNERS = {"BMI": [(.02, .07), (.28, .11)], "Height": [(.15, .07), (.15, .12)],
               "Education": [(.35, .03), (.26, .05)], "Income": [(.30, .04), (.12, .06)],
               "Religiosity": [(.38, .02), (.30, .04)], "Attitudes": [(.27, .05), (.31, .06)],
               "Neuroticism": [(.00, .08), (.07, .11)], "Extraversion": [(-.05, .07), (.10, .11)],
               "Overall": [(.18, .018), (.14, .025)]}
DZ_PARTNERS = {"BMI": [(-.24, .12), (.06, .18)], "Height": [(.01, .11), (-.26, .15)],
               "Education": [(.23, .04), (.18, .06)], "Income": [(.37, .05), (.24, .08)],
               "Religiosity": [(.32, .03), (.36, .05)], "Attitudes": [(.18, .08), (.30, .09)],
               "Neuroticism": [(.04, .12), (.32, .17)], "Extraversion": [(-.13, .12), (-.29, .14)],
               "Overall": [(.15, .026), (.12, .036)]}
B_ROWS = ["Height", "BMI", "Education", "Religiosity", "Attitudes", "Income", "Average of these 6"]
B_LABEL = {"Attitudes": "Social attitudes", "BMI": "Body mass index"}

# ---- Panel C: % of individual differences due to additive genes -------------------------------------------------
GENES = [
    ("Height", 75, "body", "Zietsch 2011"),
    ("Recognising faces (ability)", 68, "body", "Germine 2015"),
    ("Extraversion", 46, "body", "Zietsch 2011"),
    ("Neuroticism", 39, "body", "Zietsch 2011"),
    ("Your own taste in faces", 22, "taste", "Germine 2015"),
    ("Whose face looks attractive", 30, "taste", "Sutherland 2020"),
    ("Whose face looks trustworthy", 29, "taste", "Sutherland 2020"),
    ("Who you end up with", 5, "choice", "Zietsch 2011"),
]


def pooled(pairs):
    w = np.array([1 / s ** 2 for _, s in pairs])
    return float((w * np.array([r for r, _ in pairs])).sum() / w.sum())


def panel_b_data():
    st = pd.read_csv(HERE / "stranger_baseline.csv").set_index("trait")
    rows = []
    for t in B_ROWS[:-1]:
        lab = B_LABEL.get(t, t)
        rows.append(dict(trait=lab, mz_twins=pooled(MZ_TWIN[t]), mz_partners=pooled(MZ_PARTNERS[t]),
                         dz_partners=pooled(DZ_PARTNERS[t]), stranger=st.loc[lab, "stranger_r"],
                         stranger_same=st.loc[lab, "stranger_same_trait_r"]))
    b = pd.DataFrame(rows)
    avg = b.drop(columns="trait").mean().to_dict()
    return pd.concat([b, pd.DataFrame([dict(trait=B_ROWS[-1], **avg)])], ignore_index=True)


def save(fig, name):
    orig = NOTES / "Unwatermarked graphs" / SUB / f"{name}.png"
    wm = NOTES / SUB / f"{name}_wm.png"
    orig.parent.mkdir(parents=True, exist_ok=True)
    wm.parent.mkdir(parents=True, exist_ok=True)
    fig.savefig(orig, dpi=200)
    plt.close(fig)
    subprocess.run([sys.executable, str(Path.home() / "_watermark" / "watermark.py"), "7", str(orig), str(wm)],
                   check=True)
    print("wrote", wm)


def ptitle(ax, letter, text, sub):
    ax.text(0, 1.13, f"{letter}  {text}", transform=ax.transAxes, fontsize=12.5, fontweight="bold", ha="left")
    ax.text(0, 1.06, sub, transform=ax.transAxes, fontsize=9.6, color=INK2, ha="left", va="center")


def panel_a(ax):
    n = len(LYKKEN)
    for i, (label, kind, pos, neg) in enumerate(LYKKEN):
        y = n - 1 - i
        spouse = "spouse" in label.lower()
        ax.barh(y, pos, color=pb.NAVY, height=0.6)
        ax.barh(y, -neg, color=pb.RED if spouse else PALE, height=0.6)
        ax.text(pos + 1.5, y, f"{pos}%", va="center", fontsize=10, fontweight="bold", color=INK)
        ax.text(-neg - 1.5, y, f"{neg}%", va="center", ha="right", fontsize=10, fontweight="bold",
                color=pb.RED if spouse else INK)
        ax.text(-62, y, label, va="center", ha="right", fontsize=10.2, color=INK, linespacing=1.15,
                fontweight="bold" if spouse else "normal")
    ax.axvline(0, color=INK, lw=0.8)
    ax.set_xlim(-60, 100)
    ax.set_ylim(-1.3, n - 0.4)
    ax.set_yticks([])
    ax.set_xticks([])
    for s in ax.spines.values():
        s.set_visible(False)
    ax.text(-3, -0.75, "\u2190 disliked / dissimilar", ha="right", va="top", fontsize=9, color=INK2)
    ax.text(3, -0.75, "liked / similar to mine \u2192", ha="left", va="top", fontsize=9, color=INK2)
    ptitle(ax, "A", "They agree on clothes and holidays, not spouses",
           "Identical twins on their twin's choices (%)")


def panel_b(ax, b):
    n = len(b) + 1                       # one extra row of space for the two-line key
    for i, r in b.iterrows():
        y = n - 2 - i
        last = r.trait == B_ROWS[-1]
        ax.plot([r.mz_partners, r.mz_twins], [y, y], color=GRID, lw=3, zorder=1, solid_capstyle="round")
        ax.scatter(r.stranger, y, s=40, facecolor="white", edgecolor=pb.GRAYS[0], lw=1.3, zorder=2)
        ax.scatter(r.stranger_same, y, s=58, marker="D", color=pb.GRAYS[1], zorder=2)
        ax.scatter(r.mz_twins, y, s=70, color=pb.NAVY, zorder=3)
        ax.scatter(r.mz_partners, y, s=70, color=pb.RED, zorder=3)
        ax.text(-0.42, y, r.trait, ha="right", va="center", fontsize=10.2, color=INK,
                fontweight="bold" if last else "normal")
        if last:
            ax.axhline(y + 0.5, color=GRID, lw=0.8, xmin=0.0, xmax=1)
            ax.text(r.mz_twins, y - 0.55, f"{r.mz_twins:.2f}".lstrip("0"), ha="center", va="top", fontsize=9.5,
                    fontweight="bold", color=INK)
            ax.text(r.mz_partners, y - 0.55, f"{r.mz_partners:.2f}".lstrip("0"), ha="right", va="top", fontsize=9.5,
                    fontweight="bold", color=pb.RED)
            ax.text(r.stranger_same, y - 0.55, f"  {r.stranger_same:.2f}".replace("0.", "."), ha="left", va="top",
                    fontsize=9.5, fontweight="bold", color=pb.GRAYS[1])
    for x, ky, kw, txt in [(-0.37, n + 0.35, dict(s=60, color=pb.NAVY), "identical twins"),
                           (0.25, n + 0.35, dict(s=60, color=pb.RED), "the twins' two partners"),
                           (-0.37, n - 0.25, dict(s=48, marker="D", color=pb.GRAYS[1]),
                            "partners of 2 strangers alike in age, schooling and that trait"),
                           (-0.37, n - 0.85, dict(s=34, facecolor="white", edgecolor=pb.GRAYS[0], lw=1.3),
                            "partners of 2 strangers alike in age and schooling only")]:
        ax.scatter(x, ky, clip_on=False, zorder=3, **kw)
        ax.text(x + 0.035, ky, txt, va="center", fontsize=9, color=INK2)
    for gx in [0.25, 0.5, 0.75, 1.0]:
        ax.plot([gx, gx], [-1.2, n - 1.3], color=GRID, lw=0.6, zorder=0)
    ax.plot([0, 0], [-1.2, n - 1.3], color=INK2, lw=0.6, zorder=0)
    ax.set_xlim(-0.4, 1.0)
    ax.set_ylim(-1.2, n + 0.6)
    ax.set_yticks([])
    ax.set_xticks([0, 0.25, 0.5, 0.75, 1.0])
    ax.set_xticklabels(["0", ".25", ".50", ".75", "1"], fontsize=9.5, color=INK2)
    ax.set_axisbelow(True)
    for s in ax.spines.values():
        s.set_visible(False)
    ax.set_xlabel("Correlation within the pair", fontsize=9.5, color=INK2)
    ptitle(ax, "B", "Twins' partners are no more alike than strangers'",
           "Correlation within the pair")


def panel_c(ax):
    n = len(GENES)
    for i, (label, pct, kind, src) in enumerate(GENES):
        y = n - 1 - i + (0.5 if kind == "body" else 0)
        col = pb.NAVY if kind == "body" else (pb.RED if kind == "choice" else pb.GRAYS[0])
        ax.barh(y, pct, color=col, height=0.62)
        ax.text(pct + 1.5, y, f"{pct}%", va="center", fontsize=10, fontweight="bold", color=INK)
        ax.text(-2, y, label, va="center", ha="right", fontsize=10.2, color=INK,
                fontweight="bold" if kind == "choice" else "normal")
    ax.text(-2, n - 1 + 1.25, "BODY AND ABILITY", ha="right", fontsize=8.5, color=INK2, fontweight="bold")
    ax.text(-2, n - 5 + 0.75, "TASTE AND CHOICE", ha="right", fontsize=8.5, color=INK2, fontweight="bold")
    ax.set_xlim(0, 88)
    ax.set_ylim(-0.6, n + 0.6)
    ax.set_yticks([])
    ax.set_xticks([])
    for s in ax.spines.values():
        s.set_visible(False)
    ptitle(ax, "C", "Genes shape the chooser",
           "% of differences due to genes")


def main():
    b = panel_b_data()
    rows = [dict(panel="A", item=l.replace("\n", " "), measure=k, mz_positive_pct=p, mz_negative_pct=q)
            for l, k, p, q in LYKKEN]
    rows += [dict(panel="B", item=r.trait, mz_twin_r=round(r.mz_twins, 3), mz_partners_r=round(r.mz_partners, 3),
                  dz_partners_r=round(r.dz_partners, 3), stranger_age_school_r=round(r.stranger, 3),
                  stranger_age_school_trait_r=round(r.stranger_same, 3)) for r in b.itertuples()]
    rows += [dict(panel="C", item=l, genetic_share_pct=p, kind=k, source=s) for l, p, k, s in GENES]
    pd.DataFrame(rows).to_csv(HERE / "twins_mate_choice_data.csv", index=False)
    print(b.round(3).to_string(index=False))

    fig = plt.figure(figsize=(17, 8.6))
    fig.text(0.04, 0.94, "Identical twins share almost everything except who they fall for", fontsize=21,
             fontweight="bold", ha="left")
    fig.text(0.04, 0.895, "Same genes, usually the same upbringing, similar tastes in clothes, homes and jobs. "
             "Yet their spouses are no more alike than the spouses of two similar strangers, and many twins "
             "disliked their twin's choice.", fontsize=12, color=INK2, ha="left", va="top")
    axa = fig.add_axes([0.155, 0.23, 0.21, 0.52])
    axb = fig.add_axes([0.49, 0.23, 0.20, 0.52])
    axc = fig.add_axes([0.835, 0.23, 0.12, 0.52])
    panel_a(axa)
    panel_b(axb, b)
    panel_c(axc)
    foot = ("Sources: A, Lykken & Tellegen (1993, J. Personality & Social Psychology), Tables 4-5: Minnesota "
            "Twin Registry, 288 married identical twins aged 35-55 rating their twin's choices, and 233 of their "
            "spouses rating the identical twin of the person they had just picked; the remainder is \"no strong "
            "feeling\". Fraternal twins: 37% liked / 40% disliked their twin's spouse. B, Zietsch et al. (2011, "
            "American Naturalist), Tables 2 and 4: Australian Twin Registry, 22,861 twins, parents and partners; "
            "female and male pairs pooled; partner correlations are raw (net of each twin picking someone like "
            "themselves, .05-.10); fraternal twins' partners .14 on average. Strangers: partners of two unrelated "
            "people of the same sex, 5-year age band and education level (and, for the diamonds, the same quintile "
            "of the trait), computed from US couples in PSID 2019 (height, BMI, education, earnings) and NSFH "
            "1987-88 (religious attendance, a 7-item social-attitudes scale); personality traits have no couples "
            "data and twins' partners correlate ~0 on them. C, Zietsch 2011 Table 3; Germine et al. (2015, "
            "Current Biology); Sutherland et al. (2020, PNAS). \"Taste in faces\" is the part of a person's "
            "attractiveness ratings that the crowd doesn't share. \"Who you end up with\" is the heritability of "
            "partners' traits, 4% for men and 6% for women, not significant.")
    fig.text(0.04, 0.125, textwrap.fill(foot, 230), fontsize=8.6, color=MUTED, ha="left", va="top",
             linespacing=1.4)
    save(fig, "twins_mate_choice")


if __name__ == "__main__":
    main()
```
