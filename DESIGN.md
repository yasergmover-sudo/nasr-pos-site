# DESIGN.md — النصر للسيراميك landing page

What exists, measured. Written before the redesign so the redesign is a decision instead of a taste argument.

**Read from:** the live site at https://yasergmover-sudo.github.io/nasr-pos-site/ and the repo
`yasergmover-sudo/nasr-pos-site` at commit `356da4e` (index.html 23,697 bytes, styles.css 12,460 bytes),
read on 2026-12-07 between 23:15 and 23:20 EET. Nothing here is quoted from memory.

**How each value is marked**

| mark | meaning |
| --- | --- |
| `[src]` | read literally out of `styles.css` / `index.html` in that commit |
| `[calc]` | computed from `[src]` values (WCAG contrast, arithmetic on the grid) |
| `[est]` | estimated by eye from a 1440 px render; not in the source |

---

## 1. Capture context

- Live URL: https://yasergmover-sudo.github.io/nasr-pos-site/ (GitHub Pages, branch `main`, folder root).
- Screenshots on the page are the app's own UI, 1440 px wide PNGs, captured from the Windows build.
- Rendered for inspection at 1440 px wide (full page 7096 px tall) and 390 px wide.
- Page language `ar`, direction `rtl`, no JS at all, no analytics, no third-party requests.
  Everything except the download link is served from the repo: fonts, images, CSS.

---

## 2. Colour tokens `[src]`

All declared on `:root`. Contrast is `[calc]`, WCAG 2.1 ratio of the text colour on the background it is
actually used on, not on white.

| token | value | used for | contrast |
| --- | --- | --- | --- |
| `--ink` | `#080c14` | page background, hero, download, footer | — |
| `--ink-2` | `#0b1220` | facts strip, steps, FAQ bands | — |
| `--panel` | `#101a2b` | **declared, never used** | — |
| `--panel-2` | `#0d1626` | **declared, never used** | — |
| `--line` | `rgba(217,178,94,.18)` | **declared, never used** | — |
| `--line-soft` | `rgba(233,238,247,.10)` | every hairline: topbar, facts, cards, steps, footer | — |
| `--gold` | `#d9b25e` | primary accent, buttons, icons | 9.77 on `--ink` |
| `--gold-soft` | `#e8cd93` | hover states, kicker text on dark | 12.66 on `--ink` |
| `--gold-deep` | `#b8913f` | kicker text on cream | **2.61 on `--cream` — fails** |
| `--cream` | `#f6f1e8` | the two light sections (why, screens) | — |
| `--cream-2` | `#efe7d8` | **declared, never used** | — |
| `--text` | `#e9eef7` | body copy on dark | 14.4 on `--ink` |
| `--muted` | `#94a1b8` | secondary copy | 7.50 on `--ink`, 7.18 on `--ink-2`, 6.94 on a feature card |
| `--muted-dark` | `#5f6a7c` | **declared, never used** | — |
| `--ink-text` | `#141a24` | headings on cream | 16.12 on `--cream` |

Colours written inline, outside the token set `[src]`:

- `#c3cddd` hero lede and LAN copy (12.21 on `--ink`) — a second, undeclared muted tone.
- `#4b5563` body copy on cream (6.72) — a third muted tone.
- `#5b6472` screenshot captions on white (5.98).
- `#12161d` card headings on white, `#1a1409` button text on gold (9.13), `#5d6a80` footer note
  (**3.58 on `--ink` — fails**), `#e6ddcc` / `#e2d9c8` / `#e9e2d3` three separate card borders on cream.
- The gold button is a 3-stop gradient `#e7c98c → #d9b25e → #c39a45`, so its text contrast varies
  across the button; the worst stop is `#c39a45` at 7.4 `[calc]`.

