# Web & Landing Page Design System

Screen-first counterpart to `references/design.md`. Loaded from `SKILL.md` for landing pages, product websites, documentation sites, and screen dashboards. Inherits the shared color roles, warm neutrals, and typography principles in `references/design.md`.

## 11. Landing Page (screen-first)

The landing-page template is the only kami template designed for browser delivery, not PDF. It inherits the full parchment design system but adds interactive and responsive patterns.

### Product site system

- Use `landing-page*.html` for a single ready-to-serve product page. Keep CSS and JS inline so the file can be copied without a build step.
- If the deliverable needs docs, help, releases, changelog, roadmap, legal pages, or more than two locales, treat it as a production product site. Lock these five from the source material before filling any template, asking only where a missing item would change the deliverable:

| # | Lock |
|---|---|
| 1 | **Product category**: the first-viewport category (app, CLI, terminal, utility, skill, template system, or another user-provided label). |
| 2 | **Real assets**: product screenshots, logo, icon, or UI captures mapped to hero, gallery, feature, and social slots. A missing asset stays marked, never replaced with stock imagery. |
| 3 | **Site shape**: a single page, or home plus docs, help, releases, changelog, roadmap, or legal pages. |
| 4 | **Locales**: the exact locale list, canonical paths, and whether a generator with a check mode is needed. |
| 5 | **Truth surfaces**: install path, price, version, support route, FAQ, `llms.txt`, and `llms-full.txt` that must stay synchronized. |

- For a production product site, prefer one structural template, locale string files, and long-content files. The generator must have a check mode that fails on missing keys and generated-output drift.
- Product positioning must be checked against current product surfaces before rewriting. Stale category language is worse than a missing feature detail.
- Locale pages, FAQ, JSON-LD, `llms.txt`, `llms-full.txt`, screenshots, install copy, pricing, version, and support links are one public fact set. Keep the factual claims aligned across them.
- Do not promote project-specific release artifacts, appcast rules, payment providers, or private local paths into the generic template.

### Accent on a product site

A product site keeps Kami's warm neutrals and takes its accent from the product. Ink-blue is Kami's own color and the last fallback, not a requirement.

- **Choose the accent in this order.** (1) The product's own main color: the dominant hue of its app icon, its UI tint, or its existing brand assets. (2) When the product has none, or those sources disagree, ask the user to pick: show each candidate plus ink-blue as a filled button and a text link on parchment, side by side. (3) Only when the user has no preference, keep ink-blue `#1B365D`. Lock the choice before filling the template, like the five locks above.
- **One accent, three tokens.** `--brand` for buttons, links, the version link and active rails; `--brand-light` for hover; `--brand-tint` for selected tabs and other selected fills. `--brand` must reach 4.5:1 against `--parchment` and `--ivory`, and `--ivory` text on a `--brand` fill must reach 4.5:1; darken in lightness steps until both pass (the same rule `scripts/brand_extract.py` applies). `--brand-light` is lighter but still passes 4.5:1 on parchment when it colors text. `--brand-tint` is a solid hex near the parchment, never `rgba()`.
- **Neutrals do not follow the accent.** Surfaces, grays, and rules keep Kami's warm values, so several products from one maker read as one family while each keeps its own color. A cool or saturated product color is fine as the accent; it does not license cool-gray surfaces or a second chromatic color.
- **One name per role.** Sites in one family use Kami's token names for shared roles. When a site needs a different value for a shared role, keep the name, change the value, and record why in the site's design notes. Do not invent synonyms: a `--paper` here and an `--ink` that means body text on one site and link color on another is how copied palettes drift apart unseen.

Each token plays one role, in the order of a 12-step UI scale (background, interactive, border, solid, text):

| Step | Role | Token | Value |
|---|---|---|---|
| 1 | Page background | `--parchment` | `#f5f4ed` (print default; screen product sites may step lighter to `#fbfaf6` while keeping warm undertones) |
| 2 | Raised surface: cards, nav pill, code blocks | `--ivory` | `#faf9f5` (`#fefdfb` over `#fbfaf6` screen ground) |
| 3 | UI element background, inline code | `--inline-code-bg` | `#f0eee6` |
| 4 | Hovered UI background | `--warm-sand` | `#e8e6dc` |
| 5 | Selected UI background | `--brand-tint` | follows the accent |
| 6 | Subtle border and separator | `--border-soft` / `--border` | `#e5e3d8` / `#e8e6dc` |
| 7 | UI border, card edge | `--line` | `#d8d5c8` |
| 8 | Focus ring | `--brand` outline | follows the accent |
| 9 | Solid fill | `--brand` | follows the accent |
| 10 | Hovered solid fill | `--brand-light` | follows the accent |
| 11 | Low-contrast text: captions, meta | `--olive` / `--stone` | 7.5:1 / 4.9:1 on parchment |
| 12 | High-contrast text: headings, body | `--near-black` / `--dark-warm` | 16.7:1 / 9.9:1 on parchment |

`--stone` is the lightest gray allowed for text. Anything lighter is a border or a surface, never copy.

### Product screenshot slots

