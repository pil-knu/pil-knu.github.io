---
layout: page
title: Publications
permalink: /publications/preprints/
nav: false
---

{% comment %}
  Generated from _bibliography/papers.bib: every @misc entry (shown with the gray PREPRINT tag), by year.
  When a preprint is accepted, change it from @misc to @inproceedings or @article and it moves to the Publications tab.
{% endcomment %}
<div class="pil-page">
{% include pub_tabs.liquid active="preprints" %}
{% capture pil_pre %}{% bibliography --query @misc %}{% endcapture %}
{% if pil_pre contains '<li' %}<div class="publications pil-publist">{{ pil_pre }}</div>{% else %}<p class="pil-empty">No preprints yet.</p>{% endif %}
</div>
