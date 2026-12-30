# Tea Guide — Minimalist Markdown Directory

A minimalist bilingual tea guide built to demonstrate how a structured reference site can be assembled from plain Markdown publications and deployed as a static site using deployment features.

**Live site:** [https://sergson.github.io/tea_guide/](https://sergson.github.io/tea_guide/)

## Purpose

This project is a demonstration of the following approach:

- Content lives in **Markdown files** with YAML front matter.
- A small set of **Liquid templates** renders posts, index lists, and tag pages.
- **Structured metadata** (origin, cultivar, tea type, terroir, rating, tasting notes) is stored in front matter and shared across layouts.
- **Taxonomy** is driven by a central `tags.yaml` data file, keeping tags translatable and consistent.
- **Bilingual output (RU / EN)** is handled with lightweight CSS classes and `localStorage`, without external i18n plugins.
- The result is deployed as a static site through **Deployments**, using a configurable `baseurl`.

## Technologies Used

- **Jekyll** — static site generator used to build the site from Markdown and Liquid templates
- **Liquid** — templating language for layouts, includes, loops, conditionals, and data access
- **Markdown (kramdown)** — content format for tea entries, including inline attribute lists such as `{: .lang-ru }`
- **YAML** — front matter in posts and structured data in `_data/tags.yaml`
- **Minima** — the Jekyll theme configured via `theme: minima`
- **HTML and CSS** — layout markup and bilingual visibility rules (`lang-ru` / `lang-en` classes)
- **JavaScript** — language switch logic and `localStorage` persistence
- **GitHub Pages** — deployment target, with `baseurl: "/tea_guide"` configured in `_config.yml`

## Features

- Minimalist layout focused on content rather than UI complexity
- One Markdown file per tea entry
- Reusable `tea` layout for metadata, rating, tags, and bilingual body sections
- Automatic tag aggregation and per-tag listing
- Centralized tag translations in `_data/tags.yaml`
- RU / EN language switch with persistent selection
- No database, no backend, no build-time dependencies beyond the static site generator

## Project Structure

- `_config.yml` — site title, theme, permalink, baseurl
- `_data/tags.yaml` — tag translations (RU / EN)
- `_includes/lang-head.html` — language visibility styles and initialization
- `_includes/lang-switch.html` — RU / EN switcher
- `_layouts/default.html` — base layout
- `_layouts/tea.html` — tea entry layout
- `index.md` — tea list and directory index
- `tags.md` — all tags page
- `assets/images` — tea images
- `YYYY-MM-DD-slug.md` — tea entries

## Deployment

The site is published as a static deployment:

1. `baseurl` is configured in `_config.yml` as `/tea_guide`.
2. The generated `_site` output is deployed through GitHub Pages.
3. Per-post `permalink` values and the global `permalink` rule produce URLs such as `/tea/:slug/`.

## Content Format

Each tea entry is a Markdown file with front matter. Typical fields include:

- `layout`
- `permalink`
- `tags`
- `title`, `title_ru`, `title_en`
- `name_translation_ru`, `name_translation_en`
- `origin_ru`, `origin_en`
- `terroir_ru`, `terroir_en`
- `type_ru`, `type_en`
- `variety_ru`, `variety_en`
- `rating`
- `rating_note_ru`, `rating_note_en`
- `image`


The body can contain bilingual sections using the existing language classes, for example a heading with a Russian span and an English span, followed by separate Russian and English paragraphs marked with the `lang-ru` and `lang-en` classes.

## Notes

This repository is intentionally small and focused on the pattern: **Markdown posts + structured front matter + data-driven tags + static deployment**. It can be reused as a starting point for any minimalist reference directory — teas, coffees, books, plants, or other catalogues.
