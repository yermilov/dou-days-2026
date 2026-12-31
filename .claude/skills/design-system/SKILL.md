---
name: design-system
description: Apply the DOU Days 2026 deck design system when editing slides, changing colors or typography, updating palette or font tokens, adjusting chrome (logo, Kyiv badge, sonar backdrop), or matching the DOU template look. Use whenever touching src/slides/, src/styles/, or any component that renders slide chrome.
allowed-tools: Read, Grep, Glob, Edit
---

# DOU Days 2026 Design System

The design language for this deck: DOU magenta/mint/violet palette, IBM Plex Sans typography, fixed 1920×1080 stage, cohesive top chrome (logo + Kyiv badge) + randomised sonar backdrop on every slide except the title. Every visual rule lives here or in the referenced files.

## Invariants

- **Palette**: only `--dou-*` tokens (`--dou-magenta`, `--dou-mint`, `--dou-violet`, `--dou-deep-purple`, `--dou-cyan`). Legacy `--terminal-*` tokens alias these and are kept for backwards compatibility — do not introduce new rules that use them.
- **Typography**: IBM Plex Sans (self-hosted via `@fontsource/ibm-plex-sans`, 400/600/700, latin + cyrillic). JetBrains Mono only inside `<code>` / `CodeBlock`. Exception: the timeline slide (`TimelineSlide.tsx` + `.timeline-*` rules) uses mono for its terminal aesthetic — this is existing tech debt; do not extend mono usage to prose in other slides.
- **Body sizes are tokens in `src/styles/theme.css`**: `--slide-text-body` (text) and `--slide-text-code` (code). Editing one resizes every usage in the deck. **The heading is the exception**: a body slide's `<h2>` is sized by the `.slide--body h2` rule in `src/styles/slides.css`, not by `--slide-text-h2`, which has no effect there. The title slide's sizes are literals in the `.title-hero*` and `.slide--hero …` rules of `slides.css`.
- **2–3 font sizes per slide**: heading + `--slide-text-body`, plus `--slide-text-code` on code slides. SVG text uses `fontSize: 'var(--slide-text-body)'` too (`AIInnovatorCurveSlide.tsx`). Never introduce a new size to fix one slide.
- **No derived sizes.** `calc(var(--slide-text-body) * 0.75)` smuggles in a new size. Use an existing token or accept the available size; if neither works, the slide needs a layout change, not a new size.
- **Color derivations use `color-mix()`, never raw `rgba()`.** For tints, rings, and translucent accents, compose from a palette token: `color-mix(in srgb, var(--dou-magenta) 22%, transparent)` — not `rgba(255, 22, 177, 0.22)`. Same applies to `box-shadow` tint values.
- **Chrome on every slide except `title`**: DOU logo top-right + "Київ, 2026" / "Kyiv, 2026" top-left (from `SlideChrome`) + randomised sonar backdrop (from `SonarPattern variant="body"`). The title slide uses its own calibrated chrome + sonar.

## Forbidden

- Inline `fontSize`/`style={{fontSize: …}}` in TSX (including SVG text). Always go through a CSS variable.
- Hardcoded hex colors in JSX `style={}` and in `src/styles/*.css` (outside `theme.css` token definitions). Exception: SVG `fill`/`stroke` JS constants.
- Raw `rgba(...)` / `rgb(...)` literals in CSS. Use `color-mix(in srgb, var(--dou-*) N%, transparent)` when you need a tint.
- `calc()` on font-size tokens (e.g. `calc(var(--slide-text-body) * 0.75)`) — derived sizes bypass the "2–3 sizes per slide" rule.
- New CSS classes without first checking `src/styles/slides.css` for an existing one.
- Glow, scanline, phosphor, or flicker effects. Legacy variables resolve to `none` / `transparent` on purpose.
- Changing the `.title-hero*` / `.slide--hero` rules during a typography retune — the title slide's pixel-perfect calibration depends on them.

## Checklist before shipping any UI change

Checks 1–5 read only the lines you ADDED, because older code already breaks these rules; leave that code alone. Run the whole block as ONE command, before you commit (it reads new files too and changes nothing):

