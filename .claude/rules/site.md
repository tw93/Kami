---
paths:
  - "site/**"
  - "README*.md"
  - "llms.txt"
  - "skills/kami/assets/templates/landing-page*"
  - "skills/kami/assets/diagrams/**"
  - "skills/kami/scripts/site_facts.py"
  - "skills/kami/scripts/shared.py"
  - "skills/kami/references/writing.md"
  - "skills/kami/references/schemas/*.json"
  - "skills/kami/references/design-web.md"
  - "skills/kami/SKILL.md"
  - "skills/kami/CHEATSHEET.md"
  - "scripts/tests/test_site.py"
---

# Site, Landing Pages, And Public Visibility

## Site Surfaces

- Public site surface under `site/`: `index.html` plus `index-zh|en|ja|ko|tw.html`,
  the English-only prose pages `developers|about|contact|privacy.html`, `styles.css`,
  `llms.txt`, `robots.txt`, `sitemap.xml`, `vercel.json`. `styles.css` is Kami's own site shell
  (language switcher, gallery, responsive behavior, `.hero.doc` / `.prose` for the
  prose pages); generic template rules never belong there.
- Agent-facing site surface, also under `site/`: `index.md` (Markdown twin of the homepage; `vercel.json`
  *redirects* `/` here for `Accept: text/markdown` and `/?mode=agent`, because Vercel
  applies `rewrites` only after the filesystem and `/` always matches `index.html`),
  `developers|about|contact|privacy.md`, `developers/llms.txt`, and the generated
  `.well-known/agent-skills/index.json`, `.well-known/mcp/server-card.json`,
  `feeds/catalog.jsonld`, `schemamap.xml`, `kami-skill.md` (served at `/SKILL.md` through a rewrite; it must not be named `SKILL.md`, or the skills CLI installs the site). Every new prose page needs its `.md` twin,
  a `rewrites` entry for the extensionless URL, and a `sitemap.xml` row.
  The `has`-conditioned redirects and the `Link` headers are only observable on a
  deploy: verify them with `curl -sI` against the preview URL, never locally.

## Public Site And Copy Rules

- For hosted-site or public-landing work, separate generic template work from Kami's
  own website first. Generic behavior lives in `assets/templates/landing-page*` and
  `references/`; Kami site facts live across `site/index*.html`, `site/styles.css`,
  `README.md`, `site/llms.txt`, `site/robots.txt`, `site/sitemap.xml`, and
  `site/vercel.json`. Public facts are wider
  than the hero: pricing, install path, version, release, support, analytics, FAQ, and
  positioning claims move together across pages, metadata, AI files, and download
  links. Do not leave a site-only analytics or tracking change contradicting the
  "no analytics" copy elsewhere.
- Landing or documentation-site work follows `references/design-web.md` «Landing
  Page (screen-first)»: its «Documentation site» subsection for the doc shell (sidebar
  rail, on-this-page TOC, borderless prev/next pager), then the «Responsive
  screenshot verification» subsection that closes the section (breakpoint, tablet, and baseline screenshots
  per locale, objective line-widow scan) before shipping.
- Content changes should avoid CSS churn unless layout behavior is part of the task.
- Public copy states the product function before design terminology. Write each locale
  naturally, preserve approved taglines and personal stories, and keep claims identical
  across HTML, Markdown, metadata, and FAQ JSON-LD. Writing rules and schema comments
  must not require poetic captions, invented benefits, numeric filler, or rewrite quotas.
  Distinguish local document processing from update checks, remote assets, and the AI
  provider’s data handling.
- AI and public visibility spans `site/index*.html`, `site/llms.txt`, `site/robots.txt`,
  `site/sitemap.xml`, FAQ JSON-LD, README install text, diagram counts, and release archive
  links. Diagram count and names must stay aligned across `SKILL.md`, `CHEATSHEET.md`,
  `README.md`, `index*.html`, and `assets/diagrams/`.

## Verification

- Public site or AI visibility changes: check `site/index*.html`, README,
  `site/llms.txt`, `site/robots.txt`, `site/sitemap.xml`, JSON-LD, FAQ, install links, and download links
  together, then serve the page and verify the responsive matrix in
  `references/design-web.md` per locale.
