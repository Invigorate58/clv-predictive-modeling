# Customer Lifetime Value Modeling with BG/NBD & Gamma-Gamma

Predicting individual 12-month customer value from transaction data — replacing a flat, population-average CLV estimate with per-customer predictions that inform where retention spend should actually go.

## Business Question

The existing approach to customer value estimation used a single average figure applied uniformly across the customer base — the same implied value whether a customer buys once a year or every month. This project asks: **can we predict individual customer value and churn risk directly from purchase history, and does that change where the business should focus retention effort?**

## Approach

Two-stage probabilistic model using the `lifetimes` library in Python:

1. **BG/NBD (Beta Geometric/Negative Binomial Distribution)** — models purchase frequency and the probability a customer is still "alive" (active) based on how often and how recently they've purchased.
2. **Gamma-Gamma model** — estimates each customer's average monetary value per transaction, conditional on frequency, and combines with BG/NBD output to produce a 12-month CLV prediction per customer.

Model validated via a calibration/holdout split before scoring the full customer base.

## Key Findings

| Metric | Value |
|---|---|
| Customers scored (repeat buyers) | 3,360 of 6,972 (48.2%) |
| Average predicted 12-month CLV | \$383.28 (median \$242.63) |
| CLV range | \$4.16 – \$3,867.36 |
| Historical vs. predicted CLV correlation | r = 0.749 (p < 0.001) |
| Frequency/monetary correlation (Gamma-Gamma assumption check) | -0.016 (assumption holds) |

**The model beats a flat average by exposing spread, not just a better mean.** A nearly 1,000x range between the lowest- and highest-value customers is completely invisible in a single population-average figure — and it means uniform retention spend is very likely misallocated.

**A metric bug changed the story, then didn't.** An initial "uplift" comparison (predicted 12-month CLV vs. lifetime historical CLV) mixed time windows — some historical totals spanned up to 22 months, mechanically favoring historical spend regardless of a customer's real trajectory. After correcting this by annualizing historical CLV to a 12-month rate, the top-decile uplift threshold moved from -\$187.56 to -\$114.20 — still negative. This wasn't a bug to explain away; it pointed to a real pattern (below).

**The real constraint is repeat-purchase depth, not the model.** 51.8% of the customer base never makes a second purchase at all, and the top-decile "high potential" customers are overwhelmingly `frequency = 1` — a single repeat purchase, the thinnest evidence the model can work with. With so little individual signal, these customers get pulled toward the population average (expected Bayesian shrinkage). Practically: **"outperforming historical pace" is undetectable until a customer reaches a second or third repeat purchase.**

## Business Recommendation

1. **Use probability-alive + expected 90-day purchases for retention prioritization** among existing repeat customers — declining frequency with still-high probability-alive flags a "keep the momentum" customer; a sharp probability-alive drop among historically frequent buyers flags a win-back case.
2. **Prioritize first-to-second-purchase conversion over CLV-based targeting as the higher-leverage lever.** With the majority of customers never returning for a second purchase, the CLV model has no behavioral signal at all for most of the base — and "hidden high-potential" customers aren't reliably visible until they clear that threshold anyway.
3. **Follow-up:** replace the difference-based uplift metric with a ratio (`predicted_clv_12m / historical_clv_annualized`), since the difference structurally penalizes every low-frequency customer regardless of individual merit. Also add a quantified holdout error metric (e.g. MAE) — the current calibration/holdout check is visual only.

## Repo Contents

- `clv_modeling.ipynb` — full analysis: data prep, BG/NBD fit, calibration/holdout validation, Gamma-Gamma fit, CLV scoring, uplift analysis, and findings
- *(add any supporting files, e.g. data dictionary, requirements.txt, plots folder)*

## Tools

Python · pandas · `lifetimes` (BG/NBD, Gamma-Gamma) · matplotlib/seaborn for diagnostics

## Notes on Model Limitations

- Gamma-Gamma requires at least one repeat purchase to estimate spend variation, so one-time buyers (51.8% of the base) are excluded from CLV scoring by design — this is itself a finding, not just a technical constraint.
- Holdout validation was assessed visually; a numeric error metric is a planned next step.
- CLV predictions for low-frequency customers should be read as *shrunk toward the population average* rather than as precise individual estimates.