```bash
added() {
  { git diff -U0 HEAD -- "$@"
    git ls-files -o --exclude-standard -- "$@" | grep -E '\.(tsx?|css)$' |
      while IFS= read -r f; do sed 's/^/+/' "$f"; done
  } | grep -E '^\+[^+]'
}
echo "1 sizes";   added src | grep -E "(fontSize|font-size) *[:=][^a-zA-Z]*[0-9]"
echo "2 derived"; added src | grep -E 'calc\(var\(--(slide-text|font-size)'
echo "3 hex";     added src/slides src/components src/styles/slides.css | grep -E '#[0-9a-fA-F]{3,8}\b'
echo "4 rgba";    added src/styles src/slides | grep -E 'rgba?\('
echo "5 units";   added src | grep -E -- '--terminal-|--vh-full|[0-9](vh|vw)\b'
echo "done"
```

1. Sizes, 2. derived sizes → nothing.
3. Hex → only SVG `fill`/`stroke` constants; in `slides.css` nothing (hex lives in `theme.css`).
4. `rgba()` → nothing (use `color-mix`).
5. Legacy tokens and viewport units → nothing inside a slide.
6. `bun run build` passes.
7. The slide is seen in `bun run dev`, every reveal, in both languages (`?lang=en`, `?lang=uk`). Use a real browser window about 1920 px wide: below 1200 px the old `@media (max-width: …)` blocks in `slides.css` change some slides inside the stage, the timeline most of all, and a tool that reports `window.innerWidth: 0` triggers all of them.

## Pre-edit modification checklist (run before touching any slide)

The fixed 1920×1080 stage gives every slide a hard ceiling. Before adding
content to an existing slide, walk this list:

1. **Count existing elements** on the slide (heading, bullets, code lines,
   images). Compare against the density guide in
   [references/full-spec.md §4a](references/full-spec.md). If you are at or
   over the limit, **split the slide** before adding anything.
2. **Adding an image?** Below the heading a body slide has 1680×740 stage px.
   Put the image in a column of a `minHeight: 0` flex row with
   `maxHeight: '100%'` (`AgentExampleSlide.tsx`). Do not use `.image-slide` or
   `var(--vh-full)`: they follow the window, not the stage.
3. After **any** edit, confirm the slide still fits the 1920×1080 stage at
   real desktop dimensions. The `transform: scale(...)` stage shrinks
   uniformly, so anything that overflows at 1920×1080 will overflow at any
   other viewport too.
4. **Proactively split rather than tighten typography.** Splitting is
   reversible; introducing a new font size violates the 2–3 sizes rule and
   poisons the rest of the deck.

---

## Adding or editing a slide

- Compose `SectionHeader`, `SlideItem`, `Code`, `Emphasis`, `Quote`, `SlideLink` from `src/components/SlideElements.tsx`. The slide title itself is a raw `<h2>` (full-spec §3), which the CSS positions; below it do not use raw HTML headings or lists.
- Use `CodeBlock` from `src/components/CodeBlock.tsx` for code panels. Do not set `fontSize` on it — it already reads `var(--slide-text-code)`.
- If content overflows, split into two slides in `src/slides/index.ts` or trim copy. Never introduce a new font size.
- Register new slides in `src/slides/index.ts` (the `slides` array). `src/App.tsx` just renders `<Presentation slides={slides} />`.
- **Custom list markers**: if a slide can't use `SlideItem` (needs its own layout), match `SlideItem`'s convention — `>` chevron in `var(--dou-magenta)` as a `::before` pseudo-element. Do not use bullet dots (•) or emoji markers.

## Deep reference

- [references/full-spec.md](references/full-spec.md) — complete palette, typography, layout patterns, chrome rules, do/don'ts
- [references/cohesive-chrome.md](references/cohesive-chrome.md) — body-slide chrome composition, random sonar pool + framing, badge placement tokens
- [references/animation-feelings.md](references/animation-feelings.md) — effect-to-feeling reference table (Techy/Futuristic, Editorial, Playful, …)
