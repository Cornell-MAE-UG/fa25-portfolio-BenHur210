---
layout: default
title: Benjamin Hur
---

<section class="hero">
  <div>
    <p class="eyebrow">Mechanical Engineering · Cornell University</p>
    <h1>Hi, I'm Ben.</h1>
    <p class="lead">I design steel structures and mechanical systems in CAD and FEA, then machine and weld what I design. Currently a design lead on Cornell Steel Bridge.</p>
    <div class="hero-actions">
      <a class="btn-solid" href="{{ '/projects/' | relative_url }}">View projects <i class="bi bi-arrow-right"></i></a>
      <a class="btn-ghost" href="{{ '/cv/' | relative_url }}"><i class="bi bi-file-earmark-text"></i> CV</a>
    </div>
  </div>
  <img class="hero-photo" src="{{ '/assets/images/christmas-pfp.png' | relative_url }}" alt="Photo of Benjamin Hur">
</section>

<section class="about prose">
  <h2>About me</h2>

  <p>As a design lead for my current project team, Cornell Steel Bridge, I have built a great familiarity with 3D CAD software such as Fusion 360 and SolidWorks. In addition, I have increasingly familiarized myself with FEA software such as STAAD.Pro. In fact, one of my main goals for this year has been to work on a section-properties optimizer and trussing density optimizer with my fellow design leads.</p>

  <p>At Cornell Steel Bridge, we manufacture and weld all of our components in-house, and thus receive machining and welding training. Learning how to design with such welding and machining constraints in mind has been one of the most valuable parts of my journey.</p>
</section>

<section>
  <div class="section-head">
    <h2>Recent projects</h2>
    <a href="{{ '/projects/' | relative_url }}">All projects <i class="bi bi-arrow-right"></i></a>
  </div>
  <div class="project-grid">
    {% assign recent = site.projects | reverse %}
    {% for project in recent limit: 3 %}
      {% include project-card.html project=project %}
    {% endfor %}
  </div>
</section>
