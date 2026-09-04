# CLAUDE.md

Guidance for Claude Code working in this repository.

## What this is

Jaeha Lee's personal site — a **Jekyll** site on the **Hydejack** theme,
published at https://jaeha0526.github.io via GitHub Pages.

## Commands

```bash
bundle install
bundle exec jekyll serve      # http://localhost:4000
bundle exec jekyll build      # -> _site/
```

`bundle exec` is not optional — the Gemfile pins Jekyll 4.3 and the theme.

## Publishing model — build locally, not on GitHub Pages

The Gemfile uses plugins GitHub Pages does **not** support:
`kramdown-math-katex` (compiles math to KaTeX at build time, needs a JS runtime
via `duktape`), plus `jekyll-last-modified-at` and `jekyll-compose`. A
GH-Pages-side build would silently drop them. Build locally (or on a permissive
CI) and push the result.

## Adding a post

Posts are `_posts/YYYY-MM-DD-slug.md`. Frontmatter that this site actually uses:

```yaml
---
layout: post
title: "Title in sentence-ish case"
date: 2026-08-19 16:00:00 +0000
hook: >
  One or two sentences shown as the teaser on index cards. Make it the
  sharpest line in the piece, not a summary.
categories: [projects]        # or [blog]
tags: [kkanbu, claude, llm]   # 5+ tags; reuse existing vocabulary
image:
  path: /assets/img/blog/some-thumbnail.png
description: >
  Longer paragraph used for SEO / meta description.
---
```

- **`categories` drives navigation.** `_featured_categories/projects.md` and
  `blog.md` are the two list pages; a post with any other category won't appear
  in the menu.
- **Tags are a shared, normalized vocabulary** with clickable chips at the
  bottom of each post and a `/tags/` index. Reuse an existing tag rather than
  coining a near-duplicate.
- ⚠️ **Jekyll silently skips future-dated posts.** A post that "doesn't appear"
  is almost always dated ahead of the build clock. Check the date first.
- The date in the filename and the `date:` field must agree, or ordering on the
  index goes wrong.

## Layout

```
_config.yml            Site title, description, keywords, sidebar menu, author key
_data/authors.yml      Author records — `author:` in _config.yml refers to a key here
_data/social.yml       Sidebar social links
_posts/                Blog posts
_featured_categories/  The list pages (projects, blog) that the menu points at
_layouts/, _includes/, _sass/   Theme overrides (edits here shadow the gem)
assets/img/blog/       Post images and thumbnails
about.md, posts.md, tags.md, 404.md   Standalone pages
sitemap.xml, robots.txt   Hand-maintained — update when adding/removing sections
```

Theme files live in the `jekyll-theme-hydejack` gem. To change something, copy
the file into the matching local `_layouts/` / `_includes/` / `_sass/` path and
edit the copy; local files shadow the gem.

## SEO

`sitemap.xml` and `robots.txt` are checked in and maintained by hand alongside
`jekyll-sitemap`. When a URL is added or removed, update `sitemap.xml` and add
a `redirect_from:` entry to the new page for any dead path (see
`_featured_categories/projects.md`, which absorbs the old `/research/`).
