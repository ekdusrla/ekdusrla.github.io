---
layout: page
title: Research
permalink: /research/
nav: true
nav_order: 1
---

{% assign projects = site.projects | sort: 'title' %}
<div class="academic-project-list">
  {% for project in projects %}
    <article class="academic-project">
      <h3>{{ project.title | escape }}</h3>
      <p class="academic-meta">
        {{ project.research_area | escape }}<br>
        {{ project.research_period | escape }}
      </p>
      <p>{{ project.summary | escape }}</p>
      <p class="academic-contact">
        <a href="{{ project.url | relative_url }}" aria-label="Project details: {{ project.title | escape }}">Project details</a>
        {% if project.github_url %}
          <a href="{{ project.github_url | escape }}">GitHub</a>
        {% endif %}
      </p>
    </article>
  {% endfor %}
</div>
