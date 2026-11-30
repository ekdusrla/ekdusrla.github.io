---
layout: default
permalink: /cv/
title: CV
nav: true
nav_order: 2
cv_pdf: /assets/pdf/academic-cv.pdf
---

# Curriculum Vitae

{: .post-title }

{% assign cv_pdf = site.static_files | where: 'path', page.cv_pdf | first %}
{% if cv_pdf %}
[Download academic CV (PDF)]({{ page.cv_pdf | relative_url }})
{% endif %}

## Contact Information

[{{ site.data.socials.email }}](mailto:{{ site.data.socials.email }}) · [GitHub](https://github.com/{{ site.data.socials.github_username }})

## Education

{{ site.data.academic.education }}

## Research Interests

{% for interest in site.data.academic.research_interests -%}
{{ interest.cv_name | default: interest.name }}{% unless forloop.last %}, {% endunless %}
{%- endfor %}.

## Professional Experience

{{ site.data.academic.professional_experience }}

## Research Projects

{% assign research_projects = site.projects | sort: 'title' %}
<ul>
  {% for project in research_projects %}
    <li><a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a> · {{ project.research_period | escape }} · {% if project.category == 'Course Projects' %}Course project{% else %}{{ project.status | escape }}{% endif %}</li>
  {% endfor %}
</ul>

{% comment %}Add Research Experience, Honors & Awards, and Publications & Presentations when details are available.{% endcomment %}
