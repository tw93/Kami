---
paths:
  - "skills/kami/SKILL.md"
  - "skills/kami/CHEATSHEET.md"
  - "skills/kami/assets/**"
  - "skills/kami/references/**"
  - "skills/kami/scripts/**"
  - "scripts/tests/**"
  - "site/assets/demos/**"
  - "assets/fonts/**"
  - "README*.md"
  - "site/*.html"
---

# Templates, Rendering, Fonts, And Line-Break Verification

## Template, CSS, And Diagram Rules

- Style changes must update `references/design.md` and the matching template tokens.
- A CSS snippet in a reference doc is a shipped artifact, not prose: an agent copies
  it before it reads a template. Every fenced `css` / `html` block is scanned by
  `--check-docs` (inside `--check`) with the template rule set, and every `var()` it
  names must resolve to a registered token or one a shipped template defines. Teach
  from a component a template actually has; a recipe for assembling a new container
  is how a document ends up carrying three unrelated emphasis languages. Tag a
  deliberate counter-example inline with `/* avoid */` so the scan reads it as the
  lesson rather than the violation.
- A change touching template tokens, shared CSS gestures, or `references/design.md`
  visual rules must rebuild the affected demo outputs (`site/assets/demos/*.pdf` / `*.png`)
  in the same change, not as a later cleanup. Demos inline their CSS by copy, so they
  silently keep the old style otherwise. Report the sweep: rebuilt N demos, K
  unaffected. The off-palette guard in `scripts/lint.py` scans `site/assets/demos/*.html`
  for stale hexes as a backstop, but it cannot see rendered PDFs or PNGs.
  Repository scans must reject an empty expected demo set; installed skills may
  skip the site because it is outside their distribution boundary. Test both modes
  with a known violating demo whenever repository paths change.
- Templates intentionally inline their CSS rather than share a `_kami.css` partial:
  each template must stay a single self-contained HTML file the user can copy-paste
  with no build step. Fix CSS drift by applying the same change across the affected
  templates, never by introducing a build-time include.
- For document or template tasks, lock the output contract before editing: language,
  template, output format, page or length target, visual acceptance check, and
  verification command.
- Prefer the nearest existing template and deterministic verifier. Do not add a
  template, shared CSS layer, dependency, script flag, or optional mode unless the
  current request cannot be satisfied without it. A new template copies the nearest
  existing one, stays aligned with `references/design.md`, and adds demo coverage; a
  new document type also needs a schema in `references/schemas/`.
- Slides default to WeasyPrint HTML-to-PDF templates unless the user explicitly needs
  editable PPTX output.
- Mermaid diagrams: never embed raw beautiful-mermaid SVG into a PDF-bound template.
  WeasyPrint cannot resolve `color-mix()`, render `<foreignObject>`, or fetch a
  runtime web font, so always pipe through `scripts/mermaid_normalize.py` first
  (`--check` enforces this). `xychart-beta` is browser-only because it styles through
  `<style>` class selectors; use the hand-drawn chart diagrams for PDF. Full flow in
  `references/mermaid.md`.
- If `python3 scripts/build.py --verify` fails only because the host Python lacks PPTX
  fallback dependencies such as `python-pptx`, verify `slides` and `slides-en` from a
  temporary venv instead of treating the environment miss as a source regression.
- Resume templates (`assets/templates/resume.html`, `resume-en.html`, `resume-ko.html`) carry a two-page
  contract. Do not fix overflow by shrinking type or spacing globally first. Verify
  with `python3 scripts/build.py --verify resume`, `--verify resume-en`, and `--verify resume-ko`.
- Demo files such as `site/assets/demos/demo-resume-ko.html` own demo content, not the
  template contract. Durable rules go into templates or `references/`.

## Current Risk Areas

- WeasyPrint rendering is sensitive to font availability, solid hex tag backgrounds,
  page breaks, CJK fallback, and synthetic bold. Verify visually for template changes.
- Slide output has three paths: `slides-weasy*.html` for default PDF decks,
  `slides*.py` for the editable PPTX fallback, and
  `assets/templates/marp/slides-marp*.{md,css}` for Markdown-first Marp decks.
- Marp theme CSS inlines a full copy of the design tokens because Marp themes must be
  self-contained. `build.py --sync` / `--check` token-sync those files and the CSS
  lint rules scan them (both walk `shared.iter_template_files`), so token drift is
  caught. The remaining hole: the off-palette hex guard globs `*.html` only
  (`TEMPLATES/*.html` and `site/assets/demos/*.html`), so an off-palette color in Marp CSS
  still needs eyeball review.
- Resume targets require exactly two pages in all three language variants. Other
  `build_max_pages` values in `scripts/shared.py` are ceilings (one-pager 1, letter 1,
  changelog 2, equity-report 3; long-doc, portfolio, and slides-weasy are `0` =
  unlimited). Other undershooting documents are not flagged, so "this long-doc came out
  at 3 pages" is an authoring judgment call, not a gate failure. Landing pages are
  browser-only HTML with no page count at all.
