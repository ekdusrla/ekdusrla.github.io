---
layout: about
title: About
permalink: /
subtitle: Department of Artificial Intelligence, Kyung Hee University

profile:
  align: right
  image: # Add a photo to assets/img/profile/ and enter its path relative to assets/img/.
  image_circular: false

selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
---

## Biography

I am an undergraduate student and researcher at Kyung Hee University, majoring in Artificial Intelligence. My primary research interest lies in Medical AI, particularly medical image and video analysis. I am currently exploring efficient model architectures and spatiotemporal modeling for medical visual understanding.

My broader research interests include adaptive computation, multimodal learning, and efficient reasoning in large language models. I am particularly interested in improving computational efficiency while preserving essential information and model performance.

[Email](mailto:{{ site.data.socials.email }}) · [GitHub](https://github.com/{{ site.data.socials.github_username }}) · [CV]({{ '/cv/' | relative_url }})

## Research Interests

<ul>
  {% for interest in site.data.academic.research_interests %}
    <li><strong>{{ interest.name | escape }}:</strong> {{ interest.description | escape }}</li>
  {% endfor %}
</ul>

## Selected Research Projects

{% assign selected_projects = site.projects | where: 'selected', true | sort: 'title' %}
{% if selected_projects.size > 0 %}
<div>
  {% for project in selected_projects %}
    <article>
      <h3><a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a></h3>
      <p>{{ project.status | escape }} · {{ project.research_area | escape }}</p>
      <p>{{ project.summary | escape }}</p>
    </article>
  {% endfor %}
</div>
{% endif %}

[View all research projects]({{ '/research/' | relative_url }})