Use a small slot matrix before filling a landing page or product site. This keeps the default beautiful without adding a new template system:

| Slot | Preferred asset | Fit |
|---|---|---|
| Hero signal | real product surface, terminal state, or app window | 16:10 or 16:9, preserve recognition over full-bleed drama |
| Gallery panel | one shipped workflow or reachable UI state | stable frame, real screenshot first, no unrelated filler |
| Feature panel | focused crop or two-step before/after proof | preserve labels and controls; split dense screenshots |
| Social image | product name + one recognizable surface | 1200x630 crop, repo path or public URL |

Every screenshot path must resolve from the repo or a stable public URL. Never reference `/Users`, `file://`, or sibling checkouts. Missing visuals remain material gaps or omitted panels; they are not replaced with stock atmosphere.

- **Localized UI needs localized captures.** When the product ships a localized UI, each locale page carries captures in that page's language (menu bars, window chrome, gallery states). One shared English screenshot across all locale pages breaks the promise the localized copy just made. Template the image directory per locale so every capture swaps at once, rather than overriding images one by one.
- **Social image bytes must match the declared type.** A PNG renamed `.jpg` ships RGBA bytes against an `image/jpeg` Content-Type and social validators flag or drop it. Encode the og:image as a real baseline JPEG at 1200x630; the re-encode typically also cuts the file to a fraction of the PNG size.

### Layout

- `max-width: 1120px` centered, padding `88px 64px 120px`
- Each section opens with `section-title` and an optional `section-lede`. No numbered label above the title: gallery, features, pricing, and FAQ are not a sequence, and a counter over every heading is template chrome rather than information (one eyebrow on the hero is enough)
- Two responsive breakpoints: `880px` (tablet) and `480px` (phone)
- Section rhythm is a system, not per-gap. Run section spacing as one responsive ladder (e.g. desktop 96/72, tablet 72/54, phone 56/42). When a page reads too airy or too tight, scale the *whole* set by a single factor (about 0.75) across all breakpoints at once; nudging one gap leaves asymmetry, and asymmetry that survives tuning is structural. At the phone breakpoint step gutters down (64px to 16px) and shrink display sizes (hero title, price amount) in the same pass.
- One type ladder per site. Every `font-size` comes from a short declared list (for example 96/64 hero, 32/26 section title, 16 lede, 15 body, 14 secondary, 13 meta, 12 floor, plus the sizes this section names for a component); a component that wants a new value takes the nearest step instead. Monospace may sit half a step off the serif (code at 13.5px beside 15px body, as in «Code Block»), because its x-height differs; that is part of the list, not drift. Vertical margins and row gaps are multiples of 4. One-off values creep in one component at a time and read as noise long before anyone can name them; after editing type, list the distinct sizes in the stylesheet and confirm each is on the ladder.

### Single-line surfaces

Certain copy surfaces must render as one line; a wrap there reads as a defect, not as text flow. The near-wrap state (one word from wrapping) counts as a failure too, because any locale or font fallback pushes it over.

- Single-line at the desktop baseline (1280px): hero tagline, feature subtitles, benefit points, gallery captions, section ledes under ~12 words, footer ethos.
- Single-line at 375px as well: key-fact tokens (price line, platform line, CTA labels, hero chips).
- Check container geometry and forced breaks first, then shorten redundant wording without losing facts or approved meaning. Never shrink the font, force it with `<br>`, or shave padding to buy one word of width.
- Any component whose height depends on its text (carousel captions, rotating taglines) must be verified with the longest shipped locale; a wrap that appears in one locale makes the component jump between slides.
- One wrap found means sweeping every surface in this list across every locale, not fixing the reported spot (the PDF-side counterpart is `python3 scripts/build.py --check-orphans` plus `--check-density`).

### Decorative layers

Start with the plain surface: page background, typography, content, and required
controls. Add a background, particle field, connecting line, texture, or
gradient motion only when it communicates a specific relationship, state, or
brand fact that the plain version cannot. If its job can only be described as
"more polished" or "fills the space," leave it out.

### Mobile density inversion

Below the phone breakpoint, the information diet reverses: images first, words second.

- Feature blocks lead with the image; copy compresses to 1-2 sentences per block.
- FAQ collapses by default (details/summary or equivalent); a phone reader scrolls past 8 open answers and loses the pricing section below them.
- Wrap every hover style in `@media (hover: hover)`. On touch screens a tap must not flash the hover state; a flashing hover color on tap is a shipped bug, not a nicety.

### Eyebrow

- Flex row: `space-between`, left side = product category text + version link, right side = hero-links (lang switch, social icons)
- Version link: brand color, weight 600, clickable to releases page. Slot: `{{VERSION}}`
- `--latin-ui` 12px, weight 500, letter-spacing 0.4px, uppercase, stone color

### Hero

