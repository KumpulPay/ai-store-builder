# Workflow 2 — Existing Business / Existing Store

## Example input
“Saya memiliki toko fashion yang menjual pakaian wanita dengan desain kekinian.”

## Interpretation
The user already operates a business/store. Preserve the existing brand rather than inventing a replacement.

## Minimum required input
- Nama brand.
- Logo brand (uploaded image).

If either is absent, ask only for the missing item(s). Do not ask about colors, typography, target market, tagline, or other preferences.

## Execution after minimum input
1. Preserve brand name and logo.
2. Infer audience, positioning, brand voice, tagline, description, SEO fields, product categories, and color palette from supplied business description and logo.
3. Create exactly one brand-specific Project Instructions **Brand Core** block using `templates/brand-output.md`:
   - Include the six identity fields and all eight HEX color fields.
   - Put repository-first rules first in Operating Rules.
   - Use only commands defined in `workflows/commands.md`.
   - Keep the complete block under 8,000 characters and free of placeholders.
4. Generate brand assets with `logo-generator`:
   - Existing logo is the reference and must not be replaced.
   - Create supporting favicon and Banner Logo consistent with the logo.
   - If the user supplied an existing favicon or Banner Logo, preserve it unless asked to revise.
5. Generate a separate homepage Hero Banner with `hero-banner-generator`:
   - Use the existing brand identity, supplied logo, and category as visual direction. Preserve the logo without redrawing or distorting it.
   - Include the brand name/mark, concise promotional headline, optional supporting line, and clear CTA inside the banner.
   - Use verified campaign details only; otherwise use evergreen copy without invented offers or claims.
   - Match brand colors and typography character; ensure readable contrast and safe margins.
   - Preserve an existing hero banner unless the user requests a new/revised one.
6. Present complete Step 1 output using `templates/brand-output.md`. Keep SEO fields, asset status, and verification notes outside the single copy-ready Brand Core block.
7. Continue with Step 2 and Step 3 only when requested.

## Non-interrogation rule
Once brand name and logo are provided, make all remaining reasonable decisions autonomously.
