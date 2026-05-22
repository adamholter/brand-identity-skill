---
name: brand-identity
description: "Build complete new brand identity systems from scratch: naming, palette, typography, logo/image generation, brand guide, and HTML showcase. Always use for inventing brands/assets."
metadata:
  short-description: Turn a brand brief into reusable identity assets
---

# Brand Identity System Builder

Creates a complete, opinionated brand identity for a new brand, including generated assets, a reusable branding skill document, and a live HTML showcase.

## Before Starting

Review the tools you plan to use for:

1. image generation
2. frontend implementation
3. browser or screenshot verification

If you already have existing brand systems in the same workspace, skim them first so you do not accidentally repeat their colors, typography, or layout habits.

## Core Philosophy

This skill should produce brands with personality. The goal is not random novelty. The goal is a system that feels distinct, alive, and usable.

Avoid:

- generic editorial minimalism
- cold neutral palettes with no accent color
- default-feeling fonts such as Inter, Roboto, or similar
- layouts that look like a placeholder design system

Avoid the opposite trap too. Personality is not visual noise. The system still needs clarity, contrast, and consistency.

## Step 1 - Brand Concept

Define the brand before generating anything:

- **Name:** distinctive and memorable
- **Tagline:** one punchy line
- **Personality:** 3-5 adjectives
- **Audience:** who this brand is for

## Step 2 - Visual Direction

Lock these in before asset generation:

- **Color palette:** at least 4 colors with one strong accent
- **Typography:** one display face and one body face
- **Logo concept:** short description of the mark
- **Icon set plan:** exactly 5-6 icons with a clear purpose for each

## Step 3 - Generate the Brand Reference Sheet

Generate a single reference image that includes:

- logo mark
- color palette swatches with hex labels
- one clean horizontal row of 5-6 flat icons
- headline and body type specimens
- any key patterns or textures

Prompt structure:

```text
Brand reference sheet for [BRAND NAME], a [personality adjectives] brand.
Clean white background. Grid layout showing:
- Logo mark: [describe logo]
- Color palette row: [list colors with hex values]
- FLAT DESIGN ICON ROW: exactly [N] flat vector-style icons in a single horizontal row,
  evenly spaced, each icon clearly separated, with NO text labels near the icons:
  [icon 1] | [icon 2] | [icon 3] | ...
- Headline font "[font name]" sample text, body font "[font name]" sample text
- [Any patterns or textures]
Professional brand style guide presentation. Icons must be visually distinct.
```

Use this image as the visual anchor for all following asset work.

## Step 4 - Extract, Upscale, And Clean Icons

For each icon:

1. Crop it cleanly with transparent padding when possible.
2. Regenerate or upscale if the crop is soft.
3. Remove any background if needed.

Record for each icon:

- file path or URL
- transparent or opaque background
- works on light, dark, or both
- intended use

## Step 5 - Generate Supporting Assets

Generate enough assets to support a complete brand page:

- hero background or texture
- light section pattern
- dark section pattern
- brand scene or image

Record for each asset:

- file path or URL
- background behavior
- suggested use

## Step 6 - Brand Skill Document

Produce a `[brand-name]-branding.md` file in this format:

````markdown
---
name: [brand-name]-branding
description: "[Brand Name] brand guidelines — colors, typography, logos, and assets. Only use when explicitly asked to apply [Brand Name] branding."
---

# [BRAND NAME] BRANDING SKILL

## Brand Philosophy
[3-5 sentences]

## Color Palette
```css
:root {
  --[prefix]-[name]: #XXXXXX;
}
```

## Typography
- **Display/Headlines:** [Font]
- **Body/UI:** [Font]

## Logo & Icon Assets
| Asset | Path | Notes |
|---|---|---|
| ... | ... | ... |

## Background & Texture Assets
| Asset | Path | Use |
|---|---|---|
| ... | ... | ... |

## Layout Patterns
[Hero, sections, footer, buttons]

## Generating Further Assets
[Starter prompts]

## Do Not
[5-7 concrete anti-patterns]
````

## Step 7 - HTML Brand Showcase

Create one HTML page with:

1. Hero
2. Color palette
3. Type specimen
4. Logo and icon set
5. Components
6. Stats block
7. Split text-image section
8. Footer

Use real generated assets or project-local files. Verify the page visually in a browser before calling it done.

## Deliverables Checklist

- [ ] Brand concept
- [ ] Visual direction
- [ ] Brand reference sheet
- [ ] Clean icon set
- [ ] Supporting assets
- [ ] `[brand-name]-branding.md`
- [ ] `brand-showcase.html`
- [ ] Browser verification
