---
layout: default
title: Benjamin Hur - Portfolio
permalink: /projects/
collection: pages
---

<h1>Projects</h1>

<div class="project-grid">
  {% assign projects = site.projects | reverse %}
  {% for project in projects %}
    {% include project-card.html project=project %}
  {% endfor %}
</div>
