---
layout: page
title: E-Commerce Return Disposition (GenAI)
description: MSc thesis replication package benchmarking zero-shot LLM screening against human coding and legacy NLP.
img: assets/img/projects/return_disposition.png
importance: 1
category: research
related_publications: false
---

Companion replication package and empirical evaluation for my MSc thesis at the [University of Rome "Tor Vergata"](https://economia.uniroma2.it/master-science/ba) ([School of Economics](https://economia.uniroma2.it/en/), Oct 2026; Supervisor: [Prof. Corrado Cerruti](https://economia.uniroma2.it/dmd/faculty/75/cerruti-corrado), [ORCID](https://orcid.org/0000-0002-7751-4101)). A peer-reviewed manuscript based on these findings is in preparation.

- **Repository ([MIT License](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/LICENSE)):** [github.com/karimi-erfan/ecommerce-return-disposition-genai](https://github.com/karimi-erfan/ecommerce-return-disposition-genai)
- **Interactive Notebook:** [Run in Google Colab](https://colab.research.google.com/github/karimi-erfan/ecommerce-return-disposition-genai/blob/main/notebooks/01_thesis_replication_walkthrough.ipynb)
- **Prompt & Citation:** [Verbatim system prompt](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/prompts/system_prompt.txt) &middot; [`CITATION.cff`](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/CITATION.cff)
- **Automated Verification:** [GitHub Actions CI (Python 3.10–3.12 + Ruff)](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/actions)

## Research Design

Reverse-logistics studies usually model product return disposition from structured reason codes after warehouse arrival. Voice-of-Customer (VoC) text mining focuses on sentiment and churn instead. This thesis tests whether a general-purpose large language model used zero-shot (**OpenAI GPT-6 Luna**, stateless API calls, `high` reasoning effort) can predict the physical condition of returned apparel (`Resellable`, `Minor Damage`, or `Severe Damage`) directly from free-text reviews.

Across 23,486 rows (22,641 non-empty reviews) in the [*Women's E-Commerce Clothing Reviews* dataset (Kaggle; Nicapotato, 2018)](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews), 360 reviews were labeled under a three-stage blind protocol: 20 calibration reviews to lock two tie-breaking rules (excluded from Chapter 4 metrics), followed by 340 main-sample reviews coded independently by two human coders blind to star ratings and recommendation flags.

## Headline Empirical Results (N = 340 Main Set)

| Comparison | Cohen's κ | 95% CI | Missed (n=36) | Cost Floor |
| :--- | :---: | :---: | :---: | :---: |
| **Zero-Shot GenAI (Run 1)** | **0.79** | `[0.69, 0.88]` | **0 / 36 (0%)** | **$0.00** |
| **Human Coders (pre-disc.)** | **0.69** | `[0.58, 0.79]` | — | — |
| **Legacy Keyword NLP** | **0.48** | `[0.32, 0.62]` | **18 / 36 (50%)** | **$238.50** |

<p style="font-size: 0.85rem; color: var(--global-text-color-light); margin-top: -0.5rem;">
  <em style="color: inherit;">Note:</em> &ldquo;pre-disc.&rdquo; denotes blind inter-coder agreement between the two human coders before resolving 19 disagreements into the consensus benchmark. Because missed-damage errors and cost floors are evaluated against that consensus, those two columns are not defined (&mdash;) for that row.
</p>

Continuity-corrected McNemar testing gives χ² = 5.63 (p = 0.018). For damaged garments, Fisher's exact test gives p = 4.38 × 10⁻⁷ and the exact paired binomial test gives p = 7.63 × 10⁻⁶. Under [Optoro](https://blueyonder.com/optoro) benchmarks (26.5% return-processing cost on an assumed $50 item), the 18 legacy NLP missed-damage errors create an avoidable cost floor of $238.50 (≥ $13.25/item). Two independent LLM runs achieved 97.35% raw agreement (κ = 0.89) at a total API cost of $0.06.

<div class="row mt-3">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/fig1_kappa_bootstrap_ci.svg" title="Cohen's kappa with 95% bootstrap confidence intervals" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Figure 1. Inter-rater and classifier reliability on the blind-coded evaluation set (N = 340; 2,000 bootstrap resamples). Because the intervals overlap, zero-shot LLM reliability is comparable to human coders rather than demonstrably higher.
</div>

<div class="row mt-3">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/fig2_error_asymmetry_pdv.svg" title="Error asymmetry and weighted cost sensitivity" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Figure 2. Asymmetric error rates with exact 95% Clopper–Pearson intervals and weighted error cost across cost ratios r = 0 to 10.
</div>

## Honest Scope & Operational Design

Observing 0/36 missed-damage errors yields an exact 95% Clopper–Pearson upper bound of 9.7%. Operational use in e-commerce SMEs therefore requires phased Human-in-the-Loop auditing (shadow mode, assisted routing, and aggregate SKU/supplier damage alerts via a Digital Andon Cord rule) rather than unmonitored automation. Full details appear in [`docs/annotation_guideline.md`](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/docs/annotation_guideline.md) and in the thesis entry on the [Research page](/research/).

## Cite This Work

```bibtex
@mastersthesis{karimi2026return,
  author  = {Karimi, Erfan},
  title   = {Predicting E-Commerce Return Disposition from Customer Reviews: A Comparative Evaluation of Generative AI, Human Annotation, and Legacy NLP},
  school  = {University of Rome ``Tor Vergata'', School of Economics},
  address = {Rome, Italy},
  year    = {2026},
  month   = {oct},
  type    = {Master of Science Thesis in Business Administration},
  note    = {Supervisor: Prof. Corrado Cerruti. Working paper in preparation.},
  url     = {https://github.com/karimi-erfan/ecommerce-return-disposition-genai}
}
```
