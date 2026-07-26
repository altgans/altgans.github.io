# Handover — markdown-driven site

A static site that turns a folder of markdown files into a navigable, linkable, queryable website. Human writes posts; LLM writes everything else.

---

## 1. Philosophy

- **Static HTML, period.** No SPA, no hydration, no React, no client framework. JS is opt-in, per-feature, in tiny islands.
- **Human-readable HTML.** Templates read like HTML. No utility-class soup, no JSX component trees.
- **Markdown is the source of truth.** Wikilinks, tags, dates, structure — all in plain markdown with frontmatter.
- **Build-time > runtime.** Aggregations, graphs, previews, indices — all computed at build, served as HTML or JSON.
- **The data model is the product.** Wikilinks, backlinks, tags, and related posts are first-class data, not scraped from rendered HTML.

## 2. Tech stack

| Concern | Choice | Why |
|---|---|---|
| Site engine | **Astro 5+** (static output) | Content Collections + Zod schemas = typed post model; rich remark/rehype ecosystem; outputs clean HTML |
| Package manager | **npm** | No Python needed; remark plugins are JS |
| Language | **TypeScript** | Catches LLM mistakes at compile time |
| Markdown | **remark / rehype** | Composable plugin pipeline; wikilinks = custom remark plugin |
| Schema validation | **Zod** | One source of truth for the post shape |
| Templates | **`.astro` files** | HTML-like, server-rendered, no runtime |
| CSS | **Plain CSS** (or Tailwind v4 via `@apply` if desired) | Hand-written, no utility soup in HTML |
| Client JS | **Vanilla, ~5kb total** | One file per feature, no framework |
| Output | **`dist/` static HTML** | Deploy anywhere |

### Not used