- Title: 96px (EN) / 88px (CN), weight 500, letter-spacing 0
- No entrance effect on the title. The product name should be immediately readable, not revealed through blur or staged motion
- Tagline: 21px (EN) / 20px (CN), olive color, letter-spacing 0.2px (EN) / 0.4px (CN), max-width 820px
- Tokens row: a few small chips as `<span>quality</span>`, 13px stone, `--latin-ui` font
- CTA: pill buttons (border-radius 999px), primary filled + quiet ghost, 15px, 13px 28px padding. Choose which action leads (buy vs download) by the product's conversion model, keeping one filled primary button and one quiet secondary button; the pricing card keeps its single filled buy button.
- Sticky nav pill: on the lighter screen ground (`#fbfaf6`), prefer a borderless pill with a whisper shadow (`0 1px 8px 1px rgba(0, 0, 0, 0.02)`, falling back to `1px solid var(--line)` with no shadow under `prefers-contrast: more`). Keep the pill on solid `--ivory` with no `backdrop-filter`.
- Quality chips, not a facts list. The tokens row should carry product *qualities* (good-looking, lightweight, AI-friendly), not an inventory (license, package manager, OS version). Push every hard fact to the footer or docs where it is referenceable. Pick about three.
- No chip may repeat the tagline. Read tagline and chips together and cut any concept stated twice. If trimming a chip leaves an orphaned separator, the row should collapse to one clean line, not a dangling dot.
- Wrap-safe chip separator. Put the middot on `span:not(:last-child)::after`, never on `::before` of the following item, so a chip that wraps to the next line never carries a leading dot. Use `color-mix(... 58%, transparent)` so the dot stays quieter than the text.
- Line-widow discipline (title + tagline). Use natural wrapping by default. Inspect container width and forced breaks before trimming redundant copy; preserve facts and approved meaning. Do not add a `max-width` cap merely to move a widow, or enable `balance` / `pretty` on body or tagline text by default. Deliberate headline balancing requires rendered verification. Leave inherently-two-line notes alone.

### Supported-tools row

A product that works with a set of named tools (agents, editors, browsers, services) lists them as a row of name pills under the section lede. On desktop the pills sit on one line; on a phone, where they would wrap into a ragged block, the line runs by slowly with both ends faded and stands still under `prefers-reduced-motion`. A wrapped grid and a two-column list both read as a spec sheet rather than a promise.

### Gallery

- Grid: `minmax(0, 1fr) auto`, frame spans full width, caption and tabs on row 2
- On desktop that row holds the caption on the left and the tabs on the right in every locale; when a translation would wrap the tabs onto a second line, shorten that locale's tab labels and caption rather than stacking them
- Frame: dark background `--shot-bg: #141318`, rounded 8px, 1px border
- Screenshots are final product surfaces first. Use real app/site captures over mockups; if the asset is missing, record a material gap or omit that panel rather than substituting unrelated imagery.
- Transition: direction-aware slide + scale(0.985), 620-880ms cubic-bezier(0.22, 1, 0.36, 1)
- Auto-rotate: 4500ms interval, pauses on hover/focus, respects prefers-reduced-motion
- Empty gallery: script exits cleanly; single-image gallery initializes caption/tab state without starting auto-rotate
- Tabs: pill buttons 12px `--latin-ui`, active state uses brand-tint background
- Click navigation: left half = previous, right half = next
- Caption `.line`: upright serif, 14px olive. Short captions explaining each screenshot or adding useful context
- Rapid switching keeps caption and tab state synchronized with the visible frame; test by clicking faster than the transition duration, not just once per panel

### Links

- One link behavior across the whole site: brand color, no underline, hover lightens. Do not add per-component underline or color exceptions; two special cases drift into five and the reader loses the "brand color means clickable" contract.
- That contract cuts both ways: brand color on non-links (FAQ questions, section titles) reads as clickable and misleads. Non-link headings stay near-black.

### Buttons

Two variants only:

| Variant | Background | Border | Text | Hover |
|---|---|---|---|---|
| `.btn-primary` | `--brand` | `--brand` | `--ivory` | `--brand-light`, translateY(-1px) |
| `.btn-ghost` | `--ivory` | `--line` | `--near-black` | `--warm-sand` bg, translateY(-1px) |

Both: pill shape (999px radius), 15px `--latin-ui`, weight 500, line-height 1.55, 1px border, 13px 28px padding, min-width 158px. A brand-outlined ghost beside a brand-filled primary reads as a second offer, and weight 600 sets Latin in Bold beside CJK that stays at its one semibold, so neither returns.

Labels are verb plus object: `Buy {{PRODUCT}}` (no price), `Download for Mac`; a compact nav pill keeps the verb alone. Avoid urgency forms such as "Buy now".

Mobile resting state: the two hero buttons sit in one row starting at the hero text edge, each as wide as its label (`flex: 0 0 auto`), 42px tall with 22px sides, at least 128px wide and 12px apart, sides dropping to 14px under 375px, and the second wraps to its own row only when a long label does not fit; the quiet button's hairline mixes 60% `--line` into ivory, since 1px of `--line` is three device pixels on a phone and read heavy (mole.fit, 2026-10-30, from rendered candidates: 44 read tall, label-width pills read narrow, 128 pairs Chinese labels evenly). Stretching them to share the row (`flex: 1 1 auto`) left a wide empty band around a short label such as `下载 Mac 版`, and the desktop 51px read tall in a phone hero (maintainer 2026-10-23, after comparing stretched, natural width and a 132px minimum at 375px). Never force equal halves (`flex: 1 1 0`): a German "Für Windows herunterladen" overflowed its half at 375px. Do not center the pair (reads as floating). Verify at 320px and 375px in the longest language with no overflow.

