# Slides & Social Cards Design System

Surface-specific counterpart to `references/design.md`. Loaded from `SKILL.md` for slide decks (WeasyPrint HTML-to-PDF, PPTX, Marp) and 3:4 social cards. Inherits the shared palette, serif discipline, and subtractive defaults from `references/design.md`.

## 8. Deck Recipe

Slides in kami use WeasyPrint HTML to PDF as the primary rendering path. The pptx path (`slides.py`) is available as a fallback when the user explicitly requires an editable PPTX file.

### Architecture

**Why WeasyPrint over python-pptx:** pptx output passed through LibreOffice loses CJK font weight, tracking, and glyph spacing. WeasyPrint embeds fonts exactly, giving pixel-level CSS control.

Use `assets/templates/slides-weasy.html` (CN) or `assets/templates/slides-weasy-en.html` (EN) as the starting point.

### Page size

Default `280mm 158mm`. Change in `@page` and `.slide` together.

| Size | `@page` | Use when |
|---|---|---|
| Compact (default) | `280mm 158mm` | Standard density, fits most content |
| Standard | `297mm 167mm` | Slightly more room per slide |
| Wide | `338mm 190mm` | Heavy content, many data points |

### Typography

Global parameters for the slide body:

```css
body {
  font-size: 13pt;
  line-height: 1.55;
  letter-spacing: 0.3pt;   /* CJK: critical for breathing room */
}
```

Heading scale (a 280mm slide is read from across a room, so body type sits near 13pt, matching the approved `demo-agent-slides` scale, not the 9-11pt of a printed page):

| Element | Size | Weight | Notes |
|---|---|---|---|
| `h2` | 32pt | 500 | Page title; `margin-bottom: var(--rhythm-module)` (16pt) |
| `h3` | 18pt | 500 | Section heading; `color: var(--brand)` |
| `.eyebrow` | 10pt | 400 | Mono, `letter-spacing: 2pt`, `color: var(--stone)` |
| `.lead` | 16pt | 400 | Below `h2`; `color: var(--olive)` |

Content element scale:

| Class | Size | Notes |
|---|---|---|
| `.mt` | 19pt | Module title, used with `.ml` |
| `.ml` | 28pt | Large letter prefix in `var(--brand)`, paired with `.mt` |
| `.ms` | 9pt mono | Module sub-label; `border-bottom` separator |
| `.mb` | 13pt | Module body description |
| `.mi` | 13pt | Module line item; `padding: 8pt 0` |
| `.mc` | 11pt | Delivery rhythm or cadence note; `border-top` |
| `.co` | 14pt bold | Bottom callout; `position: absolute; bottom: 22mm`, clear of the 10mm footer line |

### Layout patterns

**Two-column (`.c2`)**: CSS Grid, `grid-template-columns: 1fr 1fr; gap: 22pt`. Use for side-by-side modules with independent heights.

**2×2 aligned (`.t2x2`)**: HTML `<table>`, not CSS Grid. Grid does not guarantee row alignment across cells; table rows share height naturally.

```html
<table class="t2x2">
  <tr>
    <td> <!-- top-left --> </td>
    <td> <!-- top-right --> </td>
  </tr>
  <tr>
    <td> <!-- bottom-left --> </td>
    <td> <!-- bottom-right --> </td>
  </tr>
</table>
```

**Pinned callout (`.co`)**: `position: absolute; bottom: 12mm; left: 20mm; right: 20mm`. The whitespace above it is intentional, not empty.

### Table styles

```css
table.data td {
  padding: 8pt;
  border-bottom: 0.25pt solid var(--border);
  font-size: 11pt;
}
table.data td:first-child {
  font-weight: 500;
  color: var(--dark-warm);   /* hierarchy without a second table color */
}
```

### SVG constraints

- `viewBox` width fixed at `920`; adjust height to content
- `max-height: 105mm` on `svg` element to prevent overflow
- WeasyPrint does not support `fill="url(#gradient)"` or CSS Grid inside SVG
- Draw arrowheads as explicit `<path>` elements; `marker-end` with `orient="auto"` does not rotate in WeasyPrint

### Content rules

| Rule | Detail |
|---|---|
| No section divider slides | Use `.eyebrow` for section numbering instead; saves one slide per section |
| No CJK parentheses | Replace `（...）` with `·` or `,` |
| Ghost deck test | Read only slide titles in order. They must tell the argument; disconnected titles mean the structure is not ready |
| One evidence shape | Each slide has one primary proof form: chart, table, screenshot, code, quote, or conclusion. Split mixed evidence |
| One line per bullet | Trim until each item fits on one line; never let it wrap |
| Empty space ≥50% | Draft defect. Order: merge with a neighbor > remove the slide and fold its useful point into another slide > convert existing evidence only when another form is clearer. Never add a callout, chart, or image just to occupy space. |
| Empty space 25-50% | Acceptable when one complete assertion and its proof genuinely need the room. Otherwise merge or tighten the slide; do not add supporting matter solely for density. |
| Cover | No horizontal rule; title centered `44pt`; subtitle on one line; bottom meta centered |

