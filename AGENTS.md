# Kami Agent Guide

## Project

Kami is a document-generation skill and template system: self-contained editorial HTML
templates rendered to PDF / PPTX / PNG, plus reference specs, demo assets, and a
packaged skill archive. `SKILL.md` is the runtime manual for producing a document.
This file is the maintenance guide for changing the repository itself, and it records
the traps that a fresh read of the code does not reveal.

## Layout

One repository, three top-level roles, and the install tools only ever copy the first:

- `skills/kami/` is the skill and the only thing users install: `SKILL.md`,
  `CHEATSHEET.md`, `VERSION`, `LICENSE`, `references/`, `scripts/`, and the light
  `assets/` (templates, diagrams, logo, the two small font files). `npx skills add
  tw93/kami` copies exactly this directory; `bash scripts/package-skill.sh` zips it
  as `kami/` for Claude Desktop; `plugins/kami/skills/kami/` is a generated copy of it
  inside the Claude and Codex plugin. Ignored render output lives in
  `skills/kami/assets/examples/`. Every skill-relative path in `SKILL.md`
  resolves inside this directory, so nothing here may reach up into the repo.
- `site/` is kami.tw93.fun. The Vercel project's Root Directory is `site` (project
  setting, not a file), so only this tree deploys and `site/vercel.json` is the only
  Vercel config. It carries the pages, `styles.css`, `llms.txt`, `robots.txt`,
  `sitemap.xml`, `vercel.json`, `.well-known/`, `feeds/`, and the heavy showcase and
  demo assets. Skill facts it shows (`SKILL.md`, the discovery files) are generated
  into it, never hand-copied. `/SKILL.md` and `/kami-skill.md` send
  `X-Robots-Tag: noindex`: agents can still fetch the markdown, and search
  engines should not score that file as an HTML page.
- The root holds repository tooling only: `scripts/` (`build_metadata.py`,
  `package-skill.sh`, `release_gate.py`, `draft-release-notes.py`, `tests/`),
  `assets/fonts/` (the commercial TTFs; run `bash skills/kami/scripts/ensure-fonts.sh`
  once after cloning to copy them into the skill's ignored `assets/fonts/`, otherwise
  templates fall back to jsDelivr), `evals/` (the end-to-end skill eval suite, see
  Evals below), `docs/`, and `.github/`.

Run skill-side commands from `skills/kami/` (`cd skills/kami && python3
scripts/build.py --check`); the paths below are written from that directory unless
they start with `scripts/build_metadata.py`, `scripts/package-skill.sh`,
`scripts/release_gate.py`, or `scripts/tests/`, which live at the root. Paths under
`site/`, `plugins/`, `docs/`, `.github/`, `.claude-plugin/`, and `.agents/` are also
relative to the repository root.

## Repository Map

Only the entries whose role is not obvious from the filename:

- `SKILL.md` - skill routing plus the document-side build and verify commands.
  `CHEATSHEET.md` - quick design reference. Both ship inside the package.
- `references/design.md` (core + print), `design-web.md` (landing pages, docs, dashboards, responsive checks), `design-deck-social.md` (slides, social cards), `writing.md`, `production.md`, `diagrams.md` - full specs.
  `production.md` Part 4 is the single source of truth for render failures, their
  verified causes, and their fixes; add pitfalls there, not here.
  `docs/release.md` - release notes, release flow, demo screenshot regeneration.
  `anti-patterns.md`, `resume-writing.md`, `mermaid.md`, `deck-preflight.md`,
  `brand-profile.md` and `brand.example.md` - scoped guides.
- `references/tokens.json` (color tokens, drift-checked by `scripts/tokens.py`),
  `references/mermaid-theme.json` (Kami to beautiful-mermaid theme, kept in sync with
  `tokens.json`), `references/checks_thresholds.json` (rhythm / density / orphan /
  visual thresholds read by `checks.py` and `visual.py`). These are live inputs to
  gates: editing a number changes what passes.
- `references/schemas/` - one JSON Schema subset per document type. The `$comment`
  fields carry the per-field quality bar distilled from `writing.md`, so schema edits
  and `writing.md` edits move together.
- `scripts/shared.py` - the canonical registries (`HTML_TEMPLATES`,
  `SCREEN_TEMPLATES`, `PPTX_TEMPLATES`, `MARP_TEMPLATES`, `DIAGRAM_TEMPLATES`) and each template's
  `build_max_pages`. `build.py` derives its internal build targets from them;
  Marp stays discovery-only because it uses an external CLI. Add or remove a
  template or diagram here, never in a per-script dict.
