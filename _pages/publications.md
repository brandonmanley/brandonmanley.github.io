---
layout: page
permalink: /publications/
title: Publications
nav: true
nav_order: 1
---

<div class="publications paper-list">
  <div class="section-heading">
    <h2>Journal articles and preprints</h2>
    <a href="https://inspirehep.net/authors/1904981">INSPIRE profile <span aria-hidden="true">↗</span></a>
  </div>
  {% bibliography -f {{ site.scholar.bibliography }} -q @article %}

  <div class="section-heading proceedings-heading">
    <h2>Conference proceedings</h2>
  </div>
  {% bibliography -f {{ site.scholar.bibliography }} -g none -q @inproceedings %}
</div>
