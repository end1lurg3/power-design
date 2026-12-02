---
brand: Techniker Krankenkasse (TK)
slug: tk
website: https://www.tk.de
extracted_via: editorial — hand-crafted from live deck (thinktechAudit-2026.html)
version: 1.0
updated: 2026-05-21
---

# Techniker Krankenkasse (TK) — Brand Style

## Visual Theme & Atmosphere

**Apple-pur × TK-Brand:** Pure white canvas, generous whitespace, and a single TK-Blue accent. The design language borrows directly from Apple's museum-gallery aesthetic — product (in this case: the argument) is the hero, UI recedes completely. TK-Blue (`#009ee3`) appears as the only interactive/accent color, used at ≤10% of slide area: eyebrows, highlighted numbers, hairline tops, key data points. Everything else is near-black ink on white.

Slide presentations carry a **Sketchnote illustration style** as the visual layer: hand-drawn marker-line cartoons with thick black outlines, orange (`#FF6A1F`) and teal-blue (`#9ED9E8`) accent fills, personified cartoon objects with eyes, and hand-lettered speech bubbles. These are generated via Image-to-Image (kie.ai) using a reference doodle as the style anchor.

Mode: **Hybrid** — Document-tauglich (standalone readable without a presenter) but visually disciplined: max 3–5 chunks per slide, ≤15 words in headlines.

---

## Colors

| Role | Hex | CSS Token | Notes |
|---|---|---|---|
| Background | `#ffffff` | `--bg` | Pure white. Zero tint. |
| Ink (Primary Text) | `#1d1d1f` | `--ink` | Near-black, Apple-identical |
| Ink Soft | `#515159` | `--ink-soft` | Lead text, body, secondary headlines |
| Ink Muted | `#86868b` | `--ink-mute` | Captions, counters, meta info |
| Hairline / Border | `#d2d2d7` | `--hair` | 1px dividers only, no box shadows |
| Accent (TK-Blue) | `#009ee3` | `--accent` | THE single brand accent — eyebrows, highlights, data |
| Accent Dark | `#007cb0` | `--accent-d` | Hover/active state of TK-Blue |

**Color scheme:** Light (white bg)
**Accent rule:** `#009ee3` only. Never a second accent. 60-30-10 split: 60% white, 30% ink tones, 10% TK-Blue max.

### Beifang / Subdued Section Override
When slides carry contextual content (not the core argument), add the `is-beifang` class to the `<section>`:

```css
.slide.is-beifang h2,
.slide.is-beifang h3,
.slide.is-beifang h4,
.slide.is-beifang strong,
.slide.is-beifang .pillar h3,
.slide.is-beifang .leucht h3,
.slide.is-beifang .stack-row .item h4 { color: var(--ink-soft); }
.slide.is-beifang .body,
.slide.is-beifang .lead,
.slide.is-beifang p,
.slide.is-beifang li { color: var(--ink-mute); }
/* Eyebrow STAYS in TK-Blue — orientation preserved, weight reduced */
```

---

## Typography

- **Primary font**: `Inter` (Google Fonts CDN) — variable font, `font-feature-settings: 'ss01','cv11','tnum'`
- **Fallback stack**: `-apple-system, BlinkMacSystemFont, 'SF Pro Display', 'Helvetica Neue', Arial, sans-serif`
- **Rendering**: `-webkit-font-smoothing: antialiased`

### Modular Scale — ratio 1.333, base 24px

| Token | Size | CSS Variable | Use |
|---|---|---|---|
| Cap / Eyebrow | 18px | `--t-cap` | Uppercase eyebrows, captions, meta |
| Body | 24px | `--t-body` | Body copy, list items |
| Lead | 32px | `--t-lead` | Lead paragraph, supporting statements |
| H3 | 42px | `--t-h3` | Section subheads, agenda items |
| H2 | 72px | `--t-h2` | Slide headlines |
| H1 | 120px | `--t-h1` | Hero titles |
| Mega | 220px | `--t-mega` | Single-number accent (e.g. 1000 PT) |

### Type Styles