- `scripts/render.py` - the single render entry (`render_pdf`, `build_slides`, PDF
  metadata stamping). `build.py`, `verify.py`, and `mcp_server.py` all call it; never
  open a second WeasyPrint call site.
- `scripts/diagram_geometry.py` checks annotated architecture SVG through the existing
  lint entry points. Keep geometry in the actual rect/line/polyline attributes,
  never a second JSON source. Mark node rectangles, edge shafts and label masks;
  leave boundary frames and arrowheads unmarked. Static mask checks do not replace
  rendered text-fit and arrowhead inspection.
- `scripts/deliver.py` - `build.py --deliver`, the one command `SKILL.md` gives an
  agent to finish a document: every document gate in a fixed order, the render, page
  images, and a single READY / NOT READY verdict. It owns the order; the individual
  `--check-*` flags stay for debugging one gate. Template family comes from content IR
  `type`, else from stylesheet overlap with the registered templates.
  `deliver(args, result)` also fills a dict with the same outcome for the MCP
  `kami_deliver` tool; `mcp_server.DELIVER_GATE_RULES` maps every deliver gate to a
  `kami_check` rule or declares it deliver-only, and `test_mcp` fails on a new gate
  that is in neither.
- `scripts/chart.py` - `build.py --chart` / `--check-charts`: data spec to SVG for
  bar, line, hbar, donut, candlestick, and waterfall. Chart geometry lives only here;
  each SVG embeds its spec in `data-kami-spec` and the drift gate regenerates and
  compares the marks. The five chart files in `assets/diagrams/` are its output for
  their demo data: change a chart's look in `chart.py` and regenerate them, never
  edit their SVG by hand (`--check` fails on drift).
- `scripts/brand_extract.py` - drafts a brand profile from a public website (colors,
  fonts, logo candidates, one contrast-checked accent). It fetches only the page and
  same-site stylesheets and never writes into `~/.config/kami/`.
- `scripts/html_visibility.py` - shared static HTML/CSS visibility analysis for
  `content.py` coverage and `checks.py` residue checks. Keep its conservative
  coverage and residue modes distinct; it does not implement browser layout.
- `scripts/tests/test_build.py` - the stable test entry point; sibling `test_*.py`
  modules group tests by responsibility, with counters and fixtures in `support.py`.
  `scripts/tests/corpus/<gate>/{flag,pass}/` is the labelled corpus for the PDF
  gates (orphans, density, resume balance), rendered and judged by `test_corpus.py`.
  Before changing a value in `checks_thresholds.json`, run it and read the per-gate
  `CORPUS:` line; a fixture that flips is the cost of the change, not noise.
  A rendered test that needs a line break forces it (`<br>`) instead of relying on
  font metrics: CI's Ubuntu has no Charter, the fallback fit a whole 330px line.
- `scripts/mermaid_normalize.py` - re-themes a beautiful-mermaid SVG to the Kami
  palette and makes it WeasyPrint-safe. Pure Python, no Node, ships in the package.
- `scripts/mcp_server.py` - zero-dependency MCP stdio server exposing
  `kami_templates` / `kami_doctor` / `kami_render` / `kami_check` /
  `kami_deliver` / `kami_screenshot`, so an MCP-capable agent can diagnose, render, and verify
  without reading `SKILL.md`. Register
  with `claude mcp add kami -- python3 <checkout>/skills/kami/scripts/mcp_server.py`.
- `scripts/math_render.py`, `scripts/mathjax_svg.js`, `scripts/ensure_mathjax.sh`,
  `scripts/mathjax-runtime/` - strict LaTeX to MathJax SVG; `render.py` imports
  `math_render`. This is the only Node dependency (Node 20 or 22+, refused otherwise),
  installed on demand by `ensure_mathjax.sh` from the tracked `package-lock.json`;
  all four ship in the package allowlist.
- `scripts/site_facts.py` - public-site fact drift checks (install commands, version,
  template and diagram counts across `site/index*.html`, the root `README.md`,
  `site/llms.txt`), wired into `build.py --check`; it resolves those files through
  `shared.REPO_ROOT` / `shared.SITE_ROOT` and skips itself in an installed skill.
- `scripts/check-update.sh` - quiet daily update check invoked from `SKILL.md`;
  writes a local cache marker, then resolves the latest published GitHub Release
  at most once per day. It uploads no user document or task content and stays
  silent on failure.
- `site/assets/showcase/` - README and public-site screenshots only.
  `site/assets/demos/` - README showcase demos. Neither is part of the skill.
