---
layout: page
permalink: /publications/
title: Publications
description: 
years: [2027,2026,2025,2024,2023,2022]
nav: true
---
<!-- _pages/publications.md -->
<nav class="year-jumper" aria-label="Jump to year">
  {%- for y in page.years -%}
    <a href="#y{{y}}">{{y}}</a>
  {%- endfor -%}
</nav>
{% include pub_hint.html %}

<div class="publications">

{%- for y in page.years %}
  <h2 id="y{{y}}" class="year">{{y}}</h2>
  {% bibliography -f papers -q @*[year={{y}}]* %}
{% endfor %}

</div>

{%- include scripts/pub_hover_video.html %}