### Pricing

Content rules in `references/writing.md` «Pricing rules»: benefits lead, the price states itself once, the CTA never carries the number.

- Benefits list `.price-benefits`: 4-6 items, serif 16px dark-warm, one line each at desktop width, plain borderless list (no bullets, no card frame)
- Amount: 30px serif, one factual line (`$N · One-time purchase` shape), `lining-nums tabular-nums`; never display-size the price. Emphasis comes from the centered block and whitespace, not font size
- The card stays quiet: no border box, shadow, or gradient. The page background and spacing provide the frame
- CTA button label is the action (`Buy {{PRODUCT}}`), without the price
- Comparison: 18px, use `<s>` for competitor prices (stone color, 1px underline)
- Highlight: `.hl` class for brand-colored emphasis
- Terms: 13.5px olive, centered, max-width 640px, line-height 1.5

### Manifesto

- Brand philosophy paragraph: 20px, weight 400, line-height 1.55, letter-spacing 0.05em
- `<em>` renders in brand color with `font-style: normal` (brand emphasis, not typographic italic)

### Code Block

- `pre.code`: ivory background, 1px border, 6px radius, 18px 22px padding
- Font: `--mono` 13.5px, tabular-nums, line-height 1.55; reduce to 11.5px at the phone breakpoint (480px) so wide lines stay legible without horizontal scroll. `code { min-width: max-content }` lets long lines scroll instead of wrapping.
- Inline `code` is an annotation, not a focal tag: `--inline-code-bg` background, dark-warm text, no border, 2px radius, minimal horizontal padding, `0.9em`.

Screen code blocks may use a dark surface (`--shot-bg: #141318`, the same frame as the gallery) instead of ivory. Highlight at build time with zero runtime JS: a script bakes static `<span class>` markup (e.g. Pygments) and is idempotent, so re-running it after any doc edit refreshes the output; merge adjacent same-class spans so the markup stays small. Plain code stays the source of truth; the spans are generated, never hand-authored. Keep the token palette restrained on the dark surface:

| Token | Hex | Role |
|---|---|---|
| Comment | `#79756a` | faint, italic |
| Keyword | `#84aad6` | soft blue |
| String | `#8cbb91` | muted green |
| Number | `#cbab86` | sand |
| Function/Class | `#d6c78c` | sand-gold |
| Builtin/Constant | `#b59ccd` | muted violet |

Blocks without `class="language-*"` stay monochrome.

### Metrics

- Flex row with 32px gap, each metric is value (36px serif 500) + label (13px `--latin-ui` stone)
- `font-variant-numeric: tabular-nums` on values

### Cards (site-wide contract)

Like «Links» and «Buttons», cards are a vocabulary, not a per-section choice.

- One border treatment across every card on the site (same token, same width). Before styling a new card component, grep the page for existing card borders and reuse them; "this section's cards look different" is the most-reported drift.
- Ordinary cards stay flat on hover. If the whole card is a link, use the existing link color and a visible focus outline; do not simulate importance with shadow or lift.
- Re-verify foreground/background contrast in the hover state, not just the resting state. A hover that recolors the background can land text on a same-color background (this has shipped); any hover that changes either color must be checked with both.

### Demo Card Grid

- `auto-fill, minmax(240px, 1fr)` grid, 18px gap
- Cards: ivory bg, 1px border, 8px radius, no shadow or lift on hover
- Image fills top, title 15px weight 500 + desc 12px olive below

### Content card lists (article / blog indexes)

For card grids whose content is written text (article listings, changelog indexes), length is controlled twice: at write time and at render time.

- Title: `-webkit-line-clamp: 2` with ellipsis as the hard stop, but write titles to fit one line; a two-line title is tolerated, not targeted. Titles carry no parenthetical asides (move them into the summary) and use a tighter line-height than body text (1.2-1.3).
- Summary: `-webkit-line-clamp: 4` with ellipsis. Never let overflow push card heights apart; the clamp keeps the grid rhythm even when content varies.
- Clamp plus ellipsis is the only truncation gesture: no fading text, no "read more" inline links inside the clamped block.

### Features

- Two-column grid: 200px name + 1fr description, 36px gap. Separate ordinary feature rows and release-note entries with whitespace first (using `border-top: 1px solid transparent` when preserving anchor offsets) rather than drawing a hairline between every row; keep hairlines only for tabular alignment or structural boundaries.
- Feature name: 22px brand, weight 500
- Optional subtitle: `<small>` below name, 13px olive, upright. One short line adding useful context to the feature name
- Description: 15px dark-warm, line-height 1.55
- Tables stay editorial: no framed box, no tinted header bar, no vertical rules, no empty right gap. Content-sized columns, hairline row rules, a muted `--latin-ui` uppercase header. On phone, `display: block; overflow-x: auto` rather than cramming columns, and set `min-width: 5em` on the first column (`:is(th, td):first-child`) of CJK comparison tables so Chinese labels never collapse to one character per line. A framed, tinted table adds weight without adding information.

