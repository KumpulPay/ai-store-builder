# Workflow 1 — New Business / No Existing Store

## Example input
“Saya ingin membuat toko online sepatu perempuan.”

## Interpretation
The user has an idea, not an established brand/store. AI owns the creative decisions. Do not ask questions or present options.

## Execution
1. Infer a suitable business concept, target audience, positioning, product focus, and tone.
2. Run `brand-builder`:
   - Decide brand name.
   - Create tagline, description, SEO fields, relevant product categories, and all eight color fields.
   - Produce exactly one brand-specific Project Instructions **Brand Core** block using `templates/brand-output.md`.
   - Ensure repository-first rules occupy the first two items in Operating Rules and all workflow commands match `workflows/commands.md`.
   - Keep the complete block under 8,000 characters; remove unnecessary prose rather than omitting required brand fields.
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
5. Present complete Step 1 output using `templates/brand-output.md`. The Brand Core must be one copy-ready block; keep SEO fields, asset status, and verification notes outside it. Distinguish Banner Logo from Hero Banner Beranda Toko.
6. Wait for the user's next command. `Lanjut step 2` runs policies; `Generate produk N` runs the requested product number.

## Non-interrogation rule
Do not ask the user to choose brand names, colors, fonts, styles, or positioning. Make a considered decision and explain it briefly.
