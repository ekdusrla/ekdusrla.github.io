# Maintaining the academic site

## About and contact details

- Set the display name in `title` in `_config.yml` and the affiliation in the `subtitle` of `_pages/about.md`.
- Place the profile photo in `assets/img/profile/` and set `profile.image` in `_pages/about.md` to the path relative to `assets/img/`, for example `profile/headshot.jpg`.
- Edit the Biography in `_pages/about.md`. About and CV share the research interests in `_data/academic.yml`. About displays each description and CV displays the labels. Education and Professional Experience use Markdown block scalars in the same file and appear on CV.
- Set `email` and `github_username` in `_data/socials.yml` when those details are ready to publish. Enter the GitHub username on its own.

## Research projects

Create one Markdown file per project in `_projects/` using a descriptive filename, such as `project-slug.md`. Jekyll publishes it at `/research/project-slug/`. Use `Completed Research`, `Ongoing Research`, or `Course Projects` for `category`. Use `selected: true` to also list the project on About.

```markdown
---
layout: page
title: "[Project title]"
category: Ongoing Research
research_area: "[Research area]"
research_period: "[Month YYYY to present]"
status: "[Project status]"
selected: false
summary: "[One-sentence project summary]"
---

- **Research area** {{ page.research_area }}
- **Research period** {{ page.research_period }}
- **Project status** {{ page.status }}

## Research Motivation

[Explain why the problem matters.]

## Research Question

[State the question the project addresses.]

## Methodology

[Describe the approach, data, or experiments.]

## Key Findings

[Summarize verified findings or describe the current stage.]

## Personal Contributions

[Describe your own work and responsibilities.]

## Links

[Add GitHub, report, or paper links when available.]

## Research Figures

[Add figures with descriptive alt text and captions.]
```

Place figures in `assets/img/research/` and use Markdown image syntax with descriptive alt text. The legacy numbered project files are excluded from deployment.

## CV

Write the public CV in `_pages/cv.md`. Add Research Experience, Honors & Awards, and Publications & Presentations when details are available. To enable the PDF download, place the English CV at `assets/pdf/academic-cv.pdf` or adjust `cv_pdf` to match a different local file. Jekyll only renders the link when the PDF is in the site's static files. The RenderCV data and automation can be configured separately if needed.

## Bringing back a feature

Remove the relevant page, collection, or asset exclusion in `_config.yml` after replacing its sample content. For News, Books, or Teaching, also set the relevant collection's `output` to `true` when its individual pages should be public. Use `nav: true` to add a page to the top menu. For Publications, replace `_bibliography/papers.bib` before enabling the page.

Archived workflows are outside `.github/workflows/` in `.github/disabled-workflows/`. To restore one, move it back and review its triggers, referenced workflows, and required credentials. Restore the screenshot workflow alongside the release workflow if the release job needs it.
