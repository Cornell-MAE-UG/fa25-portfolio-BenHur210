---
layout: default
title: Benjamin Hur - Portfolio
permalink: /projects/
collection: pages
---

<h1>Projects</h1>

{% comment %}
  Projects with `category: research` or `category: extracurricular` in their
  front matter go in the first section. Everything else is a course project.
{% endcomment %}
{% assign projects = site.projects | reverse %}
{% assign extracurricular = projects | where: "category", "extracurricular" %}
{% assign beyond = projects | where: "category", "research" | concat: extracurricular %}
{% assign course = projects | where_exp: "p", "p.category != 'research'" | where_exp: "p", "p.category != 'extracurricular'" %}

{% if beyond.size > 0 %}
<section class="project-section">
  <h2>Research &amp; Extracurricular</h2>
  <div class="project-grid">
    {% for project in beyond %}
      {% include project-card.html project=project %}
    {% endfor %}
  </div>
</section>
{% endif %}

<section class="project-section">
  <h2>Course Projects</h2>
  <div class="project-grid">
    {% for project in course %}
      {% include project-card.html project=project %}
    {% endfor %}
  </div>
</section>
