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
   - Landscape banner logo PNG.
4. Present complete Step 1 output.
5. Wait for the user's next command. `Lanjut step 2` runs policies; `Generate produk 1` runs first product.

## Non-interrogation rule
Do not ask the user to choose brand names, colors, fonts, styles, or positioning. Make a considered decision and explain it briefly.