### Feature rows (a visual beside the copy)

The `.features` list above is the shipped default. A feature *row* (a visual on one side, the points on the other, repeated down the section) is a different component and no template ships it. It is also where a feature section most often goes wrong, because the instinct that produces it ("alternate the sides so it does not look like a product list") is the same thing that breaks it.

- **Compute the slack before building the row.** `slack = content width - (visual + gutter + the copy's natural width)`. The copy almost never fills a `1fr` track, so that number is positive on every row. Sizing the two tracks independently (a fixed visual track against a `1fr` copy track) does not remove it; it only decides which side it lands on.
- **Slack belongs on the outer trim, never in the gutter.** At the page edge it reads as a margin and disappears. Between the copy and the visual it reads as a hole, and it leaves the copy nearer the page edge than the thing it describes, which breaks the one association the row exists to make.
- **Mirror a text mass, never a short list.** A paragraph block has edges that read as a shape, so flipping which side it sits on costs nothing; that is why magazine spreads mirror. Four one-line points are not a mass. Their left edges are the only structure holding them together, and alternating rows move that edge every other row. Left edges are the strongest alignment cue on a page. Do not spend them on rhythm.
- **Three rescues that do not work.** Recorded so they are not retried. Pinning a fixed measure to the gutter: the slack turns into an unexplained indent on the mirrored rows. Right-aligning the mirrored copy so the bullet dots move to the right: flush against the visual, but the dots read as a mistake. Centering every seam on one shared axis: the visual leaves the page edge, the section loses its only anchor, and a third left edge appears.
- **Run every row the same way.** One visual edge flush with the section's left margin, one copy left edge, slack always at the outer trim. Nothing jumps, and the row that already read as fine is the row you keep.
- **Buy variety with weight, not with alternation.** A-B-A-B is still a pattern, and it produces a zigzagging list rather than editorial rhythm. Rhythm comes from unequal weight: a lead row with a larger visual or an opening sentence above its points, supporting rows with fewer and shorter points. If every row carries the same structure and near-identical copy length, no layout move will make the section feel unlike a list. The fix is in the content.
- **Measure the copy in every locale before capping the column.** The longest point's natural width swings hard by language (a CJK line can run 30% past its English source), and a system-font stack widens it again wherever the primary face is missing and a broader fallback takes over. No measure prevents wrapping everywhere, so do not chase one: pick the measure the layout needs, let long locales wrap, and follow «Cross-lang typography hardening».

### FAQ

- Wrap each dt/dd pair in `<div class="faq-pair">` for spacing (24px margin-bottom)
- `<dt>` question: 16px, weight 500, no top margin
- `<dd>` answer: 14px olive
- Code spans: mono 12px, `--inline-code-bg` background, dark-warm text, no border, 2px radius
- Tail paragraph: `.faq-tail` after `</dl>`, 13px stone, links to help page. Closes the FAQ without another section

### Testimonial wall (only with real quotes)

No template ships this section; build it only from real, attributed quotes (name, handle or source). When the quotes flow in masonry columns with a collapsed default state:

- Clip the collapsed wall to the SHORTEST column so the fold is one flat line under the fade. Columns fill until each passes the collapse height and overshoot unevenly; clipped to the tallest, the expand control hangs off one column with dead space beside the others.
- One expand control ("Show all") below the fade; the expanded state removes the clip entirely. Expansion reveals everything at once (no pagination, no second click) and keeps the scroll position anchored at the control; jumping the viewport to the bottom of the expanded wall disorients the reader.
- Collapsed height is a conversion decision: roughly 9-12 quotes, and never so tall that the pricing section drops out of comfortable reach. Which quotes may appear collapsed is a content rule; see `references/writing.md` «Social proof rules».
- An external "more quotes" link (search results, social feed) renders as a card in the wall's own visual language, placed last, one line of copy; a styled button or foreign embed after the wall reads as an ad.

### Footer

- Two-column flex: brand mark (icon + name + tagline) left, colophon (links + ethos) right
- Mark icon: 56px rounded 8px
- Links: middot separators live on `a:not(:last-child)::after`; anchors stay inline-block so wrapping never leaves a leading separator. Do not join the row with `&nbsp;`
- Ethos: closing upright serif line, olive color, max-width 360px. Its place at the end of the footer marks it as a personal sign-off
- Tech credit, once. If the product builds on an upstream project or framework, credit it exactly once as a quiet footer line, never as a repeated selling point and never in the hero tagline. Grep the whole site for the upstream name and collapse it to this single instance; rewrite the hero around the product's own positioning. Hard facts that are not the credit (license, version) belong here too.
- Collapses to single column below 880px

### Cross-lang typography hardening

