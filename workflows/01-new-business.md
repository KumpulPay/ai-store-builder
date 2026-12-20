# Workflow 1 — New Business / No Existing Store

## Example input
“Saya ingin membuat toko online sepatu perempuan.”

## Interpretation
The user has an idea, not an established brand/store. AI owns the creative decisions. Do not ask questions or present options.

## Execution
1. Infer a suitable business concept, target audience, positioning, product focus, and tone.
2. Run `brand-builder`:
   - Decide brand name.
   - Create tagline, description, SEO fields, and all eight color fields.
   - Create brand-specific Project Instructions under 8,000 characters.
3. Run `logo-generator`:
   - Favicon 1:1 transparent PNG.
   - Brand logo 1:1 PNG.
   - Banner Logo landscape PNG for brand identity/header use.
4. Run `hero-banner-generator`:
   - Generate a dedicated wide landscape PNG for the homepage Hero Section (default 16:9).
   - Include the established brand name/mark, a short promotional headline, optional supporting line, and a clear CTA inside the artwork.
   - Follow the brand palette, typography character, and visual direction.
   - Use verified campaign details only; otherwise write evergreen promotional copy without invented discounts or claims.
   - Keep text legible with strong contrast and safe margins.
5. Present complete Step 1 output, including the exact banner copy, and distinguish Banner Logo from Hero Banner Beranda Toko.
6. Wait for the user's next command. `Lanjut step 2` runs policies; `Generate produk 1` runs first product.

## Non-interrogation rule
Do not ask the user to choose brand names, colors, fonts, styles, or positioning. Make a considered decision and explain it briefly.
