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

## Status Note & Scope Boundaries

No peer-reviewed journal articles have been published yet; a manuscript derived from the MSc thesis is currently in preparation. Observing 0/36 missed-damage errors yields an exact 95% Clopper–Pearson upper bound of 9.7%, so operational deployment requires phased Human-in-the-Loop auditing rather than unmonitored automation. Full protocol details, Appendix D variants (A–E), and verification tests live in the [replication repository](https://github.com/karimi-erfan/ecommerce-return-disposition-genai).