- **Numeric alignment across CJK and Latin runs.** Use `font-variant-numeric: lining-nums tabular-nums` on every node that displays numbers (prices, metrics, version strings, tabular data). Lining keeps digit height uniform; tabular keeps digit width uniform. Without lining-nums, oldstyle fonts drop descenders on 3, 4, 5, 7, 9 and break vertical rhythm.
- **Font order on Chinese pages depends on where the text renders.** In a PDF and in inline SVG, CJK families lead and Latin faces trail: `--serif: "TsangerJinKai02", "Source Han Serif SC", ..., Georgia, serif;`, because a leading Latin serif there sends each ideograph to fallback separately and splits words across two faces (`production.md` pitfall 4.1). On a website that self-hosts its CJK subset with a CJK-only `unicode-range`, the subset leads and Charter follows: `--serif: "Site Serif SC", Charter, Georgia, "Songti SC", serif;`. The browser walks the list per character and the range keeps every Latin letter and digit out of the subset, so they still reach Charter; leading with Charter instead hands it the curly quotes and the ellipsis below, which it draws as narrow Latin marks. A system CJK face (Songti) stays after Charter, since it has no range and would take the Latin. A face whose Latin is designed to match its Han (TsangerJinKai02) may still lead on purpose. Mixed runs like "Mac/22/$19" align through the `lining-nums tabular-nums` rule above, not through font order.
- **Ship the Chinese serif on a website.** iOS has no Chinese serif at all (PingFang, a sans, is its only Han face), so a stack of system names such as `"Songti SC"` sets Charter Latin beside sans Han in one sentence on every iPhone. Self-host a subset of the CJK face the stack leads with: for commercial Simplified Chinese sites, prefer Clear Han Serif SC (OFL, holds thin strokes at 15-17px) for reading body paired with Source Han Serif SemiBold for titles. Limit `unicode-range` to CJK, full-width punctuation, `“”` and `…` (U+201C-201D, U+2026) so Latin pages never download it; keep `font-display: block` (with `fetchpriority="high"` preload and immutable hashed URLs) when preventing fallback flash matters more than early unstyled paint, or calibrate fallback metrics (`size-adjust`, `ascent-override`, `descent-override`) on `@font-face` when using `swap` to minimize layout shift (CLS). Keep the `halt` feature in the subset (`--layout-features=kern,liga,halt`) so Chromium can compress adjacent punctuation such as `”。`. Never put PingFang in a `--serif` stack; it is the bug, not a fallback.
- **Prevent a single CJK glyph on an English page from downloading a CJK webfont.** A language-switcher label like `中` or `简体中文` inside an English page will trigger the whole CJK font subset if it inherits the serif webfont stack. Assign system fonts (or an SVG icon) to the switcher control.
- **CJK-Latin spacing on modern web.** Enable `text-autospace: normal` on prose containers for automatic quarter-em CJK/Latin breathing room in modern browsers (Chrome 140+, Safari 18.4+, Firefox 145+) without polluting copied text with manual spaces.
- **CJK leading and tracking on screen.** Three leading tiers: long prose 1.8, list items and answers 1.75, lead lines and meta 1.6, folding to 1.7 at phone width. Headings set at 0 tracking: the negative Latin tracking a display heading takes pulls full-em glyphs into each other. A Chinese date spaces its numbers from the Han (`2026 年 7 月 20 日`) when the prose does; Japanese sets it solid.
- **Line endings and selective wrapping.** Keep CJK body paragraphs filling their full column: never set `text-wrap: pretty`, `line-break: strict`, `word-break: keep-all` on Chinese or Japanese prose, or generator glue binding the last characters, a chip with its punctuation, or a clause (each wraps lines early on phones; Korean keeps `word-break: keep-all` because words are space-separated). Selective wrapping is permitted only where verified across breakpoints: `text-wrap-style: balance` on article/documentation headings (`h1`/`h2`/`h3`) and verified English hero taglines, and `text-wrap-style: pretty` strictly on English plain-text paragraphs (`html:lang(en)` `:not(:has(br, img, video))`). Keep numbers bound to their units (`128 GB`, `9 min`) so narrow phones never split measurements. Set `hanging-punctuation: allow-end` on Chinese and Japanese pages so trailing commas and periods hang cleanly in WebKit. Keep inline chips `display: inline` with `white-space: nowrap`, never `inline-block`, or Chromium can start the next line with `，`. A one-character last line is accepted; shorten the copy when it matters rather than gluing it. Audit in WebKit as well as Chromium: count non-last lines ending more than `1.2em` short of the edge and line-start punctuation across `320` to `1600px`.
- **Optical vertical centering in pills and tabs.** On Android WebView, standard padding leaves text visibly high inside pills and text-only buttons. Wrap trimming in `@supports (text-box: trim-both cap alphabetic)` with `text-box: trim-both cap alphabetic` on block/inline-block text pills (leaving flex icon+label buttons untrimmed), and verify on real devices rather than desktop emulation alone.
- **Korean has no serif on iOS.** iOS ships Apple SD Gothic Neo and no Myeongjo (AppleMyungjo is macOS only), so a Myeongjo stack falls to Gothic Hangul on every iPhone, and with a Latin serif ahead of it one line mixes Charter and Gothic. Unless the site ships a Hangul serif subset (2,350+ syllables, several times a Chinese one), set Korean in the system sans and keep only the wordmark in the Latin serif. Japanese has Hiragino Mincho on both macOS and iOS.
- **TsangerJinKai02 is for non-commercial sites only.** Its free license covers personal use; commercial use needs a license from tsanger.cn. The landing templates lead the Chinese stack with it, so for a paid product or its website, replace it with Source Han Serif (OFL) before shipping, both in the stack and in the subset. A free, open-source product may keep it.
- **Keep the subset in step with the copy.** A character missing from the subset silently falls back to the system sans. Build the subset from every rendered string, including attribute text that script paints into the DOM (`data-*`, `alt`, `aria-label`, `placeholder`), and keep a check mode that fails when a page uses a character the font file lacks: `pyftsubset Source.otf --text-file=chars.txt --flavor=woff2 --output-file=serif-sc-regular.woff2`.
- **`lining-nums` does nothing on Georgia.** Windows has no Charter, so Latin falls to Georgia, whose figures are old-style and which has no `lnum` feature. When digit height matters (prices, versions, numbers beside Han), put a digits-only face first in the stack: `@font-face { font-family: "Site Digits"; src: local("Charter"), local("Palatino Linotype"), local("Cambria"); unicode-range: U+0030-0039; }`.
- **No `&nbsp;` between words in Charter.** It renders about twice the width of an ordinary space. Use ordinary spaces and let the line wrap.
- **Avoid scaling the currency glyph with super.** Do not write `.price-currency { font-size: 0.5em; vertical-align: super }`. That makes `$` read like a superscript. Use `font-size: 0.54em; position: relative; top: -0.27em;` so the symbol sits optically centered beside the price digits (keep the price figure in title ink so the accent stays on the buy button).
- **Language menu items need vertical room for descenders.** When `<a>` inside `.lang-menu` has `line-height: 1`, the descender of 'g' / 'y' / 'p' is clipped. Use `min-height: 32px; padding: 6px 10px; line-height: 1.35;`. Add an invisible `::before` bridge between trigger and menu so the cursor can cross the gap without dismissing the menu.

