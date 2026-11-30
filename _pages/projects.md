---
layout: page
title: Research
permalink: /research/
nav: true
nav_order: 1
---

{% assign categories = 'Completed Research|Ongoing Research|Course Projects' | split: '|' %}
<div>
{% for category in categories %}
{% assign projects = site.projects | where: 'category', category | sort: 'title' %}
{% assign category_status = category | split: ' ' | first %}
  {% if projects.size > 0 %}
    <h2>{{ category }}</h2>
      {% for project in projects %}
        <article class="academic-project">
          <h3><a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a></h3>
          <p class="academic-meta">
            {{ project.research_area | escape }}<br>
            {{ project.research_period | escape }}{% if project.status and project.status != category_status %} · {{ project.status | escape }}{% endif %}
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
  {% endif %}
{% endfor %}
</div>
