<p align="center">
  <a href="https://notebook-dev-folio.vercel.app">
    <img src=".github/readme/home.webp" width="100%" alt="Home page styled as a paper notebook, with a handwritten name and typewriter text">
  </a>
</p>

<h1 align="center">notebook-dev-folio</h1>

<p align="center">
  A developer portfolio that looks like a handwritten notebook. Edit one file to make most of it yours.
</p>

<p align="center">
  <a href="https://notebook-dev-folio.vercel.app"><b>Live demo</b></a> ·
  <a href="https://github.com/mesubash/notebook-dev-folio/generate"><b>Use this template</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_19-5b3a1e?style=flat-square&logo=react&logoColor=white" alt="React 19">
  <img src="https://img.shields.io/badge/Vite_7-5b3a1e?style=flat-square&logo=vite&logoColor=white" alt="Vite 7">
  <img src="https://img.shields.io/badge/TanStack_Router-5b3a1e?style=flat-square" alt="TanStack Router">
  <img src="https://img.shields.io/badge/TypeScript-5b3a1e?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/license-MIT-5b3a1e?style=flat-square" alt="MIT license">
</p>

## What you get

- **Paper, ink and margin notes.** Handwriting, rubber-stamp skills and a "note to self" on each project.
- **One content file.** Bio, skills, projects, experience and links all live in `src/content/portfolio.ts`.
- **A journal.** Write posts in Markdown.
- **Contact form.** Checks the input as people type and sends through Formspree. With no form ID, it opens their email app.
- **Search friendly.** The build creates a sitemap and prerenders journal pages.

| Projects | Contact |
|:---:|:---:|
| <img src=".github/readme/projects.webp" alt="A project written up as a notebook case study"> | <img src=".github/readme/contact.webp" alt="Contact form on ruled paper"> |

## Quick start

Needs [Bun](https://bun.sh).

```sh
bun install
bun run dev
```

## Make it yours

The demo uses my details. Replace them before you publish:

| Change | Where |
|---|---|
| Bio, skills, projects, experience, links | `src/content/portfolio.ts` |
| Journal posts | `src/content/writings/*.md` |
| Search and social metadata | `index.html` |
| Domain and site name | `scripts/gen-sitemap.mjs`, `scripts/gen-prerender.mjs`, `public/robots.txt` |
| Journal page text | `src/routes/journal.index.tsx`, `src/routes/journal.$slug.tsx` |
| Resume | `public/assets/resume.pdf` (a placeholder) |
| Social image | `public/og-image.svg`, then `bun run assets` |

A journal post starts like this:

```yaml
---
title: "Why I Write"
date: "2026-04-06"
excerpt: "One or two sentences for the list page."
category: "Personal"
featured: true
tags: [writing, engineering]
slug: "why-i-write"
---
```

## Settings

Both are optional. Copy `.env.example` to `.env`:

| Variable | What it does |
|---|---|
| `VITE_FORMSPREE_FORM_ID` | Sends the contact form through Formspree |
| `VITE_ABSTRACT_API_KEY` | Checks that an email address can receive mail |

Both end up in the browser bundle, so treat them as public.

## Deploy

Run `bun run build` and host the `dist/` folder. `vercel.json` already has the settings for Vercel.

## License

[MIT](LICENSE) for the code. Please swap out my name, bio and journal posts.

More templates: [devfolio-astro](https://github.com/mesubash/devfolio-astro) (clean, type-led) · [my-portfolio](https://github.com/mesubash/my-portfolio) (dark, 3D)
