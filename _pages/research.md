---
layout: scholar
title: "Research"
permalink: /research/
---

<article>
<div class="label">Research · MSc thesis · 2026</div>
<h1>Can a customer review flag damage before inspection?</h1>
<p class="lead">A phrase like “holes in the fabric” can describe a defect or a design feature. I tested whether a language model could tell the difference more reliably than keyword rules.</p>
<p class="links"><a href="https://raw.githubusercontent.com/karimi-erfan/ecommerce-return-disposition-genai/main/docs/Erfan-Karimi-MSc-Thesis.pdf">Full thesis · 108 pages ↓</a><a href="/assets/pdf/Erfan_Karimi_Thesis_Summary.pdf">Two-page summary ↓</a><a href="https://github.com/karimi-erfan/ecommerce-return-disposition-genai">Code and data</a></p>
<h2>What I tested</h2>
<p>I used <a href="https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews">23,486 apparel reviews</a> as a source of examples. They served as a proxy for return comments. I sampled more low-rated and non-recommended reviews to find descriptions of physical condition.</p>
<p>Two independent human coders calibrated the rules on 20 reviews. They then classified 340 other reviews without seeing star ratings. They resolved 19 disagreements by discussion. I used their consensus labels to compare a zero-shot language model with a keyword baseline.</p>
<h2>Screening and severity</h2>
<table aria-label="Results against human consensus on 340 reviews">
<thead><tr><th>Measure</th><th>Language model</th><th>Keyword rules</th></tr></thead>
<tbody><tr><td>Missed-damage errors</td><td>0 / 36</td><td>18 / 36</td></tr>
<tr><td>False alarms</td><td>11 / 304</td><td>12 / 304</td></tr>
<tr><td>Three-class accuracy</td><td>95.29%</td><td>90.59%</td></tr>
<tr><td>Cohen’s κ</td><td>0.79</td><td>0.48</td></tr></tbody></table>
<p class="meta">Reference standard: human consensus on the text. The dataset contains no warehouse inspections.</p>
<p>The model flagged 47 reviews for inspection. It assigned the wrong severity to five of the 36 damage cases. That matters for the choice between repair and disposal, even when the item reaches the right inspection queue.</p>
<details><summary>Agreement, uncertainty and paired comparisons</summary>
<p>Before discussion, agreement between the two human coders was κ = 0.69. Model agreement with each coder was 0.62 and 0.75. The paired McNemar test compared overall accuracy (p = 0.018).</p>
<p>The exact 95% interval for the model’s missed-damage rate was 0–9.7%. The public dataset may have appeared in model pre-training. A field test would need fresh return comments paired with inspection records.</p>
</details>
<h2>What happens after an override?</h2>
<p>I proposed that staff check flagged items and audit a sample cleared for resale. My next question is who can change a screening rule when the same error recurs. I would compare how staff handle overrides in firms with their own systems and in firms that use an outside vendor.</p>
<h2>Citation</h2>
<p>Karimi, E. (2026). <em>Predicting E-Commerce Return Disposition from Customer Reviews: A Comparative Evaluation of Generative AI, Human Annotation, and Legacy NLP</em>. MSc thesis, University of Rome “Tor Vergata”, School of Economics. Supervisor: Prof. Corrado Cerruti.</p>
<p class="meta">A manuscript based on the thesis is in preparation.</p>
<p class="links"><a href="/assets/karimi2026.bib">BibTeX ↓</a><a href="https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/CITATION.cff">Citation file</a><a href="/repositories/">Reproduce the results →</a></p>
</article>