| Element | Size | Weight | Tracking | Line-Height |
|---|---|---|---|---|
| `h1.title` | 120px | 700 | -0.04em | 1.02 |
| `h2.headline` | 72px | 700 | -0.03em | 1.05 |
| `.lead` | 32px | 400 | -0.01em | 1.3 |
| `.body` | 24px | 400 | 0 | 1.5 |
| `.eyebrow` | 18px | 600 | +0.20em | 1.0 |
| `strong` | inherit | 600 | inherit | inherit |
| `em` | inherit | 500 | inherit | inherit |
| Hairline num (`.ag-num`) | 48px | 200 | -0.02em | 1.0 |
| Hero super | 144px | 800 | -0.05em | 0.98 |
| Ask mega | 120px | 800 | -0.05em | 0.9 |

**Key principles:**
- Negative letter-spacing at display sizes (`-0.03em` to `-0.05em`) — the "TK tight" cadence
- `strong` always inherits size, jumps weight to 600 and color to `--ink` (pulls out of muted context)
- `em` is semantic highlight: color becomes `--accent`, weight 500 — never italic

---

## Spacing & Grid

```css
/* 8pt grid — ONLY these values. Never 13px. Never 27px. */
--s-1:  8px;   --s-2: 16px;  --s-3: 24px;  --s-4: 32px;
--s-5: 48px;   --s-6: 64px;  --s-7: 96px;  --s-8: 128px;

--safe: 120px; /* slide safe-zone on all 4 sides */
```

- **Stage size**: 1920×1080px fixed, scaled to viewport via `transform: scale()` in JS
- **Safe zone**: 120px on all sides (generous Apple-breathing)
- **Hairlines**: 1px solid `--hair` (`#d2d2d7`) — only dividers, no box shadows
- **Border radius**: 0 on slides. Small radius (5–8px) only on logo mark.
- **No shadows** on layout elements. The white background IS the canvas.

---

## Logo

TK-Logo is the square icon mark: solid TK-Blue square with white TK letterform cutout.

```html
<!-- Inline SVG sprite — place once before .deck -->
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs>
    <symbol id="tk-logo" viewBox="0 0 120 120">
      <path d="M120 0H0V120H120V0Z" fill="#009EE3"/>
      <path d="M52.4 35.6V57.8H33.9V35.6H20V20H66.3V35.6H52.4Z" fill="#fff"/>
      <path d="M75.9 35.6H99.8L77.5 57.8L101 80H77L54.8 57.8L75.9 35.6Z" fill="#fff"/>
    </symbol>
  </defs>
</svg>

<!-- Usage in chrome bar (bottom-left every slide): -->
<div class="tk-mark">
  <svg><use href="#tk-logo"/></svg>
  <span>Die Techniker</span>
</div>
```

Logo placement: **bottom-left of every slide**, inside safe-zone. 28×28px icon + wordmark "Die Techniker" in `--ink-mute`, 12px, letter-spacing 0.16em, uppercase, weight 600.

---

## Slide Chrome (present on every slide)

Every slide has two persistent bars:

**Top (`.brow-row`)** — absolute, `top: --safe`, left/right: `--safe`
- Left: `.eyebrow` — slide number in `--ink-mute` + section label in `--accent` uppercase
- Right: (optional context)

**Bottom (`.chrome`)** — absolute, `bottom: 48px`, left/right: `--safe`
- Left: `.tk-mark` (logo + wordmark)
- Right: `.counter` — `<span class="now">NN</span> &nbsp; TOTAL` — current in `--ink`, total in `--ink-mute`

---

## Illustration Style (Sketchnotes)

All slide images follow this style:
- **Technique**: Hand-drawn Sketchnote, thick black marker outlines (3–5px equivalent)
- **Accent fills**: orange `#FF6A1F` + teal-blue `#9ED9E8` — flat, no gradients
- **Background**: white or very light, no heavy backgrounds
- **Characters**: personified objects with eyes and expressions, cartoon-style
- **Speech bubbles**: hand-lettered, black outline, white fill
- **Size**: 16:9 ratio for full-bleed image slots (~1920×1080 or 1760×990 safe)

**Generation toolchain (kie.ai):**
```
POST https://api.kie.ai/api/v1/jobs/createTask
{
  "taskType": "gpt-image-2-image-to-image",
  "imageUrl": "<reference-doodle-url>",   // tmpfiles.org for 60min TTL
  "prompt": "<scene description>",
  "imageSize": "1792x1024",
  "imageQuality": "high"
}
```
Poll: `GET /api/v1/jobs/recordInfo?taskId=…` until `state: success`, then grab `resultUrls[0]`.
Cost: 6 credits per image. Reference: `assets/grundregeln-visualisierung.jpg`.