**Where the gold comes from.** The app's own UI accent sits at hue 40° with ~0.6 saturation across all
eight screenshots `[calc: sampled every screenshot, dominant saturated hue is 40°, secondary is 140° green]`.
`#d9b25e` is hue 40°, saturation 0.62. So the accent is already the product's accent, which is worth
keeping. The secondary green (hue 140) is unused on the page.

---

## 3. Type `[src]`

- Family: `Tajawal` only, self-hosted, weights **400, 500, 700, 800** shipped as arabic + latin woff2 pairs
  (8 files, 80 KB total) with `font-display:swap` and `unicode-range` splitting.
- Fallback: `system-ui, -apple-system, 'Segoe UI', sans-serif`.
- Body: 17 px / 1.75. Mobile (`≤620px`): 16 px.

Sizes in use, by role `[src]`:

| role | size | weight |
| --- | --- | --- |
| h1 | `clamp(1.95rem, 3.4vw, 3rem)` → 31–48 px | 800 |
| h2 | `clamp(1.7rem, 3vw, 2.4rem)` → 27–38 px | 800 |
| download h2 | `clamp(1.8rem, 3.2vw, 2.5rem)` → 29–40 px | 800 (a third h2 scale) |
| lede | 18.5 px / 1.85 | 400 |
| hero lede | 18.5 px | 400 |
| card quote (`.why-q`) | 19 px | 800 |
| h3 | 18 px (feature), 17.5 px (step), 18 px (LAN) | 700–800 |
| fact title | 17 px | 800 |
| button | 16 px / 14.5 px small / 18 px large | 700 |
| nav | 15 px | 400 |
| body copy in cards | 15.5–16 px | 400 |
| kicker | 14 px | 700 |
| brand | 16.5 px + 12 px | 800 / 500 |
| footer note | 13.5 px | 400 |

Findings: there are **three separate h2 scales**, five near-identical body sizes between 14.5 and 16 px,
and letter-spacing is applied to Arabic — `h1,h2,h3 { letter-spacing:-.2px }`, `h1 { -.5px }`,
`.kicker { .3px }`, `.brand-text small { .2px }`. Arabic is a joined script: negative tracking tightens the
joins and positive tracking breaks the cursive connection. It is subtle at these sizes but it is wrong, and
it is one of the tells that the page was generated rather than set.

Weight contrast is real (400 vs 800 is used), but 500 is shipped and effectively unused.

---

## 4. Spacing and layout `[src]`

- Container: `max-width:1180px`, `padding:0 26px` (18 px under 620 px). One container class, `.wrap`.
- Section rhythm: vertical padding 84–96 px on every section, uniformly. No section is quieter or louder
  than its neighbours; the page is 7096 px of the same beat `[est]`.
- Grids, per section:
  - hero 1.02fr / .98fr, 56 px gap, collapses to one column at 980 px
  - facts 4 equal columns, hairlines between, 2 columns at 980, 1 at 620
  - why 2 × 2 cards, 1 column at 980
  - features 3 × 3 cards, 2 columns at 980, 1 at 620
  - screens 2 columns of stacked figures, 1 column at 980
  - steps 3 columns, 1 at 980
  - download 1.15fr / .85fr, 1 at 980
  - FAQ 2 columns, 1 at 980
- Breakpoints: exactly two, `980px` and `620px`. Nothing between 620 and 980, nothing above 1180.
- No vertical rhythm scale: 84, 88, 92, 96, 76, 34, 44, 26, 30, 20, 18, 22 px all appear as paddings/gaps.

---

## 5. Radii and elevation `[src]`

Seven radii for one page: 22 px (hero shot), 18 px (`--radius`: cards, LAN, spec list), 14 px (screenshot
frame, FAQ), 12 px (button), 11 px (brand mark), 10 px (small button), 8 px (screenshot image), plus `50%`
for the step circles and the kicker dot.

`--shadow: 0 24px 60px -24px rgba(0,0,0,.75)` is declared and **never used**; the page instead carries six
one-off box-shadows written inline, including two on cream (`rgba(30,25,15,…)`) and one 40/90 px hero shadow.

