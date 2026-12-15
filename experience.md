---
layout: page
title: Experience
subtitle: "Academic positions, industry internships, leadership roles, and honors."
permalink: /experience/
---

<div class="card-grid">
  {% for role in site.data.experience %}
  <div class="card">
    <h3>{{ role.role }}</h3>
    <div class="card-meta">{{ role.org }} | {{ role.start }} - {{ role.end }} | {{ role.location }}</div>
    <p>{{ role.summary }}</p>
    {% if role.bullets %}
    <ul class="list-plain">
      {% for item in role.bullets %}
      <li>{{ item }}</li>
      {% endfor %}
    </ul>
    {% endif %}
  </div>
  {% endfor %}
</div>

<section class="section">
  <div class="section-title">
    <h2>Honors &amp; Awards</h2>
  </div>
  <div class="card-grid">
    {% for award in site.data.awards %}
    <div class="card">
      <h3>{{ award.name }}</h3>
      <div class="card-meta">{{ award.org }} | {{ award.term }}</div>
    </div>
    {% endfor %}
  </div>
</section>
