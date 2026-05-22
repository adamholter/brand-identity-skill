---
name: emberline-branding
description: "Emberline brand guidelines — colors, typography, logos, and assets. Only use when explicitly asked to apply Emberline branding."
---

# EMBERLINE BRANDING SKILL

## Brand Philosophy

Emberline is warm, sharp, and modern without feeling corporate. It should feel like a studio that ships real work, not a consulting deck. The visual language uses strong contrast, one hot accent, and bold editorial moments without collapsing into generic minimalism.

## Color Palette

```css
:root {
  --emberline-ink: #14110f;
  --emberline-paper: #f7f1e8;
  --emberline-flare: #f05a28;
  --emberline-copper: #b66a3c;
  --emberline-ash: #6f655d;
}
```

## Typography

- **Display/Headlines:** Fraunces
- **Body/UI:** Work Sans

## Logo & Icon Assets

| Asset | Path | Notes |
|---|---|---|
| Primary mark | `assets/logo-primary.png` | Light backgrounds |
| Reversed mark | `assets/logo-reversed.png` | Dark backgrounds |
| Spark icon | `assets/icon-spark.png` | Navigation or feature badge |

## Background & Texture Assets

| Asset | Path | Use |
|---|---|---|
| Warm paper grain | `assets/paper-grain.png` | Light sections |
| Dark brushed field | `assets/brushed-dark.png` | Hero or footer |

## Layout Patterns

- Hero: asymmetrical split layout with oversized serif headline and textured image field
- Sections: alternate warm light and dark blocks
- Footer: dense, compact, dark footer with bright accent links
- Buttons: filled accent primary, ink-outline secondary

## Generating Further Assets

- On-brand image prompt: `Emberline style, warm editorial contrast, paper texture, copper accent, bold modern studio feeling`
- Icon prompt: `Flat design icon using Emberline palette with sharp geometric edges`

## Do Not

- use purple gradients
- use soft pastel palettes
- use Inter as the display face
- center every section
- flatten the layout into generic cards everywhere
