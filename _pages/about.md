---
layout: about
title: About
permalink: /
subtitle: >
  <span class="academic-role">Undergraduate Researcher</span>
  <span>Department of Artificial Intelligence</span>
  <span>Kyung Hee University</span>
cv_pdf: /assets/pdf/academic-cv.pdf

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

{% assign cv_pdf = site.static_files | where: 'path', page.cv_pdf | first %}
<p class="academic-contact">
  <a href="mailto:{{ site.data.socials.email }}">Email</a>
  <a href="https://github.com/{{ site.data.socials.github_username }}">GitHub</a>
  {% if cv_pdf %}
    <a href="{{ page.cv_pdf | relative_url }}">Download CV (PDF)</a>
  {% endif %}
</p>

## Biography

I am an undergraduate student and researcher at Kyung Hee University, majoring in Artificial Intelligence. My primary research interest lies in Medical AI, particularly medical image and video analysis. I am currently exploring efficient model architectures and spatiotemporal modeling for medical visual understanding.

My broader interests include adaptive computation, multimodal learning, and efficient reasoning in large language models.

## Research Interests

<dl class="academic-interests">
  {% for interest in site.data.academic.research_interests %}
    <div>
      <dt>{{ interest.name | escape }}</dt>
      <dd>{{ interest.description | escape }}</dd>
    </div>
  {% endfor %}
</dl>

## Education

<div>
  {% for education in site.data.academic.education %}
    <article class="academic-entry">
      <header>
        <div>
          <h3>{{ education.institution | escape }}</h3>
          <p>{{ education.degree | escape }}<br>{{ education.college | escape }}</p>
        </div>
        <p class="academic-meta">{{ education.period | escape }}</p>
      </header>
    </article>
  {% endfor %}
</div>

## Experience

<div>
  {% for experience in site.data.academic.professional_experience %}
    <article class="academic-entry">
      <header>
        <div>
          <h3>{{ experience.organization | escape }}</h3>
          <p>{{ experience.role | escape }}</p>
        </div>
        <p class="academic-meta">{{ experience.period | escape }}</p>
      </header>
      {% if experience.highlights and experience.highlights.size > 0 %}
        <ul>
          {% for highlight in experience.highlights %}
            <li>{{ highlight | escape }}</li>
          {% endfor %}
        </ul>
      {% endif %}
    </article>
  {% endfor %}
</div>

{% if site.data.academic.honors.size > 0 %}
## Honors & Awards

<ul>
  {% for honor in site.data.academic.honors %}
    <li>{{ honor.title | escape }} · {{ honor.period | escape }}</li>
  {% endfor %}
</ul>
{% endif %}