---

## Slide Layout Patterns

### Image-Right (most common)
```
Left: eyebrow + headline (h2) + lead    Right: full-height image
      pos: left=safe, top=280px               pos: right=safe, top=240px
      right: ~1000px                          width: ~880–920px
```

### Two-Column Split (`.split`)
Equal columns separated by `1px solid --hair`. Left = "Was funktioniert" (accented bullets), Right = "Was fehlt" (muted dashes). 64px gap between columns.

### Pillar Grid (4-up)
CSS Grid 4 columns, each pillar: accent number label + `h3` + body paragraph. `border-top: 1px solid --hair`. Gap: 64px.

### Stack Rows (`.stack-row`)
Label column (300px, TK-Blue uppercase) + items grid (`repeat(N, 1fr)`). Separated by `border-top: 1px solid --hair`.

### Quote Slide
Single `<blockquote>` centered, `font-size: 60–80px`, weight 300–400, `--ink-soft`. Long em dash attribution below.

### Ask Slide (Pitch moment)
Left text column + right image. Bottom bar with mega number (120–168px, weight 800, `--accent`) + label explaining the ask.

---

## Voice & Personality

- **Tone**: Authoritative yet approachable. German institutional confidence without bureaucratic stiffness.
- **Energy**: Medium — purposeful, not exclamatory
- **Audience**: TK Lenkungsausschuss (steering committee), senior management, non-technical decision makers
- **Language**: German. Professional but not academic.
- **Sentence patterns**: Short punch statements. Maxims. Rhetorical questions as pivots.

**Voice samples (from the deck):**
- „Vom Werkzeug zum Wirken."
- „Lasst uns 2027 Nutzen erlebbar machen."
- „Wenn die TK wüsste, was die TK alles weiß."
- „Weg von goldenen Optimierungswasserhähnen."
- „Die eierlegende Wollmilchsau — ohne Fell."

---

## Quick Reference (for Claude)

```css
:root {
  --bg:       #ffffff;
  --ink:      #1d1d1f;
  --ink-soft: #515159;
  --ink-mute: #86868b;
  --hair:     #d2d2d7;
  --accent:   #009ee3;
  --accent-d: #007cb0;

  /* Modular scale 1.333, base 24px */
  --t-cap:  18px;
  --t-body: 24px;
  --t-lead: 32px;
  --t-h3:   42px;
  --t-h2:   72px;
  --t-h1:   120px;
  --t-mega: 220px;

  /* 8pt grid */
  --s-1: 8px; --s-2: 16px; --s-3: 24px; --s-4: 32px;
  --s-5: 48px; --s-6: 64px; --s-7: 96px; --s-8: 128px;

  --safe: 120px;
}
```

**Font import:**
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@200;300;400;500;600;700;800&display=swap" rel="stylesheet">
```

---

## Reuse for New Presentations

When starting a new TK deck with this brand:

1. **Copy the CSS tokens** (`:root` block above) — do not invent new values
2. **Use the TK-Logo SVG sprite** above — always bottom-left, every slide
3. **Pick an illustration theme** — the reference doodle is replaceable:
   - Same Sketchnote style, different content/characters
   - Or substitute with photos, data charts, or diagram illustrations — style stays the same, image type changes
4. **Beifang pattern** whenever slides are contextual/background info (not the argument)
5. **Modular scale** — no ad-hoc font sizes. Only the 7 scale steps.
6. **Safe zone 120px** — Apple-breathes, never crowd the edges

**Swappable per deck:**
- Illustration reference image (for new style anchors)
- Section eyebrow labels
- Ask size / PT number
- Language (German internal vs. English for external)

---

## Reference

**Website:** [https://www.tk.de](https://www.tk.de)
**Live deck:** `~/Documents/Claude/Projects/HTML-Präsentationen/ThinkTechAudit/thinktechAudit-2026.html`
**Git:** [github.com/end1lurg3/html-praesentationen](https://github.com/end1lurg3/html-praesentationen)