- `assets/diagrams/src/*.mmd` - Mermaid source of the sequence / class / er diagrams.
  `assets/templates/marp/` - the Markdown-first Marp deck variant.
- `dist/` is ignored. The release archive is built by `release.yml` from
  `skills/kami` and uploaded as a release asset; nothing tracks it.
- `plugins/kami/`, `.claude-plugin/marketplace.json`,
  `.agents/plugins/marketplace.json`, and the site's discovery files are
  **generated**; see `.claude/rules/packaging-and-mirrors.md`.
- Public and agent-facing site surfaces under `site/`: see `.claude/rules/site.md`.
- `.github/workflows/check.yml` (PR/push CI) and `release.yml` (tag-triggered build
  and asset upload).

Reference docs are English-first and never forked per language. Inline CJK examples
are fine where the rule itself is about CJK typography (term annotation, punctuation,
spacing); language-specific output differences (CN/EN/KO) live in templates, not in
duplicated reference files.

## Commands

`python3 scripts/build.py --help` prints the authoritative flag list and the module
map. Read it instead of trusting any copy; hand-maintained lists here have gone stale
before. The commands it does not cover:

```bash
# from the repository root
python3 scripts/build_metadata.py            # regenerate plugins/kami, marketplaces, site discovery files
python3 scripts/build_metadata.py --check    # drift check for the same
python3 scripts/check_guidance_budget.py     # agent guidance budget, path globs, and routing check
python3 scripts/check_guidance_budget.py --self-test
bash scripts/package-skill.sh dist/kami.zip  # build the Claude Desktop archive from skills/kami
python3 scripts/tests/test_build.py          # full test suite
python3 scripts/draft-release-notes.py V1.4.0..HEAD --version V1.4.1 --title "Steadier Hand"
claude plugin eval . --runs 2 --ablation none -j 4 --keep-temp --trust-plugin --no-publish \
  --threshold 0 --judge-model sonnet --allow-tools Bash Write Edit   # end-to-end skill evals
python3 evals/score.py                       # deterministic gates over the newest eval run
# from skills/kami
bash scripts/ensure-fonts.sh                 # recover missing or truncated CJK fonts
python3 scripts/mcp_server.py                # MCP stdio server (render / check / screenshot)
python3 scripts/mermaid_normalize.py raw.svg -o clean.svg
```

## Working Rules

- `SKILL.md` is loaded whole on every trigger, so it carries routing, the execution
  contract, hard prohibitions, `--deliver`, and the feedback protocol, nothing else.
  Type-specific procedure (page density, resume recruiter pass, landing site mode,
  charts, illustrations) lives in the reference the tier table already sends the
  agent to. Before adding a paragraph to `SKILL.md`, name the eval case it fixes;
  before removing one, run the suite and compare against the last baseline.

- Do not use graphic emoticons in docs, template comments, or script output. Use `OK:`
  and `ERROR:` for script status text.
- Do not use em dashes (U+2014) in repository docs, generated documents, template
  comments, or site copy; use colons, commas, periods, or parentheses. Self-check:
  `grep -rn "$(printf '\342\200\224')" README.md site/llms.txt site/index*.html`. Teaching
  counter-examples inside `references/anti-patterns.md` are exempt; its rule #28
  covers the generated-document side.
- Brand profile support is optional context. Keep public examples in `references/`; do
  not hard-code a maintainer's private local profile.
- Demo, reference-example, and handoff content distilled from a maintainer's private
  documents (resume, business proposal, pricing, client names) must be de-identified
  before it lands in the repo: swap in public figures, public projects, or invented
  generic data. Job-search, quote, and engagement-period fields count as sensitive
  even without names. List the swapped-out identifying signals in the handoff report;
  do not rely on the maintainer to spot leftovers.
- Do not commit one-off review reports or diagnostic snapshots as durable docs.
  Extract the stable rule into `AGENTS.md`, `SKILL.md`, or `references/`, then discard
  the report.

## Issue And PR Maintenance

- Use official GitHub API or CLI for issue and PR work. Read the complete discussion,
  associated PRs, current source, and relevant tests before deciding what to change.
- Before each modification, check related local and live remote commits, branches,
  worktrees, accessible existing agent conversations, and the project inventory.
  Report the deduplication evidence and current owner before starting implementation.
- Validate an existing fix rather than implementing it again. When another conversation
  owns work in progress, leave implementation with that owner and report its verified
  identifier and status. Do not modify another conversation's uncommitted work.
