# Design System

Hybrid aesthetic: **original Claude-Code-inspired layouts** (terminal command
prompts, `// ` headings, `> ` bullets, `> ` input prompt,
`context left until auto-compact` counter) rendered in the **DOU Days 2026
visual style** — IBM Plex Sans font and the DOU magenta / mint / violet
colour palette.

**Every slide** sits on a fixed 1920×1080 stage scaled uniformly via
`transform: scale(min(w/1920, h/1080))` (handled by `src/components/Slide.tsx`).
All slides render the same cohesive chrome: DOU logo top-right + "Київ, 2026"
badge top-left (from `SlideChrome`; "Kyiv, 2026" in English) + a sonar backdrop (from `SonarPattern`).
The bottom timer + terminal input bar render *outside* the stage and are
unchanged by this scaling.

The **title slide is a pixel-perfect reproduction of the DOU template title**
— it uses the calibrated `dou-sonar-hero.png` background, renders its own
`Київ, 2026` tag inside the title block (suppressing the chrome badge via
`showCityBadge={false}` to avoid duplication), and positions every element
with absolute stage-px coordinates. Body slides share the same stage and
chrome but use a flex-centred `.slide--body` wrapper and a randomised sonar
picked at random from the 3-image pool in `public/sonar/` on every visit — see
the cohesive-chrome reference doc.

See [../../pixel-perfect-translation/references/calibration-methodology.md](../../pixel-perfect-translation/references/calibration-methodology.md) for the
methodology used to extract exact coordinates from the template PPTX and
replicate them in CSS (including srcRect+stretch image transforms).

## Source templates

The DOU palette, typography, and visual language in this doc are derived from
the official DOU Days 2026 Google Slides templates provided by the conference:

- Dark version (used here): <https://docs.google.com/presentation/d/1--lbLSvxQ-V4aFgJfHkOyrzO_QbAF6Sp4RtoGwGZQhY/edit?usp=sharing>
- Light version: <https://docs.google.com/presentation/d/1-5sSbA1JK841DAiB3v_lRriknEIYz3gvc3GKIcTDptY/edit?usp=sharing>

---

## 1. Colours

Defined in `src/styles/theme.css`. Always reference via CSS custom property
in HTML/CSS. SVG `fill` / `stroke` attributes can use the hex directly.

### Structure

| Token | Hex | Role |
| --- | --- | --- |
| `--dou-white` | `#FFFFFF` | Primary text |
| `--dou-deep-purple` | `#270950` | Slide gradient, bottom |
| `--dou-near-black` | `#0D021B` | Slide gradient, top |
| `--dou-bg-solid` | `#0F0820` | CodeBlock / TerminalInput panel |
| `--dou-bg-gradient` | vertical, near-black top → deep purple bottom | Slide background |

### Accents

| Token | Hex | Role |
| --- | --- | --- |
| `--dou-magenta` | `#FF16B1` | Primary accent — h1, second part of an h2, bullet prefix, input prompt |
| `--dou-mint` | `#02FEB9` | Secondary accent — h2, first part of an h2, links |
| `--dou-violet` | `#7626FF` | Tertiary accent — h3, alt headings |
| `--dou-violet-light` | `#8D88FA` | Purple-ish token in syntax highlighting |
| `--dou-cyan` | `#02D6FE` | Inline code, technical callouts |

### Tonal utilities

| Token | Value | Role |
| --- | --- | --- |
| `--dou-white-dim` | `rgba(255,255,255,0.78)` | Secondary body text |
| `--dou-white-muted` | `rgba(255,255,255,0.56)` | Tertiary / meta text |

### Legacy aliases

The original `--terminal-*` tokens still exist in `theme.css`; they are
**remapped to DOU values** so existing slide CSS and utility classes continue
to render in the new palette:

- `--terminal-orange` → magenta (`#FF16B1`)
- `--terminal-green` → mint (`#02FEB9`)
- `--terminal-blue` → violet (`#7626FF`)
- `--terminal-cyan` → cyan (`#02D6FE`)
- `--terminal-purple` → violet-light (`#8D88FA`)
- `--terminal-bg*` → DOU surfaces
- `--terminal-white*` → DOU whites
- `--glow-*`, `--glow-text-*`, `--scanline-opacity`, `--noise-opacity`,
  `--flicker-intensity` → all zeroed / `none`

Existing rules like `color: var(--terminal-orange)` render magenta
automatically. Do **not** introduce new rules that reach for `--terminal-*` —
use `--dou-*` directly.

---

## 2. Typography

- **Single family: IBM Plex Sans** (self-hosted via
  `@fontsource/ibm-plex-sans`, weights 400 / 600 / 700 in both `latin` and
  `cyrillic` subsets; `font-display: swap`).
- **Exception:** `CodeBlock` and inline `<code>` keep **JetBrains Mono**.
- Token: `--font-sans: 'IBM Plex Sans', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;`

### 2–3 sizes per slide

- **Heading**: the slide's `<h2>`, sized and positioned by `.slide--body h2` in
  `src/styles/slides.css`. `--slide-text-h2` does not reach it.
- **Text**: `--slide-text-body` — bullets, section headers, labels, SVG text.
- **Code**, on code slides only: `--slide-text-code`.

The current values are in `theme.css` and `slides.css`. The title slide has its
own sizes, literals in the `.title-hero*` and `.slide--hero …` rules.

---

## 3. Layouts

Copy a live slide, not a description of one:

