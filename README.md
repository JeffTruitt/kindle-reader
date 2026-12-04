# Kindle Reader

A very simple, text-only reading site for the **Kindle Experimental Browser** (old WebKit, e-ink). Markdown in this repo is published with **GitHub Pages** + Jekyll from the `main` branch root.

**Live site:** https://jefftruitt.github.io/kindle-reader/

## Why it looks this plain

Kindle's browser is unreliable with modern CSS and JavaScript. This site uses:

- No JavaScript
- No external fonts, CDNs, images, or analytics
- One small inline stylesheet (block layout only)
- Large tap targets for Home / Up / Previous / Next
- Black text on white

## Editing content

1. Read **[AGENTS.md](AGENTS.md)** before committing (humans and automated agents).
2. Add articles under a section folder (see conventions there).
3. Push to `main`. Pages rebuilds automatically.

Indexes (home and section pages) are generated with Liquid. Do not hand-edit article lists into those pages.

### Sample pages

Launch includes sample articles under `liquidity/` titled **SAMPLE - delete me** (two dated for Previous/Next, one evergreen). Delete them after you verify the build on a Kindle.

### Adding a section

1. Add an entry to `_data/sections.yml` (shape and examples are in that file).
2. Create a folder, e.g. `daily-brief/` or `reference/`.
3. Copy `liquidity/index.md` into the new folder; set `section` (and title) to match.
4. For dated-heavy sections, also copy `liquidity/archive.md` and set `section`.

No layout edits required.

| Section style | Pattern | Notes |
|---------------|---------|--------|
| Daily Brief | `daily-brief/YYYY-MM-DD-slug.md` | Dated; Latest + Archive on the index |
| Reference | `reference/short-slug.md` | Evergreen only; alphabetical list |

## Local preview (optional)

If you have Ruby/Jekyll:

```bash
jekyll serve --baseurl /kindle-reader
```

Open http://127.0.0.1:4000/kindle-reader/

GitHub Pages builds the site without a Gemfile. Do not add plugins outside the [Pages allowlist](https://pages.github.com/versions/).

## Hosting notes

- **Public only.** GitHub Pages cannot password-protect a site. Keep content non-confidential (see AGENTS.md).
- `robots.txt` disallows crawlers; every page has `noindex,nofollow`.
- Timezone: `America/Chicago`. `future: false` so a file dated “today” is not hidden by UTC skew.
- No sitemap or RSS feed.

## Kindle smoke test

1. Open https://jefftruitt.github.io/kindle-reader/ on the Kindle browser.
2. Tap **Liquidity** → **Latest** → confirm the sample dated article.
3. Tap **Up**, then an Evergreen sample; tap **Home**.
4. Confirm body text is readable at the default zoom without pinch-zooming.