- `scripts/render.py` sets PDF `/Author` from `git config user.name` or `KAMI_AUTHOR`
  only when the template still holds an author placeholder. `/Producer` and `/Creator`
  stay `Kami`.
- Long-doc TOCs use WeasyPrint `target-counter()` and stable chapter ids for rendered
  page numbers; do not reintroduce hand-written `.toc-page` spans. The row anchor must
  stay `display: block` with the numeral floated right: WeasyPrint 70.0 resolves
  `target-counter` to 0 on a flex anchor, and a `0` is valid-looking text that only the
  `--verify` link cross-check catches (production.md pitfall 24). Running headers
  default to `h1`. If a filled document does not use `h1` for chapter titles, add
  `.running-title` to the element that should drive the header.

## Critical Line-Break Scan

Applies before handing off any user-visible typeset deliverable (rendered PDF,
`README.md`, public site page).

- Scan page by page for three wrap candidates: a trailing line of only 1-2 words
  (orphan), a line one word away from wrapping, and a line that wraps early without
  filling its container. Confirm each in rendered context; an intentional short line
  is valid and does not need rewriting to make the count zero.
- Split the work: `python3 scripts/build.py --check-orphans <pdf>` and
  `--check-density <pdf>` catch PDF orphans and sparse pages deterministically; the
  manual pass covers what they cannot see, near-wrap and premature-wrap states inside
  a page, plus non-PDF surfaces (README and the responsive matrix in `references/design-web.md`).
- One confirmed defect means a whole-document sweep for that class, not a single-spot fix. Check container geometry and forced breaks before shortening copy; preserve
  facts and approved wording. Do not shrink type to dodge a wrap; deliberate layout
  changes must re-pass `python3 scripts/build.py --check` and the page-count
  contract.

## Verification

- Template or CSS changes: `python3 scripts/build.py --check` (CSS lint, token sync,
  base/variant cross-template `:root` consistency, currently CN to EN and CN to KO)
  plus `--verify` for the affected targets, or full `--verify` when the change is
  cross-template.
- Script changes: `python3 scripts/tests/test_build.py` and
  `python3 scripts/build.py --check`. Run full `--verify` only when the render
  pipeline itself changed (`render.py`, `verify.py`, WeasyPrint handling).
- Font-stack changes (any `--serif` / `--mono` / SVG `text` chain): rebuild the
  examples, then `python3 scripts/build.py --check-fonts assets/examples/*.pdf`. The
  page-count contract cannot see which family actually drew the text, and a wrong one
  renders cleanly; this is how the diagram labels were found splitting mid-word across
  two faces.
- Demo changes: regenerate the affected demo outputs and confirm page counts stay in
  range. Font issues: `bash scripts/ensure-fonts.sh`, then rebuild the target.
- MCP server changes: smoke the stdio protocol end to end (initialize, tools/list, one
  tools/call per changed tool) through a scripted stdin session, and check that output
  stays newline-delimited JSON with no stray prints on stdout.

## Fonts

`references/production.md` Part 1 «Fonts» owns the full stack: per-language family
chains, fallbacks, `@font-face` paths, and the recovery flow. Two facts that must not
drift out of it:

- `Source Han Serif KR` is the real family name inside the bundled OTFs and must stay
  in every Korean fallback chain, otherwise fontconfig cannot resolve the
  `ensure-fonts.sh`-downloaded font by name on an offline Linux skill install.
- CJK families lead every stack that CJK text can reach, Latin faces trail. A leading
  Latin serif ends the stack walk for characters it lacks, which sends each ideograph
  to fontconfig separately and splits words across two faces inside inline SVG
  (`production.md` pitfall #4.1). The `-en` templates are the deliberate exception:
  they are Latin documents, so `Charter` stays first there. The `social-cards`
  templates are the other: they carry no inline SVG, and their Latin letters and
  digits are set in Charter the way the published card sets were.
- The commercial TsangerJinKai02 files never ship inside the skill package, so a
  sandboxed install has no primary CJK serif and falls through the chain. Keep the
  chain wide (Source Han Serif SC and CN, Noto Serif CJK SC and Noto Serif SC, Songti
  SC, STSong, SimSun) so it lands on some serif rather than a system sans.
- `bash scripts/ensure-fonts.sh` downloads into the XDG user font dir
  (`${XDG_DATA_HOME:-~/.local/share}/fonts/kami`, override with `KAMI_FONT_DIR`),
  never into the skill's `assets/fonts`, so an installed Claude Desktop skill stays
  small. Inside a repo checkout it first restores missing or truncated font files from the root
  `assets/fonts/` into the skill's ignored font directory. It downloads to the user
  font directory only when usable fonts are still missing. Commercial use of TsangerJinKai02 requires
  the appropriate license.
