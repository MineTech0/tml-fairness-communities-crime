# Presentation 2: fairness interventions (slide texts)

One slide per method, then the three chosen methods and their effect.
All numbers are means over 5 × 5-fold cross-validation, with logistic regression as the base model.
Figures are in `figures/slides/` and `figures/`.

---

## Slide 1: Four ways to intervene

**Figure:** `figures/intervention_methods_explained.png`

- The baseline wrongly flags **18 %** of truly low-crime A=1 communities, against **4 %** of A=0 communities (FPR gap 0.14).
- We tried four kinds of fix: before training (data), during training, and after training (decision).
- All methods are evaluated on the same 25 train/test splits.

---

## Slide 2: Fairness through unawareness

**Figure:** `figures/slides/1b_unaware_proxies.png` (alternative: `figures/slides/1_unaware_how.png`)

**How it works**
- Remove the 10 race variables before training. The model never sees race.

**Result**
- The FPR gap barely changes: 0.14 → 0.13.
- Race is still in the data through proxies: family structure (r = 0.66–0.81), income, poverty and housing
  variables are strongly correlated with the share of Black residents.
- The other features predict A with AUC 0.93.

---

## Slide 3: Reweighing (pre-processing)

**Figure:** `figures/slides/2b_reweighing_before_after.png` (alternative: `figures/slides/2_reweighing_how.png`, the weights)

**How it works**
- Give each training community a weight w = P(A)·P(Y) / P(A, Y).
- Before: 51 % of A=1 communities are high-crime, against 11 % of A=0 communities.
- After weighting, high crime is equally common (30 %) in both groups, so race no longer predicts the label.
- High-crime A=1 communities count less (×0.60) and high-crime A=0 communities count more (×2.69).
- Race is used only in training, not when deciding.

**Result**
- FPR gap 0.14 → **0.07**, TPR gap 0.21 → **0.05**.
- Balanced accuracy 0.818 → 0.795.

---

## Slide 4: Exponentiated gradient (in-processing)

**Figure:** `figures/slides/3_expgrad_how.png`

**How it works**
- Train the model under a constraint: FPR gap ≤ ε (or both FPR and TPR gaps ≤ ε, "equalised odds").
- The algorithm reweights and retrains many times. The final model is a random mix of several models.

**Result**
- A tighter ε gives a smaller gap, but on new data the gap stays above ε.
  With ε = 0.02, the gap on new data is still 0.07–0.08.
- Equalised odds: FPR gap **0.07**, TPR gap **0.08**, balanced accuracy 0.797.

---

## Slide 5: Group-specific thresholds (post-processing)

**Figure:** `figures/slides/4_thresholds_how.png`

**How it works**
- Keep the baseline model, and choose a separate flagging threshold for each group.
- To equalise the FPRs, the threshold for A=0 drops from 0.50 to about 0.12.

**Result**
- FPR gap **0.03**, TPR gap **0.02**, balanced accuracy 0.799.
- But the gap closes by flagging more A=0 communities. The A=0 false-flag rate rises from 0.04 to 0.16, while the A=1
  rate does not fall.
- The method needs race at decision time.

---

## Slide 6: The three chosen methods

Best method of each type:

| Type | Method | Why chosen |
|---|---|---|
| Pre-processing | **Reweighing** | Smallest gaps among the methods that do not use race when deciding; simple and deterministic |
| In-processing | **ExpGrad, equalised odds** | Closes both gaps more than the FPR-only version (TPR gap 0.08 vs. 0.11) |
| Post-processing | **Thresholds, equalised odds** | Closest to equal error rates |

Unawareness is dropped because it does not work.

---

## Slide 7: Effect on the results

**Figure:** `figures/slides/5_top3_effect.png`
Second figure (decision changes): `figures/slides/6_top3_decisions.png`

| | Baseline | Reweighing | ExpGrad (EqOdds) | Thresholds (EqOdds) |
|---|---|---|---|---|
| FPR A=1 / A=0 | 0.18 / 0.04 | 0.12 / 0.06 | 0.13 / 0.06 | 0.19 / 0.16 |
| FPR gap | 0.14 | **0.07** | **0.07** | **0.03** |
| TPR gap | 0.21 | **0.05** | 0.08 | **0.02** |
| Balanced accuracy | 0.818 | 0.795 | 0.797 | 0.799 |
| False flags (of 1 994) | 118 | 111 | 125 | 253 |
| Missed high-crime | 173 | 199 | 193 | 140 |

- **Every method costs about 2 points of balanced accuracy.**
- **Reweighing and ExpGrad close the gap the right way:** they flag fewer low-crime A=1 communities. The cost is that they
  miss more high-crime communities.
- **Thresholds close the gap the wrong way:** false flags double, because A=0 communities are flagged more ("levelling down").
- **Recommendation: reweighing.** It gives the best balance and does not use race when deciding.
