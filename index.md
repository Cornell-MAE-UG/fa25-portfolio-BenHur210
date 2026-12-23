---
layout: default
title: Benjamin Hur
---

<section class="hero">
  <div>
    <p class="eyebrow">Mechanical Engineering · Cornell University</p>
    <h1>Hi, I'm Ben.</h1>
    <p class="lead">I use CAD and FEA to design mechanical hardware, from robot arm wrists to medical devices. Right now I'm working on a cervical probe for predicting preterm birth with Cornell Cervicheck, and on new medical device ideas with Cornell DEBUT.</p>
    <div class="hero-actions">
      <a class="btn-solid" href="{{ '/projects/' | relative_url }}">View projects <i class="bi bi-arrow-right"></i></a>
      <a class="btn-ghost" href="{{ '/cv/' | relative_url }}"><i class="bi bi-file-earmark-text"></i> CV</a>
    </div>
  </div>
  <img class="hero-photo" src="{{ '/assets/images/christmas-pfp.png' | relative_url }}" alt="Photo of Benjamin Hur">
</section>

<section class="about prose">
  <h2>About me</h2>

  <p>I'm a mechanical engineering student at Cornell, graduating in May 2028. With the Cervicheck research group, I design hardware for a probe meant to help predict preterm birth. So far that has meant the interface that connects the testing probe to its housing, and an enclosure for the pneumatics and electronics that is easy to repair and protects the electronics if something leaks. On DEBUT, a student project team, I help come up with medical device ideas and reach out to stakeholders to learn which ones are worth pursuing.</p>

  <p>In summer 2026 I interned at DGIST's Motion Control Lab in South Korea, where I <a href="{{ '/projects/DGIST-wrist-redesign/' | relative_url }}">redesigned a robot arm's wrist</a> and cut the mass of its links by about 44%.</p>

  <p>Before that, I spent almost two years on the Cornell Steel Bridge project team, where I was a design lead and taught new members Fusion 360 and STAAD.Pro. Learning to design around machining and welding constraints there still shapes how I approach a part.</p>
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
