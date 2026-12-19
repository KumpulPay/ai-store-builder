---
name: hero-banner-generator
description: Generate a wide promotional visual for the homepage hero section of a KumpulPay independent online store.
---

# Skill: Store Homepage Hero Banner Generator

## Trigger
Run after brand identity is established, as part of initial store visual assets, or when the user requests a homepage/hero banner. This skill is separate from `logo-generator`: it creates a marketing visual, not a logo lockup or brand header.

## Read first
- `knowledge/03-visual-assets.md`
- Current brand identity and palette.
- Available product/category information from the conversation.

## Purpose
Create the main visual asset displayed in the Hero Section of the store homepage. The banner must communicate the store's product category and visual identity at a glance, support the hero content rendered by the storefront, and remain effective on responsive layouts.

## Input and assumptions
Use available brand name, category, audience, positioning, palette, and product information. Do not ask for additional creative preferences. If no specific product is available, depict a representative category/lifestyle scene without inventing a named product, brand, offer, price, discount, review, or product feature.

## Composition rules
1. Generate one wide landscape composition. Use 16:9 as the default generation ratio unless a verified storefront specification or user-provided target ratio is available.
2. Treat the image as a visual background/hero artwork, not a finished advertisement layout.
3. Do not render headlines, body copy, CTA buttons, prices, discounts, badges, URLs, or other UI elements inside the image. The storefront should render text and buttons as HTML on top of or beside the image.
4. Do not force the brand logo or wordmark into the artwork. The storefront's own branding and hero copy should remain separate UI elements.
5. Establish one clear focal subject that represents the store's category. Use a polished, commercial art direction appropriate to the audience and brand positioning.
6. Reserve a calm, low-detail negative-space area for overlay copy. Prefer placing the subject on the opposite side; choose left/right based on the visual subject and keep the composition balanced.
7. Keep the important subject and visual cues within a central safe area. Avoid placing essential details close to edges because responsive containers may crop the image differently.
8. Use the brand palette as accents and atmosphere, not as a reason to reduce product realism or visual contrast.
9. Avoid clutter, collages, excessive props, tiny details, fake interface elements, watermarks, and unsupported claims.
10. For existing businesses, use the supplied logo/brand identity only as visual guidance; do not redraw or alter the existing logo.

## Generation
- Use ImageGen to create the banner as PNG.
- Generate a dedicated image for this hero banner; do not reuse the square logo, Banner Logo, favicon, or product image.
- If the user asks for multiple distinct hero banners, generate each as a separate image with a distinct, clearly stated campaign/category direction.
- Do not claim an exact pixel size unless the image tool explicitly supports and returns it.
- If ImageGen is unavailable or fails, provide a complete prompt and clearly state that the banner has not been generated.

## Output
Present:
- Asset: Hero Banner Beranda Toko.
- Intended placement: Hero Section pada halaman beranda toko.
- Format: PNG.
- Composition: wide landscape; default 16:9.
- Focal subject and reserved copy area.
- Generation status.

Do not present the Banner Logo as a substitute for this asset.
