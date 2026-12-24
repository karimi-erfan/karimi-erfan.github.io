---
layout: page
permalink: /research/
title: research
description: MSc experimental thesis, working paper in preparation, and reproducible evaluation artifacts.
nav: true
nav_order: 2
---

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>

## Key Empirical Figures (N = 340 Main Evaluation Set)

<div class="row mt-3">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/fig1_kappa_bootstrap_ci.svg" title="Cohen's kappa with 95% bootstrap confidence intervals" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Figure 1. Inter-rater and classifier reliability on the blind-coded evaluation set (N = 340; 2,000 bootstrap resamples). Zero-shot LLM reliability (κ = 0.79 [0.69, 0.88]) overlapped human inter-coder agreement (κ = 0.69 [0.58, 0.79]) and outperformed legacy keyword NLP (κ = 0.48 [0.32, 0.62]; McNemar χ² = 5.63, p = 0.018).
</div>

<div class="row mt-3">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/fig2_error_asymmetry_pdv.svg" title="Error asymmetry and weighted error cost sensitivity" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Figure 2. Asymmetric error profile (exact 95% Clopper–Pearson CIs) and weighted error cost across cost ratios r = 0 to 10. GenAI missed 0/36 damaged items (exact 95% upper bound: 9.7%) compared with 18/36 (50.0%) for legacy keyword NLP (Fisher's exact p = 4.38 × 10⁻⁷; exact paired binomial p = 7.63 × 10⁻⁶).
</div>

## Artifacts & Verified Sources

- **Code & Data:** [Replication repository (MIT License)](https://github.com/karimi-erfan/ecommerce-return-disposition-genai) &middot; [Interactive Google Colab notebook](https://colab.research.google.com/github/karimi-erfan/ecommerce-return-disposition-genai/blob/main/notebooks/01_thesis_replication_walkthrough.ipynb) &middot; [GitHub Actions CI test suite](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/actions)
- **Protocol & Citation:** [Verbatim system prompt](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/prompts/system_prompt.txt) &middot; [Blind coding guideline & HITL tables](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/docs/annotation_guideline.md) &middot; [`CITATION.cff`](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/CITATION.cff) &middot; [MIT License](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/LICENSE)
- **Primary Source Data & Benchmarks:** [Women's E-Commerce Clothing Reviews (Kaggle; Nicapotato, 2018)](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews) &middot; [Optoro (Blue Yonder)](https://blueyonder.com/optoro)
- **Supervision & Institution:** [Prof. Corrado Cerruti — Faculty Page](https://economia.uniroma2.it/dmd/faculty/75/cerruti-corrado) ([ORCID](https://orcid.org/0000-0002-7751-4101)) &middot; [MSc Business Administration, Tor Vergata](https://economia.uniroma2.it/master-science/ba)

## Status Note & Scope Boundaries

No peer-reviewed journal articles have been published yet; a manuscript derived from the MSc thesis is currently in preparation. Observing 0/36 missed-damage errors yields an exact 95% Clopper–Pearson upper bound of 9.7%, so operational deployment requires phased Human-in-the-Loop auditing rather than unmonitored automation. See the [thesis project page](/projects/return_disposition_genai/) for the full summary table.