- State access and inventory coverage gaps explicitly. A missing search result is not
  evidence that nobody owns the work; do not bypass reading restrictions.
- Perform development, builds, and tests in the user's local Mac checkout and
  branch. Do not default to creating a new PR, opening a cloud execution environment,
  or manually triggering remote CI. Preserve existing PRs and existing push-triggered
  CI; do not disable or reconfigure them. Pushes may continue under applicable
  specific authorization. Preserve the current branch while branch selection is
  unclear; do not switch or merge into main based on this workflow preference.
- Preserve the current checkout and user changes. Locate the cause before
  targeted tests, and avoid concurrent heavy builds. Never clean real user data
  to test a repair.
- Close a duplicate, verified resolved item, or clearly unrelated report only when the
  evidence and applicable user authorization support closure. Keep unresolved or
  uncertain reports open; an empty queue is not a correctness goal.
- Before implementing any change to a user interface, visual effect, interaction,
  user-facing parameter, or configuration default, present the concrete change to
  the user and obtain explicit confirmation. General repair or push authorization
  does not replace this confirmation. Include the issue, original behavior, proposed
  change, necessity, and alternatives. Pause and isolate any such unapproved work
  already in progress; do not submit or ship it. Report any already pushed changes
  accurately and do not roll them back without authorization. Internal repairs that
  do not change user behavior may continue under their applicable authorization.
- Confirm applicable authorization separately for commits, pushes, merges, and
  releases. Distinguish code fixed, tests passed, committed, released, and user retested.
- Keep reusable project guidance in this repository. Follow the existing rule above
  for one-off reports and diagnostics; do not mix temporary run status, private paths,
  personal information, or conversation identifiers into public maintenance guidance.
- If there are no open issues or PRs, report the verified result without inventing
  code changes or unnecessary repair branches.

## Scoped Rules And Guides

Path-scoped rules inject automatically in Claude Code when matching files are touched;
Codex and Cursor reach them through these routes:

- `.claude/rules/templates-and-render.md` - template tokens and inlined CSS, reference CSS snippets, demo rebuild sweep, slides/Marp/Mermaid rules, resume two-page contract, WeasyPrint/long-doc TOC/PDF `/Author` risks, Critical Line-Break Scan, font fallback chains (`Source Han Serif KR`, CJK-first stacks, `ensure-fonts.sh`), and template/script/font/demo/MCP verification.
- `.claude/rules/site.md` - `site/` public and agent-facing surfaces (`.md` twins, `vercel.json` redirects, preview verification), generic landing-page vs Kami site separation, public copy / JSON-LD / FAQ / AI visibility / diagram count alignment, and site verification.
- `.claude/rules/packaging-and-mirrors.md` - `plugins/kami/` generated mirrors, marketplace manifests, site discovery files (`.well-known/`, `feeds/`, `schemamap.xml`, `kami-skill.md`), runtime install smokes, 6 MB `package-skill.sh` / `git ls-files` archive hard stops, release channel naming, exact-SHA CI / immutable release assets, and packaging verification.

## CI Gotchas

Gotchas for editing `.github/workflows/*.yml` or adding a test with a heavy dependency live in `.github/AGENTS.md`, which loads when working there.

## Evals

`evals/<case>/` holds the end-to-end cases for `claude plugin eval` (command under Commands); the case design, grader rules, and harness quirks live in `evals/AGENTS.md`, which loads when working there. Rules for running the suite:

- Run it after any change to `SKILL.md`, a reference the tier table routes to, a
  template, or a gate an agent relies on, and compare against the previous run on the
  same cases; one run per case is noise, use `--runs 2` or more.
- The harness reads the plugin from `plugins/kami` live. Never run
  `scripts/build_metadata.py` while a suite is running, and regenerate it before a run
  so the suite tests the current skill.

## Verification

`SKILL.md` «5 · Deliver» owns the document side: `build.py --deliver` runs every
document gate (placeholders, math, residue, style, content coverage, render, page
contract, resume balance, fonts, density, orphans, page images) in order and ends
in one verdict. Maintenance-side verification matrices live in the scoped rules above
(`.claude/rules/templates-and-render.md`, `.claude/rules/packaging-and-mirrors.md`,
`.claude/rules/site.md`). After guidance edits, run `python3 scripts/check_guidance_budget.py`
and `python3 scripts/check_guidance_budget.py --self-test`.

## Releasing

`docs/release.md` owns release notes format, the tag and asset flow, and demo
screenshot regeneration commands. Read it when cutting or refreshing a release.