- No React / Vue / Svelte islands (default off; add only if a feature truly needs interactivity)
- No Tailwind utility classes in HTML (if Tailwind is used, it's via `@apply` in `.css` files)
- No MDX unless a post genuinely needs embedded components
- No CMS, no database, no API

## 3. Quick start

```bash
# In a fresh empty repo
npm create astro@latest -- --template minimal --typescript strict --no-install .
npm install
npm install remark remark-gfm rehype-slug rehype-autolink-headings shiki
# Wikilink plugin and project-specific deps added as we go

npm run dev      # http://localhost:4321
npm run build    # → dist/
npm run preview  # serve dist/ locally
```

## 4. Repo layout

```
.
├── astro.config.ts              # Astro + integrations config
├── tsconfig.json                # strict
├── package.json
├── public/                      # static assets, served as-is
│   └── js/                      # tiny per-feature JS files
│       ├── miller.js            # Miller columns (~40 lines)
│       └── previews.js          # hover link previews (~50 lines)
├── src/
│   ├── content.config.ts        # Zod schemas for collections (the contract)
│   ├── content/
│   │   └── posts/               # ← THE HUMAN WRITES HERE
│   │       └── *.md
│   ├── layouts/
│   │   ├── BaseLayout.astro     # <html>, <head>, inlines previews.json
│   │   └── PostLayout.astro     # wraps a single post
│   ├── components/
│   │   ├── Header.astro
│   │   ├── Footer.astro
│   │   ├── PostCard.astro
│   │   ├── MillerColumns.astro  # Miller columns renderer
│   │   ├── Graph.astro          # build-time SVG graph
│   │   └── HoverPreview.astro   # the preview popup element
│   ├── plugins/
│   │   ├── wikilinks.ts         # custom remark plugin
│   │   ├── backlinks.ts         # populates entry.data.backlinks
│   │   └── excerpts.ts          # populates entry.data.excerpt
│   ├── lib/
│   │   ├── graph.ts             # builds nodes/edges for viz
│   │   ├── previews.ts          # builds previews.json
│   │   └── miller-tree.ts       # builds Miller column tree
│   └── styles/
│       ├── base.css             # reset + typography
│       └── posts.css            # post-specific styles
└── HANDOVER.md                  # this file
```

## 5. Authoring posts (human guide)

### File location

`src/content/posts/<slug>.md` where `<slug>` is the URL-safe filename without `.md`.

Examples:
- `src/content/posts/about.md` → `/posts/about`
- `src/content/posts/2025-08-27-eleventy-vs-astro.md` → `/posts/2025-08-27-eleventy-vs-astro`

### Frontmatter (required + optional)

```markdown
---
title: About this website
date: 2025-08-27
tags: [meta, site]
summary: A one-sentence description used in previews and listings.   # optional
draft: false                                                         # optional, default false
---
```

The Zod schema in `src/content.config.ts` is the contract. The build fails loudly if anything is missing or wrong.

### Body

Standard markdown plus:

#### Wikilinks
```
[[post-slug]]                      → link to /posts/post-slug
[[post-slug|custom label]]         → link with custom text
[[Post Title|auto-resolved]]       → resolves by title if slug not exact match
```

Broken wikilinks (target doesn't exist) emit a build warning by default. Set `strict: true` in `src/plugins/wikilinks.ts` to fail the build.

#### Standard markdown
GFM is enabled (`remark-gfm`): tables, task lists, strikethrough, autolinks.

#### Code blocks
Fenced code blocks are syntax-highlighted at build time (Shiki, build-time, no client JS).

#### Images
Local: `![alt](./image.png)` — placed next to the post or in `src/content/posts/_assets/`.
Remote: full URL, no processing.

### What the human does NOT touch

- `.astro` files
- `astro.config.ts`
- `src/content.config.ts`
- Anything in `src/plugins/`, `src/lib/`, `src/components/`, `src/layouts/`

If a post needs a feature that doesn't exist (a new component, a new layout), the human asks the LLM to build it. The post itself stays plain markdown.

## 6. How the build works

```
.md files
    │
    ▼
remark pipeline (src/plugins/wikilinks.ts, etc.)
    │  - rewrites [[wikilinks]] to <a>
    │  - emits edges (outbound links) per post
    ▼
Zod schema validation (src/content.config.ts)
    │  - errors on missing/invalid frontmatter
    ▼
Content Collection (typed entries)
    │  - each entry has: slug, data, body, rendered html
    │  - custom transforms add: backlinks, excerpt, readingTime
    ▼
Build-time data (src/lib/)
    │  - graph.ts       → nodes, edges, adjacency
    │  - previews.ts    → previews.json
    │  - miller-tree.ts → hierarchical tree
    ▼
Astro components render HTML
    │  - layouts, components
    │  - inline <script type="application/json"> for previews data
    ▼
dist/  (static HTML + ~5kb JS)
```

## 7. Conventions

### Naming
- **Filenames:** lowercase, hyphenated, no spaces. `2025-08-27-about.md` is fine for dated posts.
- **Slugs:** derived from filename by default. Override in frontmatter with `slug: custom-slug` if needed.
- **Wikilink targets:** the `slug` of the target post, not the title.

### Code style
- **TypeScript strict.** No `any` in plugin code.
- **One file per feature.** No god-files.
- **Build-time over runtime.** If you're tempted to write a `useEffect`, write a remark plugin instead.
- **No new dependencies without a reason.** Each dep is a future upgrade tax.

### CSS
- **One concern per file** in `src/styles/`.
- **No utility classes in HTML.** If you want utility-style authoring, use Tailwind v4's `@apply` inside CSS files.
- **Respect `prefers-color-scheme`** even if the aesthetic is "no colors" — dark mode is one media query.

### JavaScript
- **Vanilla, ES2022+**, no transpilation beyond what Astro/Vite do anyway.
- **One file per feature** in `public/js/`. Loaded with `<script type="module">` from the relevant layout.
- **Total budget: ~5kb gzipped.** If a feature exceeds this, rethink it.
- **No frameworks.** No Alpine, no htmx, no Preact. If you need state, write 30 lines of vanilla.

### Accessibility
- All interactive JS must work without JS (graceful degradation or full fallback).
- All interactive elements keyboard-accessible.
- Hover previews must also trigger on focus.

## 8. Plugin surface — how to extend

### Add a markdown feature (e.g. callouts, math, embeds)

1. `npm install <remark-plugin-name>`
2. Add it in `astro.config.ts` under `markdown.remarkPlugins`
3. If it needs config, pass options there

### Add a custom markdown transform

1. Create `src/plugins/<name>.ts` exporting a remark plugin function
2. Add it in `astro.config.ts`
3. If it produces data the templates need, populate `file.data.frontmatter` so it lands in the entry's typed `data`

### Add a new post field

1. Update the Zod schema in `src/content.config.ts`
2. Existing posts fail the build until updated — this is intentional, fix them
3. Use `entry.data.<newField>` in any `.astro` component

### Add a new visualization

1. Compute data in `src/lib/<viz>.ts` from `getCollection('posts')`
2. Either:
   - **Build-time SVG:** create `src/components/<Viz>.astro` that renders SVG from the data
   - **Client-side:** write a `<Viz>.astro` that inlines the data as JSON + loads a JS module

### Add a new layout/route

- Page routes: `src/pages/<path>.astro` — calls `getCollection`, passes to a layout
- Layouts: `src/layouts/<Name>Layout.astro` — wraps `<slot />`

## 9. Features roadmap (in build order)

1. ✅ Astro skeleton + content collection + Zod schema
2. ✅ Base layout + typography
3. ✅ Custom remark wikilink plugin
4. ✅ Post listing + individual post pages
5. ✅ RSS feed
6. ✅ Backlinks (transform populating `entry.data.backlinks`)
7. ✅ Excerpts (for previews + cards)
8. ✅ Miller columns view (`/explore`)
9. ✅ On-hover link previews
10. ✅ Build-time SVG graph (`/graph`)
11. ⬜ Tag pages
12. ⬜ Full-text search (build-time index, client-side fuzzy search via Pagefind or similar)
13. ⬜ Reading time
14. ⬜ Sitemap

Each step is a small PR. Don't batch.

## 10. Deployment

Output is `dist/`. Deploy to any static host:
- **Netlify / Vercel / Cloudflare Pages:** zero config, build command `npm run build`, output `dist`
- **GitHub Pages:** push `dist/` to `gh-pages` branch, or use an action
- **Self-hosted:** `rsync dist/ user@host:/srv/www/`

No environment variables required for the static build. Add a `.env` only if a feature needs one.

## 11. What "done" looks like for a post

A human writes a single `.md` file. They run `npm run dev`. They see the post rendered at `/posts/<slug>` with:
- Working wikilinks (clicking jumps to the target post)
- Hover previews on every internal link
- Correct backlinks visible somewhere on the page
- Correct tags in the metadata

No code was written to make this happen for that specific post. The infrastructure handles it.

If it doesn't, the bug is in the infrastructure, not the post. Fix the infrastructure, not the post.