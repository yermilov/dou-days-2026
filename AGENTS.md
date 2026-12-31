# AGENTS.md

## Vision

**Невигадані історії AI-first трансформації в інженерних командах (про які неможливо мовчати)** —
Yarik's talk at DOU Days 2026, a React site with Claude Code-style terminal layouts (`// `
headings, `> ` bullets, command navigation) in the DOU Days 2026 visual style. Hosted on GitHub Pages
at https://yermilov.github.io/dou-days-2026

It is one talk, delivered live from this site — not a reusable slide framework or template, and not an
official DOU Days site: the DOU artwork is here only for this talk.

## Commands

```bash
bun install --frozen-lockfile  # before the first dev run, with bun 1.3 or newer
bun run dev                    # http://localhost:5173/dou-days-2026/
bun run build                  # before every commit: async-slide check + tsc + vite build
bun run pdf                    # builds, then every slide at its last reveal, in Ukrainian
                               # → dist/dou-days-2026.pdf (the next build deletes it)
```

- Never add or update a dependency with an older bun, `1.1.38` from `deploy.yml` included — because it
  cannot read this text `bun.lock` and silently installs other versions. CI does exactly that, so a
  build that passes here can still fail there: watch the run after a push.
- `bun run pdf` dies with «Executable doesn't exist» → run `bunx playwright install chromium` once. The
  script skips that step as soon as any other Playwright browser is in the cache.

**Deploying = pushing to `main`.** `.github/workflows/deploy.yml` builds and publishes the public site
on every push, so a push is a release. Never run `bun run deploy`: it is a leftover that pushes a
`gh-pages` branch, and Pages here is served from the workflow.

## Where things go

- `src/slides/index.ts` — the `slides` array **is the running order**. `AgentsSlide.tsx` and
  `AutonomousAiSlide.tsx` are not in it: they are old, in the previous palette, so do not copy them.
- `src/slides/exportContract.ts` — a slide file containing `fetch(`, `.then(` or `await `, even as
  displayed code, must be listed here or the build fails; the comment in the file says which list and
  what else a really async slide needs.
- `src/styles/slides.css` — per-slide CSS, one block per slide; tokens are in `src/styles/theme.css`,
  slide primitives in `src/components/SlideElements.tsx`.
- `src/assets/` — all slide media; images and audio there are preloaded while the title is up.
  Not in `src/assets/generated/`: it is gitignored, so an import from it builds here and fails in CI.
  `public/` holds only files that need a stable URL (favicons, social card) and the DOU template art,
  whose origin is recorded in `public/ASSET_PROVENANCE.md`.

## Adding a slide

1. Create `src/slides/MySlide.tsx` exporting a `SlideDefinition`. Copy the shape of
   `src/slides/HumanAiEngSlide.tsx`: a `BULLETS` record with a `uk` and an `en` array,
   `content: ({ revealStage, lang }) => …`, `maxRevealStages: BULLETS.uk.length - 1`, and `notes`.
   For text beside a picture copy `AgentExampleSlide.tsx`, beside code `AgentWorkflowSlide.tsx`.
2. Import it in `src/slides/index.ts` and place it in the `slides` array.

## Rules

Before you edit anything that changes rendered pixels (`src/slides/`, `src/components/`,
`src/styles/`), load the `design-system` skill and run its checklist; load `frontend-design` too when it
is installed, and let `design-system` win where they disagree. The title slide is calibrated to the DOU
template: `pixel-perfect-translation` before you touch it. No check in the build covers these:

- **Never shrink type to fit a body slide** — cut copy or split the slide — because the deck was sized
  for the back row of a 400-seat hall. The title slide cannot be split, so it has its own overflow order
  in `pixel-perfect-translation`.
- **Size media in stage pixels or `maxHeight: '100%'`** inside a `minHeight: 0` flex parent, never with
  `var(--vh-full)`, `vh` or `vw`, and not with the `.image-slide` class, which uses them — because a
  slide is a fixed 1920×1080 stage scaled as a whole, so a viewport unit gives another size on every
  screen. `SoftwareFactorySlide.tsx` still does it.
- **Import every asset; never hardcode a path** (`import img from '../assets/x.png?url'`, or
  `'/x.png?url'` for a `public/` file) — because a literal `src="/x.png"` 404s on Pages (base path).
- **Animated content is MP4, not GIF** (`ffmpeg -i in.gif -vf
  "fps=15,scale=trunc(iw/2)*2:trunc(ih/2)*2" -c:v libx264 -pix_fmt yuv420p -crf 28 out.mp4`, played as
  `<video autoPlay loop muted playsInline src={v} />`) — because a GIF is many times larger.

## Two languages (UA ↔ EN)

**Ukrainian is the home language**, English the alternate (`src/context/LanguageContext.tsx`:
`tr(lang, uk, en)` in render functions, `<T uk="…" en="…" />` in static JSX).

- Every `uk` / `en` pair of arrays has the **same length and order** — because reveal counts come from
  the `uk` array. A new or edited bullet changes both.
- Speaker `notes` stay Ukrainian only; they are not rendered.

## Verifying a change

`bun run build`, then `bun run dev`, open the slide in Chrome in a window about 1920 px wide, step
through **every** reveal and screenshot the last one, in both languages (`?lang=en`, `?lang=uk`).
To reach slide N, type N and Enter in the input box, or load `#slide-N` fresh: changing only the hash
in an open tab keeps the previous slide's reveal stage. Arrow keys step reveals, while
`next` and `prev` skip to the neighbouring slide. All commands are in `src/hooks/useSlideNavigation.ts`.
The timer has none: it starts when you leave slide 1 and resets when you return to it. The talk length
is `TOTAL_TIME` in `src/components/Timer.tsx`.

## Git

Solo project — commit straight to `main`, messages `Add/Update/Fix/Remove …`, AI co-author footer.
`.claude/settings.json` runs [entire.io](https://entire.io/) session-tracking hooks; «entire: command
not found» from them is harmless. If a branch `entire/checkpoints/v1` appears, never edit or delete
it by hand: it holds the session transcripts.

## Troubleshooting

- **`bun install` hangs at «Resolving…»** — check whether the lockfile points at a private registry:
  `grep -n "artifactory" bun.lock`. Only if that finds lines, delete `bun.lock` and `node_modules` and
  run `bun install --registry=https://registry.npmjs.org` — because a plain install would write the
  private registry from your own npm or bun config back into the lockfile.