Image-heavy decks carry two acceptance bars: the visual brief (crop notes, prompt fragments, generation instructions) is internal working material and never appears in slide titles, body copy, or captions; and the deck uses the existing `.c2`, `table.t2x2`, `.co`, data table, and inline figure patterns unless the source material clearly needs something else. How you plan toward that (slot map, outline, or otherwise) is your call; whatever you sketch is a rhythm check, not a locked layout registry.

If the user provides a real PPTX or brand template and explicitly asks to preserve it, do a template inventory before content editing: thumbnail the source deck, identify reusable layout families, then map each section to an existing layout. Do not do this for the default WeasyPrint or Marp paths; Kami templates are already the inventory.

### Troubleshooting

| Symptom | Fix |
|---|---|
| Content overflows to next page | Add `max-height` or trim content |
| 2×2 columns misaligned | Switch from CSS Grid to `table.t2x2` |
| Large blank at slide bottom | First check item count (target 3-5 items per slide). Merge or remove a weak slide before changing layout. Only reduce page size when the entire deck is uniformly sparse. |
| CJK text looks tight | Add `letter-spacing: 0.3pt` |

### Core principles

1. `letter-spacing` matters more than `font-size` for CJK density
2. No white card panels on parchment; use spacing first, then one neutral hairline only when a boundary must be explicit

### Marp variant

Marp is an optional third path, alongside WeasyPrint HTML and python-pptx. Use it only when the user explicitly asks for Marp, "markdown slides", or a deck that lives in a `.md` file. The repo does not bundle `marp-cli`; rendering happens with the user's local install.

Files:

| Asset | Path |
|---|---|
| CJK theme CSS (CN, JP/KO best-effort) | `assets/templates/marp/slides-marp.css` |
| EN theme CSS | `assets/templates/marp/slides-marp-en.css` |
| CJK sample deck | `assets/templates/marp/slides-marp.md` |
| EN sample deck | `assets/templates/marp/slides-marp-en.md` |

Shared with WeasyPrint slides: every design token (`--parchment`, `--brand`, `--serif`, `--mono`), the Kami class scale (`.eyebrow`, `.lead`, `.mt`, `.ml`, `.mb`, `.mc`, `.co`, `.c2`, `table.t2x2`, `table.data`, `section.cover`), and the 280×158mm page size. The Marp theme is a port, not a redesign.

Marp-specific additions on top of that port: the theme styles bare `<p>`, `<ul>`, `<ol>`, `<li>` so that plain Markdown body content picks up Kami rhythm without explicit class attributes. These rules do not exist in `slides-weasy.html` because the WeasyPrint deck never has unclassed Markdown. They are required here because Marpit's defaults would otherwise leak through.

`.co` is pinned at `bottom: 18mm` in the Marp theme, not `12mm` like in `slides-weasy.html`. Reason: the WeasyPrint deck's footer is two narrow corner labels (`.page-num` right, `.footer-mark` left) that never sit under a centered `.co`. Marp's built-in footer spans the full width at `bottom: 10mm`, so `.co` needs a wider vertical buffer to avoid stacking on top of it.

Brand color and logo follow the same `brand-profile.md` Layer C rules: edit `--brand` in the theme CSS; insert a logo with `<img src="../../images/logo.svg" width="80">` on the cover slide. The output-path caveat in `production.md` Part 2.5 applies to logo URLs the same way it applies to fonts.

Marp-specific syntax to know:

| Need | Marp syntax |
|---|---|
| Page break | One blank line, then `---`, then one blank line |
| Per-slide class (e.g. cover) | `<!-- _class: cover -->` at the top of the section |
| Per-slide pagination off | `<!-- _paginate: false -->` (use it on the cover and the closing slide) |
| Per-slide footer override | `<!-- _footer: "..." -->` |
| Global header / footer / pagination | Set in the deck's YAML front-matter (`paginate: true`, `footer: "Project"`) |
| Background image | `![bg]\(path.jpg\)` |

Constraints that bite if you arrive from the WeasyPrint slides:

- The page unit is `section`, not `.slide`. CSS that targets `.slide` will not match. The theme already declares `section { width: 280mm; height: 158mm; position: relative; }`, so the theme's `.co { position: absolute; bottom: 18mm }` still pins to the bottom of the current slide.
- Markdown blocks inside `<div>` wrappers need surrounding blank lines for Marp to parse them as Markdown. The sample deck shows the pattern for `.c2` and `table.t2x2`.
- `paginate: true` injects a page number via the `section::after` pseudo-element. Do not also place a `.page-num` element by hand; you will get two numbers.

