# Agent conventions — Kindle Reader

Read this file before committing. Automated jobs (Grok, Cursor, Claude) and human editors follow the same rules.

## Purpose

This repo publishes a **public**, text-only reading site for the Kindle Experimental Browser. Keep pages light, plain, and non-confidential.

## What you may change

- Add or overwrite **article markdown** under a section folder (for example `liquidity/`).
- Prefer editing **your own** files only. Do not rewrite other agents' articles unless asked.

## What you must not change

- Layouts (`_layouts/`), includes (`_includes/`), `_config.yml`, `_data/`, or index/archive pages (`index.md`, `*/index.md`, `*/archive.md`).
- Do not add JavaScript, CSS files, images, HTML snippets, or external resources.
- Do not add GitHub Actions, Node, or bundler config.

Indexes are generated with Liquid. Agents never need to touch them.

## File layout

| Kind | Path pattern | Example |
|------|--------------|---------|
| Dated article | `<section>/YYYY-MM-DD-short-slug.md` | `liquidity/2026-12-04-fed-balance-sheet.md` |
| Evergreen article | `<section>/short-slug.md` | `liquidity/glossary.md` |

## Required front matter

Every article:

```yaml
---
title: Plain, specific title
section: liquidity
type: dated        # or: evergreen
date: 2026-12-04   # required for dated; omit for evergreen
summary: One sentence shown on index pages.
layout: article
---
```

- `section` must match the folder name and an entry in `_data/sections.yml`.
- `date` uses `YYYY-MM-DD`. Site timezone is `America/Chicago` with `future: false`.

## Writing rules

- Plain markdown only: headings, paragraphs, bullet lists, bold.
- No tables, images, HTML, footnotes, or embedded media.
- Keep articles under about **1,200 words**. If longer, split into parts that link to each other with relative paths.
- Lead with a **2–3 sentence summary**, then the detail.
- Cite sources as **plain links** at the end of the article.

## Public site rule

This site is public on GitHub Pages. **Never** include:

- Customer or client names
- Internal system URLs
- Credentials or secrets
- Confidential company detail

Summaries must be safe for anyone to read.

## Commit rules

- Commit directly to `main`.
- Message format: `add: <section>/<filename>` or `update: <section>/<filename>`.
- One article per commit where practical.

## Adding a new section (humans only)

Agents do not create sections. A human adds:

1. An entry in `_data/sections.yml` (see comments there).
2. A folder `<id>/` with `index.md` (copy from `liquidity/index.md` and change `section`).
3. Optional `archive.md` for dated-heavy sections.

Examples:

- **Daily Brief** — dated, new file every day under `daily-brief/`.
- **Reference** — evergreen only under `reference/`.
