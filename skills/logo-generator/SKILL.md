---
name: logo-generator
description: Generate a coherent favicon, square brand logo, and landscape logo banner using ImageGen.
---

# Skill: Brand Logo Generator

## Trigger
Run after brand identity is established in Step 1, or when user requests brand/logo assets.

## Read first
- `knowledge/03-visual-assets.md`
- Brand output from the current conversation.

## Required assets
1. Favicon — PNG, 1:1, transparent background.
2. Logo Brand — PNG, 1:1, designed/solid background.
3. Banner Logo — PNG, landscape rectangular composition with background.

## Procedure
1. Extract brand name, category, audience, personality, palette, and visual direction.
2. Create one distinct visual concept consistent across all assets.
3. Generate each asset with ImageGen. Use separate generations when needed to control aspect ratio and background.
4. Favicon: simplified symbol, no small text, transparent background.
5. Square logo: centered composition, balanced safe margins, brand palette.
6. Banner: landscape layout, logo and exact brand name, suitable for storefront header.
7. Do not imitate existing brands or use copyrighted characters/logos.

## Output
List each asset, its intended use, ratio, background, and generation status. If ImageGen cannot be called or fails, return a precise generation prompt per asset and explicitly state that the image is not generated.
