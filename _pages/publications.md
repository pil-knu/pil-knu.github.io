---
layout: page
title: Publications
permalink: /publications/
nav: true
nav_order: 3
---

{% comment %}
  Generated from _bibliography/papers.bib: conference and journal papers (everything except @misc), by year.
  Preprints (@misc) have their own tab: _pages/preprints.md.
{% endcomment %}
<div class="pil-page">
{% include pub_tabs.liquid active="publications" %}
<div class="publications pil-publist">{% bibliography --query !@misc %}</div>
</div>
