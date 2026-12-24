---
layout: page
permalink: /repositories/
title: repositories
description: Public GitHub profile and open-source replication package.
nav: true
nav_order: 4
---

{% if site.data.repositories.github_users %}

## GitHub Profile

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for user in site.data.repositories.github_users %}
    {% include repository/repo_user.liquid username=user %}
  {% endfor %}
</div>

---

{% endif %}

{% if site.data.repositories.github_repos %}

## Flagship Replication Repository

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo.liquid repository=repo %}
  {% endfor %}
</div>

{% endif %}

The repository [`ecommerce-return-disposition-genai`](https://github.com/karimi-erfan/ecommerce-return-disposition-genai) runs on Python 3.10+ with zero mandatory third-party dependencies (standard-library fallbacks match NumPy/SciPy outputs). It ships with [GitHub Actions CI](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/actions), an [interactive Google Colab walkthrough](https://colab.research.google.com/github/karimi-erfan/ecommerce-return-disposition-genai/blob/main/notebooks/01_thesis_replication_walkthrough.ipynb), the [verbatim system prompt](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/prompts/system_prompt.txt), deterministic SVG figures, an [MIT license](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/LICENSE), and machine-readable citation metadata ([`CITATION.cff`](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/blob/main/CITATION.cff)).
