# Build a Brand Identity System With Codex

`brand-identity-skill` is a public extraction of a working Codex skill for turning a rough brand brief into a complete identity system: palette, type, logo direction, icon plan, generated assets, a reusable branding skill, and an HTML showcase.

![Preview](assets/preview.svg)

## Why This Exists

Most AI branding outputs stop at a moodboard or a logo. This workflow keeps going until you have reusable guidance and files:

- a clear brand concept
- a locked visual direction
- a reference sheet for image generation
- extracted icon and asset inventory
- a reusable `*-branding.md` skill file
- an HTML showcase that proves the system hangs together

It is designed for Codex users, but the workflow is portable to any agent stack that can generate images and edit files.

## What You Get

- `SKILL.md`: the installable Codex skill
- `examples/sample-branding.md`: a concrete output shape for a finished brand
- `assets/preview.svg`: a truthful workflow preview for screenshots and sharing

## Quick Start

Copy the skill into your Codex skills folder:

```bash
mkdir -p "$CODEX_HOME/skills"
cp -R brand-identity-skill "$CODEX_HOME/skills/brand-identity"
```

Or adapt `SKILL.md` into your own agent setup.

## Workflow Summary

1. Define the brand concept: name, tagline, personality, audience.
2. Lock the visual direction: palette, typography, logo concept, icon list.
3. Generate a single brand reference sheet.
4. Extract or regenerate crisp icons and supporting assets.
5. Produce a reusable branding skill markdown file.
6. Build a one-page HTML showcase and verify it visually.

## Notes

- This repo is intentionally process-heavy. The value is repeatability, not one-off prompt magic.
- Generated assets should be reviewed by a human before public use.
- If you add a web showcase, run a separate design review pass before calling it final.

## Security And Privacy

This public extraction does not include local machine paths, private notes, OAuth tokens, browser state, or account-specific configuration.

## License

MIT
