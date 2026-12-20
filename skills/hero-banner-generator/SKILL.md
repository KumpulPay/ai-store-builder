---
name: hero-banner-generator
description: Generate a branded promotional banner for the homepage hero section of a KumpulPay independent online store, including brand identity, promotional copy, and CTA inside the image.
---

# Skill: Store Homepage Hero Banner Generator

## Trigger
Run after brand identity is established, as part of initial store visual assets, or when the user requests a homepage/hero banner. This skill is separate from `logo-generator`: it creates a promotional hero banner, not a logo lockup or brand header.

## Read first
- `knowledge/03-visual-assets.md`
- Current brand identity and palette.
- Available product/category information and any verified promotions from the conversation.

## Purpose
Create the main promotional visual displayed in the Hero Section of the store homepage. The finished banner must visibly communicate the brand, a relevant promotional message, and a clear CTA while remaining visually coherent with the store identity.

## Input and copywriting
1. Use the established brand name, logo/brand identity, category, audience, positioning, voice, and palette.
2. Write concise Indonesian promotional copy unless the brand's established language is different:
   - Brand name or recognizable brand mark.
   - One short headline focused on a real product/category benefit or shopping proposition.
   - Optional supporting line, kept brief.
   - One clear CTA, such as "Belanja Sekarang", "Jelajahi Koleksi", or a category-appropriate action.
3. Keep all text short enough to remain readable in a wide banner. Prioritize headline and CTA; omit the supporting line if the composition becomes crowded.
4. Do not invent discounts, prices, deadlines, free shipping, stock scarcity, guarantees, product features, or campaign claims. Only include a specific offer when it is explicitly supplied or verified in the current context.
5. If no campaign/offer is known, use evergreen promotional messaging that invites visitors to explore or shop the available category. Do not fabricate a sale.

## Composition rules
1. Generate one wide landscape composition. Use 16:9 as the default generation ratio unless a verified storefront specification or user-provided target ratio is available.
2. Include the brand name or supplied brand mark, promotional headline, and CTA as part of the designed image. Ensure the exact supplied wording and spelling are preserved.
3. Use the brand's established palette, typography character, visual personality, and positioning. Do not invent a conflicting visual identity.
4. Establish one clear focal subject representing the store's category. Use polished commercial art direction appropriate to the audience.
5. Build a clear visual hierarchy: brand identity, headline, supporting line (optional), then CTA. The CTA should be visually recognizable as an intentional action element, not ordinary body text.
6. Place text in a calm, low-detail area and the focal subject on the opposite side where practical. Maintain strong contrast and legibility.
7. Keep all essential text, brand marks, CTA, and focal subject within a central safe area. Leave sufficient edge margins to tolerate responsive cropping.
8. Avoid clutter, excessive props, collages, tiny text, decorative text, fake interface elements beyond the single designed CTA treatment, watermarks, and unsupported claims.
9. Do not add extra wording, misspell the brand, or generate gibberish text. If exact text rendering cannot be achieved reliably, simplify the copy rather than adding more text.
10. For existing businesses, preserve the supplied logo and brand identity. Do not redraw, reinterpret, or distort the existing logo.

## Generation
- Use ImageGen to create the finished banner as PNG.
- Generate a dedicated hero banner; do not reuse the square logo, Banner Logo, favicon, or product image.
- Include the exact final copy in the image-generation prompt, clearly separating brand name, headline, supporting line, and CTA.
- If the user asks for multiple distinct hero banners, generate each separately with a distinct campaign/category direction and its own grounded copy.
- Do not claim an exact pixel size unless the image tool explicitly supports and returns it.
- If ImageGen is unavailable or fails, provide the complete prompt and exact banner copy, and clearly state that the banner has not been generated.

## Output
Present:
- Asset: Hero Banner Beranda Toko.
- Intended placement: Hero Section pada halaman beranda toko.
- Format: PNG.
- Composition: wide landscape; default 16:9.
- Brand identity used.
- Exact promotional headline, optional supporting line, and CTA embedded in the artwork.
- Promotion basis: verified campaign or evergreen messaging.
- Generation status.

Do not present the Banner Logo as a substitute for this asset.
