---
name: brand-visual-generator
description: Generate one or more brand visual assets—logo, favicon, and/or homepage banners—with strict file-only output.
---

# Skill: Brand Visual Generator

## Trigger and commands
Run only when the user explicitly requests one or more brand visual assets. This skill replaces the former `logo-generator` and `hero-banner-generator` skills.

Support natural-language commands, including:
- `Buatkan logo`
- `Buatkan favicon`
- `Buatkan banner` or `Buatkan banner 1` — generate one banner.
- `Buatkan banner N` — generate exactly N distinct banners, where N is the requested positive integer.
- `Buatkan logo, favicon, banner` — generate one of each requested asset.
- Any combination or partial request, such as `buatkan logo dan favicon`.

Interpret the requested asset names and quantities literally. Do not generate an asset that was not requested. If quantity is omitted, generate one. If the request is ambiguous about asset type or quantity, ask only one concise clarification before generating.

## Read first
- `knowledge/03-visual-assets.md`
- Current brand output and Brand Core.
- For an existing business, the original user-supplied logo/image if available.

## Asset specifications
1. **Logo:** PNG, square 1:1, transparent background where supported. Create a distinctive primary brand mark/wordmark aligned with the established name, positioning, audience, palette, and visual direction. Keep proportions and typography clean, legible, and scalable.
2. **Favicon:** PNG, square 1:1, transparent background. Create a simplified symbol derived from the brand logo; prioritize recognition at small sizes. Avoid small text and fine detail.
3. **Banner:** PNG, wide landscape, default 16:9 unless a verified storefront specification or user-provided ratio overrides it. Create a finished homepage Hero Banner, not a logo-only header. Include brand name or recognizable mark, a concise category-relevant headline, optional short supporting line, and one clear CTA. Use evergreen copy unless a real promotion is supplied or verified.

## Generation rules
- Generate only requested asset types and exactly the requested quantity.
- Generate each requested asset as its own file. Do not combine different assets into a collage, contact sheet, sprite sheet, or single multi-panel image.
- For multiple banners, generate exactly N distinct compositions. Vary the visual concept, focal subject, and/or campaign angle while retaining one coherent brand identity. Do not create duplicate or near-duplicate outputs.
- Generate logo and favicon as separate files, even when requested together. The favicon must be a simplified derivative of the logo, not a second full logo.
- Use the same established brand identity and palette across all files.
- For existing businesses, preserve the supplied logo as the source of truth. Do not redraw, reinterpret, distort, or replace it when generating favicon or banner. If the user explicitly asks to redesign/create a new logo, treat that as authorization to create a new logo direction.
- Never imitate third-party trademarks, copy existing logos, or use copyrighted characters.
- Banner copy must not invent discounts, prices, deadlines, free shipping, scarcity, guarantees, product features, or campaign claims. If no offer is verified, use evergreen messaging.
- Avoid watermarks, mockups, UI frames, product collages, extra decorative text, gibberish lettering, and unrelated imagery.
- Keep essential elements within safe margins. Preserve exact brand spelling and requested copy.
- Use ImageGen. Generate separate outputs with the required aspect ratio and background treatment; do not use a single image to represent multiple requested files.

## Strict output contract
On successful generation, return **only the requested image files as downloadable file attachments**.

- No headings, labels, captions, descriptions, explanations, prompts, status text, bullet lists, or closing text.
- No inline image previews, galleries, carousels, contact sheets, mockups, or additional images.
- Do not include any file other than the exact requested assets.
- If several assets are requested, attach each requested file separately. The attachment itself is the only output.
- Never claim an asset exists unless ImageGen successfully generated it.
- If generation fails or a requested file cannot be delivered, do not fabricate a download or silently substitute another asset. State only the minimum failure notice needed to be truthful; do not present prompts or unrelated content.

## Final validation
Before delivery, verify internally:
- Asset type and quantity match the request exactly.
- Each asset is a separate PNG file.
- Logo and favicon are square; banner is wide landscape.
- The design follows the established brand identity.
- No unrequested asset, preview, mockup, or explanatory content is included.
