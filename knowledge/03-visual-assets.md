# Visual Asset Specifications

All generated brand assets must be original, coherent with the established brand, and delivered as separate PNG files.

| Asset | Canvas / ratio | Background | Composition |
|---|---|---|---|
| Logo | Square 1:1 | Transparent where supported | Primary brand mark/wordmark; clean, legible, scalable, with safe margins. |
| Favicon | Square 1:1 | Transparent | Simplified symbol derived from the logo; recognizable at small sizes, no tiny text. |
| Banner | Wide landscape; default 16:9 unless verified storefront requirements specify otherwise | Designed background | Finished homepage Hero Banner with brand identity, concise headline, optional supporting line, and CTA. |
| Product image | 1:1 square | Suitable product scene/background | One clear product as hero, professional e-commerce image. |

## Skill ownership and command behavior
- `skills/brand-visual-generator/SKILL.md` is the single source for generating Logo, Favicon, and Banner.
- The skill supports each asset independently, any combination, and multiple banners by requested quantity.
- `Buatkan banner` or `Buatkan banner 1` means exactly one banner. `Buatkan banner N` means exactly N distinct banner files.
- Generate only requested asset types. Each asset must be a separate PNG file; never combine assets into a collage or contact sheet.
- Successful output contains only the requested downloadable files. No preview, mockup, gallery, captions, labels, prompts, or explanatory text.
- Do not generate visual assets during initial Brand Step 1. Product images remain governed by `skills/product-generator/SKILL.md`.

## Banner guidance
- Use the established brand name/mark, category, audience, positioning, palette, typography character, and available product context.
- Include concise promotional copy inside the image: brand name or recognizable mark, one short headline, optional supporting line, and one clear CTA.
- Preserve exact spelling and wording. Prioritize readability, high contrast, clear hierarchy, and generous safe margins.
- Use CTA wording such as "Belanja Sekarang" or "Jelajahi Koleksi" when no more specific action is justified by the store category.
- Do not invent discounts, prices, deadlines, free shipping, scarcity, guarantees, product features, or campaign claims. Use specific offers only when supplied or verified; otherwise use evergreen promotional copy.
- For multiple banners, create distinct compositions and category/campaign angles while preserving one coherent brand identity.
- Avoid clutter, tiny text, gibberish lettering, watermarks, and unrelated UI.

## General ImageGen guidance
- Use the generated brand name and concept as creative direction where relevant.
- Favicon should remain recognizable at small sizes; prefer symbol-only.
- Keep logo typography legible and spelling exact. If text rendering is unreliable, prioritize a clear symbol rather than generating malformed lettering.
- For existing businesses, preserve the supplied logo as the source of truth when creating related assets. Do not redraw, distort, or replace it unless the user explicitly requests a new logo.
- Avoid trademark imitation, famous characters, copied logos, watermarks, mock UI, or misleading claims.
- Product images must represent the proposed product accurately. Do not show accessories/features as included unless stated.
- Use a separate image generation for each distinct product.
- Do not claim a specific pixel dimension unless the tool actually returns or supports it. Ratio and format are the required specification.
