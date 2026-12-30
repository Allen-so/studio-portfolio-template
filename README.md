# Studio Portfolio Template

A lightweight, bilingual personal portfolio template with a single-action landing page, four-project journal, responsive navigation, light/dark themes and subtle page transitions.

## Demonstration

[▶ Watch the portfolio walkthrough](https://allen-so.github.io/studio-portfolio-template/index.html) · [Download MP4](https://github.com/Allen-so/studio-portfolio-template/releases/download/v1.0.0/portfolio-walkthrough.mp4). This is a separate showcase of a populated portfolio; the template files remain empty and do not include the showcase's personal content.

## Quick start

1. Download or clone the repository.
2. Open `index.html` in a modern browser. No installation or build is required.
3. Edit `portfolio.config.js` to add your name, introduction, work experience, skills, studies and projects.
4. Put your own image, video or CV files in `assets/custom/` and reference their relative paths in the configuration.
5. Set `showPlaceholders: false` if you prefer to hide empty-project placeholders.

All public content is blank by default. The template contains no personal profile, photos, résumé, actual project results, tracking IDs or personal contact links. Contact controls are activated only when valid URLs or an email are configured.

## Configuring your projects

Every configuration string may be plain text or a bilingual object, for example `{ en: "Your title", zh: "你的標題" }`. The config file supports any number of projects. An empty array is displayed as four empty project slots when placeholders are enabled.

Example project structure (replace the bracketed values; the default file is empty):

```js
{
  id: "project-01",
  name: { en: "[Project name]", zh: "[作品名稱]" },
  skill: "[Technology]",
  description: { en: "[Short description]", zh: "[簡介]" },
  overview: { en: "[Overview]", zh: "[概述]" },
  features: [],
  tags: [],
  image: "assets/custom/project.png",
  video: "",
  repository: "",
  live: "",
  download: "",
  demonstration: ""
}
```

Experience accepts `{ company, title, date, description }`, skills accepts `{ name, items: [] }`, and the about lists accept strings or bilingual objects. Contact accepts an email address and optional HTTPS URLs or a local CV path.

## Privacy and publishing

Personal uploads under `assets/custom/` are ignored by Git to reduce the chance of accidental publication. Only add assets to a public repository if you intentionally want to share them. For a privately hosted personal portfolio, publish the configured folder directly or use a private deployment repository. Never put secrets or private information in frontend code: anything deployed in a static site can be viewed or downloaded.

## Local HTTP preview and deployment

Run `python3 -m http.server 8000`, then open `http://localhost:8000`. The repository root works as the static publish directory on Netlify and GitHub Pages. There is no backend, dependency installation, analytics or remote data transfer by default.

## Project structure

- `index.html` — entry point
- `portfolio.config.js` — blank, editable content configuration
- `app.js` — rendering, navigation and state
- `style.css` — responsive interface and transitions
- `assets/art/` — neutral decorative primitives
- `assets/custom/` — your own files (ignored by default)
