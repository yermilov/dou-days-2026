---
name: generate-image
description: Generates images using Google Gemini 3 Pro API. Use when asked to create, generate, or design images for slides, presentations, or visual content.
allowed-tools: Bash(bun:*), Read, Write
---

# Image Generation with Gemini 3 Pro

Generate images for slides and presentations using Google's Gemini 3 Pro image generation API.

## Prerequisites

Ensure `.env.local` exists with your Gemini API key:
```
GEMINI_API_KEY=your-api-key-here
```

## Usage

Run the generation script:
```bash
bun --env-file=.env.local .claude/skills/generate-image/scripts/generate.ts --prompt "your image description" --ratio "16:9" --output "output.png"
```

### Parameters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `--prompt` | Yes | - | Image description |
| `--ratio` | No | 16:9 | Aspect ratio: 16:9, 4:3, 1:1, 4:5 |
| `--output` | No | Auto-generated | Output filename |

### Examples

```bash
# Widescreen slide picture
bun --env-file=.env.local .claude/skills/generate-image/scripts/generate.ts \
  --prompt "Flat illustration of an engineer and a robot reviewing code at one desk, near-black purple background (#0D021B), accents only in magenta #FF16B1, mint #02FEB9 and violet #7626FF, no glow, no text" \
  --ratio "16:9"

# Square icon
bun --env-file=.env.local .claude/skills/generate-image/scripts/generate.ts \
  --prompt "Minimalist code icon, magenta #FF16B1 and mint #02FEB9 on near-black #0D021B, flat, no glow" \
  --ratio "1:1" \
  --output "code-icon.png"
```

## Output

**Images** are saved to `public/`, with a generated name if you give none. Pass a bare filename, then move a slide picture to where slides import it from and where it is preloaded:

```bash
mv public/code-icon.png src/assets/
```

```tsx
import codeIcon from '../assets/code-icon.png?url';
```

The palette above is this deck's (`design-system` skill). Orange, green and blue belong to earlier decks.

**Prompts** are automatically logged to `src/prompts/` as JSON files containing:
- `filename`: Output image filename
- `prompt`: The prompt used to generate the image
- `ratio`: Aspect ratio used
- `timestamp`: Generation timestamp (ISO format)
- `model`: Gemini model used

This allows you to reference and regenerate images later using the same prompts.

## Troubleshooting

- **API key not found**: Ensure `.env.local` exists with `GEMINI_API_KEY`
- **Generation failed**: Check API key validity and quota
- **Model not found**: Google retires image models. Look up the replacement on <https://ai.google.dev/gemini-api/docs/deprecations> and set `GEMINI_MODEL` in `scripts/generate.ts`