Render commands and CLI flags live in `references/production.md` Part 2.5.

---


---

## 13. Social Cards

Template: `social-cards.html` (`-en`, `-ko`). Images for Xiaohongshu and X: each `<section class="card">` is one 1242x1660 (3:4) page, and `--deliver` exports every page at exactly that pixel size, ready to upload.

### Papers

A social card is the one surface where the page color changes, because the set has to sit next to its cover photo in a feed. A set uses one paper, written as one class on `<body>`; no class means parchment. Each paper is a background, a text color, one accent, a muted color and a footer rule, recorded in `references/social-palettes.json`, mirrored as `--social-<paper>-<role>` in the template, and checked for drift by `--check`. The off-palette lint allows these values only in social-card files, so they never leak into a document.

| Paper | Background | Accent | Comes from |
|---|---|---|---|
| parchment (default) | `#f5f4ed` | `#1B365D` | Kami |
| ink | `#1B365D` | `#b9c6d8` | Kami ink blue, Mole navy |
| olive | `#2b3326` | `#bdb38c` | the 21 AI Coding rules set |
| espresso | `#3a2a20` | `#d9b48a` | the life practices set, Hina brown |
| pine | `#1c3a29` | `#b5cfa4` | Kaku and MiaoYan green |
| teal | `#134857` | `#a8d0cf` | Yado teal |
| crimson | `#5a1f17` | `#e6bca6` | Pake red |
| char | `#1e1d1b` | `#d4c4a0` | MiaoYan night |

- Pick the paper the cover photo sits with: espresso for a warm drink or wood, ink or teal for sky and water, pine or olive for plants, char for screenshots with dark UI. A product's own set takes the paper made from its color.
- Text on every paper reaches 8.8:1, the accent 6:1, the muted color 4.3:1 at 28px and up.
- On a dark paper all text is set in W05 (500). Light text on a dark ground rasterizes thinner than a browser previews it, and W04 there reads a weight lighter than the approved sets.

### Card kinds

All four share 96px side margins, a 30px meta line at the top and, except the cover, a 28px footer: a one-pixel rule with 36px above the title and the footer box ending 40px above the bottom.

| Card | Content | Geometry |
|---|---|---|
| Cover | meta, title, an optional line of verse in the accent, a real photo | title 104px, max-width 7.3em so it wraps by itself; photo from 640px to 96px above the bottom, radius 20px, `object-position` moves the crop |
| Text | heading, two or three paragraphs | heading 80px, body 44px at 1.75 (EN 1.5, KO 1.7) |
| List | heading, two to five numbered items | numbers in Charter Bold 64px in the accent (the one bold in Kami: regular digits at this size read thinner than the text beside them), items 42px at 1.68 (EN 1.48, KO 1.65) |
| Shot | heading, one or two sentences, one real screenshot | screenshot full width, radius 20px |

### Copy

- The cover headline is the post title, word for word. Never break it with `<br>`; to move a short last line, narrow the headline's `max-width`.
- The author's text is used as written. A paragraph that ends on one to three characters gets `padding-right` on that paragraph until the line breaks elsewhere; the words never change.
- One point per text card, two to five items per list card, grouped so the cards in a set carry similar weight. A card should read mostly full: one that ends above about two thirds of its height takes more of the author's own text (another item, another paragraph from the same post) or merges with its neighbour. Split a card rather than shrink its type.
- The cover needs a real photo or screenshot, never a stock image or a drawn interface. The photo box is close to square (1050x924), so a landscape app screenshot loses its window edges to the crop: crop it yourself to that ratio around one complete piece of UI (a panel, a popover, a menu), or put the whole window on a screenshot card instead.

### Platforms

- Xiaohongshu: up to 18 images. The title limit is 20 字, and digits, Latin letters and spaces count for less than one each, so measure in the publishing field rather than by string length.
- X: at most four images. Keep the headline and the key evidence inside the centre 1242x1242 crop the timeline shows, and keep the post under 280 weighted characters (a URL counts as 23) so it does not fold.

### Checks

`--deliver` recognizes a card set from its stylesheet, its `--social-*` tokens (a set that kept only its own paper's rules), or `"type": "social-cards"` in the content IR, and replaces the print-page gates: one page per card (a card that outgrows 1660px spills onto a second page), card fit (40px between the last text and the footer rule, no text over the photo) and card orphans (a paragraph ending on one to three characters, or on a single word in Latin text, as a warning). It skips density and the generic orphan gate, which read a two-line cover title as an orphan.