> The main landing-page template ships a pricing section but no language switcher; the `{{HERO_LINKS}}` slot is where one would go. Kami's own `styles.css` ships a tested `.lang-switch` + `.lang-menu` implementation (hover bridge, descender padding, focus-within fallback); grep for `.lang-switch`. Copy it when you add multi-locale links to a landing page.

### Multilingual SEO scaffolding

- **hreflang link block in `<head>`.** One `<link rel="alternate" hreflang>` per shipped locale plus one `hreflang="x-default"`. Drop locales that have no actual page. Add `<link rel="alternate" type="text/plain" href="/llms.txt">` so AI assistants find the summary file.
- **og:locale + og:locale:alternate.** Self-reference the current page locale on `og:locale`, list the others on `og:locale:alternate`. Social previews on Facebook, LinkedIn, Telegram use this to pick the right thumbnail.
- **Canonical points at the per-locale URL.** Each locale should have a canonical that matches its own URL, not a single canonical pointing to `/`.

### Companion assets

The landing-page template alone is one HTML file. To deploy a production multilingual site you ship five companion files in the same folder; each is provided as `.example` and you remove the suffix before deploying:

- `landing-page-vercel.json.example`: path-based rewrites for `/zh`, `/tw`, `/ja`, `/ko`, host-canonical redirect, security headers, immutable cache for static assets.
- `landing-page-sitemap.xml.example`: one `<url>` per locale with `<xhtml:link>` cross-references; mirrors the hreflang block in `<head>`.
- `landing-page-robots.txt.example`: AI crawler allowlist (GPTBot, ClaudeBot, PerplexityBot, Applebot, OAI-SearchBot, Claude-SearchBot).
- `landing-page-llms.txt.example`: short brand summary; positioning, one-line competitor contrast, pricing, key links.
- `landing-page-llms-full.txt.example`: long-form companion AI assistants pull for accurate feature-level answers. Has Overview, Pricing, Features, Comparison, FAQ.

The optional Accept-Language redirect at the end of `landing-page-en.html` is commented out by default. Uncomment only after confirming `/zh/`, `/tw/`, `/ja/`, `/ko/` actually resolve on the host.

When a site uses generated locale pages, add a local drift check next to the generator. It should compare generated HTML to committed output, report missing placeholders by key, and fail before package or release work continues.

### Documentation site

When the product site grows docs, help, or guide pages (see «Product site system»), they need a layout the single landing page does not provide. All of this is screen-only.