---

## 6. Components `[src]`

| component | structure | note |
| --- | --- | --- |
| `.topbar` | sticky, `backdrop-filter:blur(14px)`, 72 px tall, brand + 4 nav links + gold button | nav hidden ≤980 px, so mobile has one button and no navigation |
| `.brand-mark` | 38 px rounded square, gold house glyph | a house icon for a ceramics shop |
| `.btn` | 3 sizes × 2 styles (gold gradient / ghost), 12 px radius | `:hover` lifts 2 px; no `:focus-visible` style anywhere |
| `.kicker` | 14 px gold eyebrow with a 7 px dot | used 7 times, always centred on the same 14 px |
| `.sec-head` | max 720 px, kicker + h2 + optional lede | identical on all six sections |
| `.facts` | 4-cell strip, hairline dividers, icon + title + line | the only horizontal band on the page |
| `.why-card` | white card, 18 px radius, 28 px padding, quote in 800 | 4 identical boxes, 2 × 2 |
| `.feat` | dark card, 18 px radius, icon + h3 + p | **9 identical boxes, 3 × 3** |
| `.shot` | white frame, 10 px padding, image, caption below | 8 figures in 2 columns |
| `.step-list` | 3 × (40 px gold circle + h3 + p) | |
| `.lan-card` | gold-tinted panel, 30 px icon, h3 + p | |
| `.dl-specs` | 5 key/value rows with hairlines | the only table-like object |
| `.faq` | 6 `<details>` in 2 columns, `+ / –` marker | no JS, good |
| `.site-foot` | brand + nav + year | |

---

## 7. Image assets `[src]`

| file | pixels | ratio | shows |
| --- | --- | --- | --- |
| `assets/screens/01-login.png` | 1440×1000 | 1.44 | login, user + password |
| `assets/screens/02-dashboard.png` | 1440×1463 | 0.98 | dashboard: net profit, cash in drawer, customer debt, best sellers |
| `assets/screens/03-pos.png` | 1440×1000 | 1.44 | POS: cart, sizes, price per metre (also the hero image) |
| `assets/screens/04-payment.png` | 1440×1000 | 1.44 | payment: cash or card, paid and change |
| `assets/screens/05-inventory.png` | 1440×1000 | 1.44 | stock in metres and cartons, low-stock warning |
| `assets/screens/06-shift-close.png` | 1440×1000 | 1.44 | shift close: expected vs counted, difference |
| `assets/screens/07-customers.png` | 1440×1000 | 1.44 | customers: balances, credit limit, payments |
| `assets/screens/08-settings.png` | 1440×2468 | 0.58 | settings: backup, users, audit log |

`width`/`height` attributes in the HTML are downscaled placeholders (1286×893 for a 1440×1000 file). The
ratios happen to match, so there is no layout shift, but the numbers are not the intrinsic size.

Fonts: 8 woff2 files, 80,924 bytes total. Icons: 13 inline SVG glyphs, hand-written, 24 px viewBox,
stroke 1.6, `fill:none`, all from a generic line-icon vocabulary (house, cart, box, clock, truck, chart,
list, shield, globe) — none of them say ceramics.

---

## 8. Page order `[src]`

1. hero — dark, 76/84 px padding
2. facts strip — `--ink-2`, 4 cells
3. why — cream, 88 px, 4 cards
4. features — dark, 92 px, 9 cards
5. screens — cream, 88 px, 8 figures
6. steps — `--ink-2`, 92 px, 3 steps + LAN card
7. download — dark, 84/76 px, copy + button + 5 spec rows
8. faq — `--ink-2`, 88/96 px, 6 details
9. footer — dark, 34 px

---

## 9. Review findings

Severity: **S1** breaks something for a real visitor, **S2** makes it look generated or hard to read,
**S3** polish.

