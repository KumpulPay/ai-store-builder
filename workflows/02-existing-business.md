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
2. Infer audience, positioning, brand voice, tagline, description, SEO fields, and color palette from supplied business description and logo.
3. Create a brand-specific Project Instructions block under 8,000 characters.
4. Generate favicon/logo/banner only when appropriate:
   - Existing logo is the reference and must not be replaced.
   - Create supporting favicon/banner consistent with the logo.
   - If the user supplied an existing favicon/banner, preserve it unless asked to revise.
5. Continue with Step 2 and Step 3 only when requested.

## Non-interrogation rule
Once brand name and logo are provided, make all remaining reasonable decisions autonomously.