| Layout | Copy from |
| --- | --- |
| Bullets with reveals | `HumanAiEngSlide.tsx` |
| Text + picture | `AgentExampleSlide.tsx` |
| Text + code panel that swaps per reveal | `AgentWorkflowSlide.tsx` |
| Section divider | `OrgSectionSlide.tsx` |
| Data visualisation (SVG) | `AIInnovatorCurveSlide.tsx` |
| Timeline (git-log) | `TimelineSlide.tsx` |
| Title / closing | `TitleSlide.tsx` / `FinalSlide.tsx` |

Do not copy `AgentsSlide.tsx` or `AutonomousAiSlide.tsx`: they are not in the
deck and use the previous palette.

An `<h2>` opens with a dim `//`, then a mint part and a magenta part, in both
languages:

```tsx
<h2>
  <span className="text-dim">//</span>{' '}
  <span className="text-green">{tr(lang, 'людино', 'human')}</span>
  <span className="text-orange">{tr(lang, 'центричність', '-centricity')}</span>
</h2>
```

---

## 4. Chrome (interactive UI)

- **TerminalInput**: `>` prompt in magenta IBM Plex Sans, dark `#0F0820`
  background, magenta focus border (no glow).
- **SlideProgress**: `context left until auto-compact N%` copy, magenta
  progress-bar fill.
- **Timer**: IBM Plex Sans tabular-nums, coloured by pace (mint, yellow, red).

**Every staged slide** carries the same chrome overlay:
`SlideChrome` renders the `DOU|))` logo top-right + "Київ, 2026" badge
top-left, and `SonarPattern` renders a full-bleed backdrop. The title
slide uses the calibrated `public/dou-sonar-hero.png` sonar and has its
own `Київ, 2026` tag inside the title block, so its chrome-level badge is
suppressed via `showCityBadge={false}` to avoid duplication. Body slides
pick one of three backgrounds from `public/sonar/` at random on mount,
apply a random translate + scale (safety-bounded) so the rings land
off-centre like on the DOU template, and show the chrome-level badge.

See [cohesive-chrome.md](cohesive-chrome.md) for picker stability,
placement tokens, and how to add a new slide.

---

## 4a. Content density per slide type

The stage is 1920×1080. Under the heading, `.slide--body` leaves a 1680×740 box
for content; anything taller is clipped. **Overflow means split the slide or cut
copy, not shrink the type.** Starting points, to be confirmed by a screenshot in
Ukrainian, which runs longer:

| Slide type | Max content |
| --- | --- |
| Title (hero) | 1 heading + 1 subtitle + optional tagline |
| Bullets | 1 heading + 4–6 `SlideItem`s **or** 1 heading + 2 paragraphs |
| Feature grid | 1 heading + 6 cards (2×3 or 3×2) |
| Code | 1 heading + 8–10 lines of code |
| Quote | 1 quote (≤3 lines) + attribution |
| Image | 1 heading + 1 image, at most 740 stage px tall |

---

## 5. Do / Don't

- ✅ IBM Plex Sans everywhere. CodeBlock keeps JetBrains Mono.
- ✅ Use `--dou-*` tokens in new CSS. SVG may use hex constants in JS.
- ✅ Keep the `// ` h2 idiom (§3) on content slides.
- ✅ Keep the `> ` bullet / input prompt / section-header `// ` prefix.
- ✅ All body slides get cohesive chrome (logo + Kyiv badge + sonar backdrop) for free via `chrome: 'global'` (the default).
- ✅ Edit text and code sizes in `src/styles/theme.css` (`--slide-text-body`, `--slide-text-code`), the heading size in `.slide--body h2` (`src/styles/slides.css`).
- ❌ No text-shadow / glow / phosphor / scanline effects.
- ❌ No hardcoded hex in slide JSX `style={}`. Exception: SVG attributes.
- ❌ Don't exceed the 2–3 sizes-per-slide rule. Reduce content or split
  slides if they overflow. Never introduce a new font size to fix one slide.
- ❌ Don't edit the `.title-hero*` / `.slide--hero` rules while retuning body
  typography — the title slide's pixel-perfect calibration depends on them.

---

## 5a. Working with `clamp()` (chrome only)

The 1920×1080 stage transform handles every viewport size already, so
**`clamp()` does not belong inside the stage** — it would desynchronise
scaling. Reserve `clamp()` for chrome elements that live *outside* the
stage transform (timer, command input, slide counter, onboarding tooltip).

### Footgun: `calc(-1 * clamp(...))` is silently ignored

When negating a `clamp()` value (e.g. for negative margins or translate),
some browsers silently drop `calc(-1 * clamp(...))`. Use `calc(-1 *
var(--token))` against a token-stored `clamp()` value instead, or precompute
the negation. If a chrome rule needs negative spacing, store the positive
value as a CSS variable first:

```css
:root {
  --chrome-pad: clamp(0.5rem, 3vw, 1.25rem);
  --chrome-pad-neg: calc(var(--chrome-pad) * -1);
}
```

`theme.css` uses chrome `clamp()` for its phone sizes; negate one only this way.

---

## 6. Asset registry

| File | Role |
| --- | --- |
| `public/dou-logo.png` | Top-right logo on every slide |
| `public/favicon.svg`, `public/favicon-32.png` | Browser tab icon |
| `public/og-preview.png` | Social preview card |
| `public/dou-sonar-hero.png` | Title-slide full-bleed sonar background (extracted from the dark template) |
| `public/sonar/` | Body-slide sonar pool |
| `src/assets/` | Per-slide media (preloaded by `src/utils/preloadAssets.ts`) |

See `public/ASSET_PROVENANCE.md` for extraction details.