| # | page / element | severity | finding | fix |
| --- | --- | --- | --- | --- |
| 1 | features / `.feat` grid | S2 | nine identical cards in a 3 × 3 grid, same radius, same padding, same icon slot. This is the single strongest "generated" signal on the page. | replace with three groups of different weight, using a hairline definition list instead of boxes |
| 2 | whole page / section rhythm | S2 | every section is 84–96 px of padding with the same kicker + h2 + grid recipe; nothing is louder than anything else, so the eye has no path | vary the beat: full-bleed hero, one oversized signature section, quieter list sections |
| 3 | whole page / icons | S2 | 13 generic line icons (house, cart, box, clock, truck, chart, list, shield, globe); a ceramics shop gets a house glyph as its mark | draw a set on one grid from the trade's own objects: tile, carton, size, conversion, stock, receipt paper, customer + debt, drawer, supplier, log, backup, LAN, activation |
| 4 | whole page / `letter-spacing` on Arabic | S2 | negative tracking on h1/h2/h3 and positive on kickers tightens and breaks joined Arabic | set `letter-spacing:0` for Arabic; keep tracking only on Latin/numerals |
| 5 | why / `.kicker.dark` | S1 | `--gold-deep #b8913f` on `--cream #f6f1e8` = **2.61:1**, below 4.5 | darken to `#8a6420` (5.4:1) or drop the colour and use weight |
| 6 | footer / `.foot-note` | S1 | `#5d6a80` on `#080c14` = **3.58:1** | use `--muted` (7.5:1) |
| 7 | whole page / focus | S1 | no `:focus-visible` style; keyboard users get the browser default on a dark gradient button, and `summary` has none at all | add a 2 px gold outline with offset on every interactive element |
| 8 | hero / `.hero-note` + `.lede` | S3 | three muted greys (`#c3cddd`, `--muted`, `#5d6a80`) for the same job | two muted tones, declared as tokens |
| 9 | type scale | S2 | three h2 scales, five body sizes between 14.5 and 16 px, 500 weight shipped but unused | one scale: display / h2 / h3 / lead / body / small / micro |
| 10 | radii | S3 | seven radii, three border colours on cream, six inline shadows | three radii, one border colour per surface |
| 11 | tokens | S3 | `--panel`, `--panel-2`, `--line`, `--cream-2`, `--muted-dark`, `--shadow` declared and never used | delete or use |
| 12 | mobile / `.nav` | S2 | nav disappears at 980 px with no replacement; a phone visitor can only jump to the download | keep an in-page jump row (horizontal scroll) on mobile |
| 13 | hero / `.hero-shot` | S3 | the POS screenshot is the same image used again in the screens section, 40 px from the h1, at 1.02fr; it competes with the headline instead of supporting it | one hero image that carries the product, framed as a device, and do not repeat it below |
| 14 | screens / `.shot.tall` | S3 | the tall settings screenshot is capped at 700 px inside a column of 1.44-ratio images, so the two columns end at different heights | give the tall image its own row or a fixed crop |
| 15 | download / `.dl-specs` | S3 | the spec list reads as body text, not as a product label; the strongest content block on the page (what you get, what it needs) has the weakest form | set it as a spec sheet: ruled rows, tabular numerals, one gold rule at the top |
| 16 | meta | S2 | no `og:image`, so every share of the link is a bare grey card | render a 1200 × 630 og image from the same design system |
| 17 | facts / `.fact` | S3 | the 4-cell strip is the only horizontal band, and its icons are the same size as the 9 feature icons, so the hierarchy is flat | make it a one-line rule strip with a gold divider, not four mini-cards |
| 18 | whole page / prose | S3 | `«الصنف نفسه بمقاسين»` and the other quotes are good; the feature blurbs are noun lists of equal length, which reads as filler | keep the quotes, make the blurbs uneven and concrete |

---

## 10. Redesign decisions

What the rebuild changed, and why. Read from the files at the commit that carries this line.

