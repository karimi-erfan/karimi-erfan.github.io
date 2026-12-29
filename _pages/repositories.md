---
layout: scholar
title: "Code and data"
permalink: /repositories/
---

<article><div class="label">Open research</div>
<h1>Reproduce the thesis results</h1>
<p class="lead">Start with the 340 coded reviews. You can check the reported results without an API key or a new model run.</p>
<p class="links"><a href="https://github.com/karimi-erfan/ecommerce-return-disposition-genai">Repository</a><a href="https://colab.research.google.com/github/karimi-erfan/ecommerce-return-disposition-genai/blob/main/notebooks/01_thesis_replication_walkthrough.ipynb">Open in Colab</a><a href="https://raw.githubusercontent.com/karimi-erfan/ecommerce-return-disposition-genai/main/docs/Erfan-Karimi-MSc-Thesis.pdf">Full thesis ↓</a></p>
<h2>From labels to results</h2>
<p>The <a href="https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/data/annotations_340.csv">coding sheet</a> includes the two human coders’ original decisions, their consensus and the model predictions. The row indices connect each example to the original Kaggle dataset.</p>
<p>To reproduce the tables locally, run these commands with Python 3.10 or later.</p>
<pre><code>git clone https://github.com/karimi-erfan/ecommerce-return-disposition-genai.git
cd ecommerce-return-disposition-genai
python3 scripts/reproduce_tables.py
python3 -m unittest discover -s tests</code></pre>
<h2>Inspect the decisions</h2>
<p>Compare the <a href="https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/docs/annotation_guideline.md">coding rules</a> with the <a href="https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/prompts/system_prompt.txt">model prompt</a>. Then look at the cases where the model and human coders disagreed on severity.</p>
<p class="links"><a href="https://github.com/karimi-erfan/ecommerce-return-disposition-genai/actions">Test history</a><a href="/research/">Interpret the results →</a></p></article>