- Two-column shell: a sticky sidebar nav plus a prose column. Sidebar around 178px, `position: sticky; top: 84px; max-height: calc(100svh - 108px); overflow: auto`. Constrain the prose column to a reading measure (about 720px) even though the page frame is wider; long doc lines hurt readability.
- Sidebar active state is a rail, not a fill. `border-left: 2px solid transparent` that fills brand on `[aria-current="page"]`, with brand text. No full-width dark underline or background block; that reads as a heavy dark bar against the warm paper.
- Multi-page topic structure: one file per topic, grouped under sidebar sections. Mark the current page with `aria-current="page"` so the rail and screen readers agree.
- On-this-page TOC: a thin in-flow list under a hairline top border, with a `--latin-ui` uppercase 11px "On this page" heading and depth-3 entries indented about 12px. Hide it entirely below the tablet breakpoint; it is an aid, not content.
- Prev/next pager: quiet borderless text links, not bordered cards. A 2-column grid with one thin top divider; each link is a `--latin-ui` uppercase "Previous"/"Next" eyebrow over a brand serif title, `border: 0; background: none`. The next link aligns right (resets left on phone). Press feedback via `:active { opacity: 0.6 }`. A bordered card here reads heavy on mobile.
- Mobile (tablet breakpoint): the sidebar un-sticks (`position: static`) and collapses to a horizontal scroll strip (`display: flex; overflow-x: auto; scrollbar-width: none`) with the active rail moved to `border-bottom`; the TOC is hidden. Reuse the landing page's existing breakpoints; do not invent a new ladder.
- Acceptance: at 1280px the prose column holds the ~720px measure; at 375px the sidebar reads as a horizontal strip with the active rail on `border-bottom` and zero page overflow; `aria-current` and the visual rail always agree.

### Dashboards (screen, no template)

Data dashboards built in the Kami idiom (analytics boards, sales views, status pages) inherit the full design system plus these information rules. No template ships; build from the landing-page shell.

- **One currency, one unit system.** Mixed currencies get converted to a single display currency before anything renders; a board that shows three currencies side by side cannot be scanned. Same for units (GB vs MB, days vs hours).
- **Zero rows disappear.** Regions, SKUs, or days with a zero value are hidden or aggregated into "other", not rendered as rows of zeros. Empty rows are noise wearing a grid.
- **One meaningful default time range.** Since-launch or last-30-days, chosen once; every selector option must answer a question the owner actually asks. Cut options rather than adding them.
- **Implementation detail stays out of the surface.** Sync mechanisms, API states, internal field names, and refresh plumbing belong in logs, not on the board. The reader is deciding, not debugging.
- **Every chart answers one question.** Where is growth, which region buys, what broke: if a chart only restates a number that is already on screen as a stat, delete the chart (screen twin of `references/anti-patterns.md` #18).
- Numbers on the board follow the reconciliation rule: totals must be checked against one authoritative source before shipping, with the basis noted.

### Post-purchase thank-you page (`/purchase`)

When a product site hosts a checkout return or license-key page, keep it quiet, private, and device-aware:

- **One primary action per device**: on the matching desktop OS, show the single next step (activate if installed, or download if not). On a phone or a different OS, never tell the buyer to press desktop shortcuts; state which OS the license is for and where to open the site on that machine.
- **Key on first paint**: display the license key prominently in monospace so it fits within two lines on a 375px phone without overflow, followed by a brief line noting the key is also emailed and welcoming direct contact for help. Omit obvious boilerplate (such as repeating the current site's domain name or telling buyers to download an app they already know they need).
- **Privacy and security**: load zero third-party scripts, analytics, or external fonts on the page; strip sensitive URL query parameters via `history.replaceState` before rendering; serve with `Cache-Control: no-store`, `Referrer-Policy: no-referrer`, and `X-Robots-Tag: noindex`.

### Responsive screenshot verification

Before declaring any screen change done, screenshot the real rendered surface; a type check or CSS-balance read is not enough. Several regressions (early wraps, orphaned separator dots, table overflow, missed pages) are invisible in source and only show in the render.

- Capture at phone (375px, plus 320px for CTAs), desktop (1280px), both sides of each actual breakpoint, and an intermediate tablet width, in every shipped locale. These are verification samples, not instructions to add layout branches.
- Measure each text block's last-line width against its widest line; a ratio below about 13% is a review candidate, not a defect verdict. Inspect the rendered context, including nested `<code>` and intentional short lines, before changing anything. Preserve natural, meaningful text rather than rewriting it to force the candidate count to zero.
- Confirm CTAs reach their natural-width left-aligned resting state with no overflow, code is legible at the reduced mobile font, the gallery and any multi-column grids collapse to a single column, and total page overflow is zero.
- Scan each screenshot for sparse blocks: a low-information region taller than about a quarter viewport, an empty grid slot, or a single item rattling in a multi-column row. Fix by tightening, merging, rewriting, or removing the weak block. Add content only when required evidence is genuinely missing, never to fill space.
- Check every «Single-line surfaces» entry at its required widths; key-fact tokens (price, platform, CTA) must hold one line at 375px.
- Long pages do not fit one viewport; use a capture helper that can scroll to a specific element (first code block, pager) before shooting.
- Serve fresh bytes: browsers cache stylesheets and restore scroll positions, so a plain reload can screenshot the OLD css at the OLD scroll point and pass a broken change. Verify through a cache-busted URL (or a fresh-named temp copy of the page) and confirm the viewport actually shows the section under review before trusting the capture.