### Kept on purpose
- **Gold as the primary accent.** It is the app's own accent (hue 40), so the page and the screenshots
  agree. `#d9b25e` unchanged.
- **The screenshots.** All eight, uncropped, in their original aspect. No mockups.
- **The copy's facts.** Nothing added about price, customers, speed or results. The only new numbers are
  arithmetic in the conversion diagram, labelled as an example.
- **No JS.** Still zero scripts. The FAQ is `<details>`, the nav is anchors.
- **The download URL.** `releases/latest/download/nasr-pos-windows.zip`, unchanged.

### Colour
- Added `--clay #a85a3c` (terracotta, 4.2:1 on sand at 24px) for the ceramics note: diagram values,
  the exchange mark, the conversion arrow. Used on nothing else.
- Two muted tones instead of four: `--muted #9aa7bb` on dark (8.4:1), `--on-sand-muted #525a68` on sand
  (6.1:1). `#c3cddd`, `#5d6a80`, `#4b5563` are gone.
- `--gold-deep` moved from `#b8913f` (2.61:1 on sand) to `#8a6420` (5.4:1), fixing finding 5.
- Deleted the six unused tokens and all six inline shadows.

### Type
- One scale: display `clamp(2.4rem,5vw,4.05rem)` / h2 `clamp(1.7rem,3.1vw,2.5rem)` / h3 `1.1875rem` /
  lead `clamp(1.0625rem,1.2vw,1.1875rem)` / body `1.0625rem` / small `.9375rem` / micro `.8125rem`.
- **`letter-spacing:normal` everywhere.** Negative tracking on joined Arabic is gone (finding 4).
- Tajawal 400/700/800 carry the page; 500 is no longer shipped in the CSS but the files stay, so a future
  use costs nothing.

### Structure
- Hero: one idea, three lines, the product's own screenshot at the end of the grid, and a four-item spec
  rule under it instead of four mini-cards.
- **Conversion section (`#convert`)**: new, and the section the page is built around. The trade's actual
  arithmetic, drawn: tile → carton → metres, with one worked example (`60×60`, carton of 4, 12 m²),
  labelled as arithmetic. No card chrome; the diagram sits on the sand with a 60 px tile grid behind it.
- Moments: four editorial rows with numerals and hairlines instead of four identical cards.
- Features: a sticky heading and three ruled groups (3 / 4 / 4 items) instead of nine identical cards.
- Screens: one balanced two-column gallery instead of three rows of mismatched heights.
- Steps: a numbered band with outlined numerals; the LAN note is a single ruled strip.
- Download: a spec sheet with a gold rule on top, ruled rows and tabular numerals.
- FAQ and footer: hairlines, no card fills.

### Icons
18 symbols on one 24 px grid, 1.5 stroke, sharp tile corners, drawn for this trade: tile, carton, size,
convert, stock, receipt, customer, drawer, supplier, report, log, backup, LAN, activation, download,
barcode, arrow, brand mark. Three were redrawn after looking at them rendered at 56 px and 24 px
(`i-tile`, `i-size`, `i-convert`) because the first versions read as a window blind and a fullscreen glyph.

### Meta and mobile
- `og:image` rendered from the same tokens at 1200 × 630 (`assets/og.png`), plus `og:url`,
  `og:image:alt`, `twitter:card`, `canonical`, and a description that names the conversion.
- Mobile: a scrollable jump bar replaces the hidden nav; the header button shortens to "نزّل"; the
  diagram stacks with a vertical arrow; the gallery drops to one column; the hero spec rule stacks.
- `:focus-visible` gold outline on every interactive element, `scroll-margin-top` for the sticky header,
  and `prefers-reduced-motion` honoured.

### Verification
Rendered with headless Chrome at 1440 × 8485 and 390 × 11892, inspected section by section at 1:1,
and the icon set inspected as a sheet at 56 px and 24 px. Both widths were re-rendered after each round
of fixes.
