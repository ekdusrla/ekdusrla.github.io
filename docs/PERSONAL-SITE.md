# Maintaining the academic site

## About and contact details

- Set the display name in `title` in `_config.yml`. Keep affiliation details in the `affiliation` front matter of `_pages/about.md` and mention them in the Biography.
- Place the profile photo in `assets/img/profile/` and set `profile.image` in `_pages/about.md` to the path relative to `assets/img/`, for example `profile/headshot.jpg`.
- Edit the Biography and affiliation in `_pages/about.md`. The About page reads research interests, education, experience, and honors from `_data/academic.yml`. Add a new entry to the relevant YAML list. Honors appear once the list contains an entry with `title` and `period`.
- Set `email` and `github_username` in `_data/socials.yml` when those details are ready to publish. Enter the GitHub username on its own.

## Research projects

Create one Markdown file per project in `_projects/` using a descriptive filename, such as `project-slug.md`. Jekyll publishes it at `/research/project-slug/`. Use `Completed Research`, `Ongoing Research`, or `Course Projects` for `category`. Set `summary` for the Research listing and add `github_url` when a repository is available.

```markdown
---
layout: page
title: "[Project title]"
category: Ongoing Research
research_area: "[Research area]"
research_period: "[Month YYYY to present]"
status: "[Project status]"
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

## CV and theme

The navigation contains About and Research. The legacy `/cv/` page uses the theme's three-second redirect to About and is excluded from the sitemap. Add `assets/pdf/academic-cv.pdf` to show a download link alongside the About contact links. To restore a separate CV, replace the redirect front matter and body of `_pages/cv.md` and use the academic data or the available RenderCV integration.

The site stylesheet at `assets/css/main.scss` loads the al-folio Sass modules and sets `--global-theme-color` for light and dark modes. Hover colors follow the same token. Update these values to change the accent. Review the module list against the gem's entry point when updating `al_folio_core`.

## Bringing back a feature

Remove the relevant page, collection, or asset exclusion in `_config.yml` after replacing its sample content. For News, Books, or Teaching, also set the relevant collection's `output` to `true` when its individual pages should be public. Use `nav: true` to add a page to the top menu. For Publications, replace `_bibliography/papers.bib` before enabling the page.

Archived workflows are outside `.github/workflows/` in `.github/disabled-workflows/`. To restore one, move it back and review its triggers, referenced workflows, and required credentials. Restore the screenshot workflow alongside the release workflow if the release job needs it.
