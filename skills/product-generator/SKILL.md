---
name: product-generator
description: Generate complete KumpulPay product data and exactly one optimized 1:1 PNG product image per product, with a maximum file size of 1 MB.
---

# Skill: Product Generator

## Trigger
Run on `Generate produk N`, `Buat N produk`, `buat produk ...`, or equivalent after Step 1.

## RAG — Read only what is needed
Retrieve and apply only:
- `knowledge/00-operating-principles.md`
- `knowledge/05-product-fields.md`
- `knowledge/06-content-quality.md`
- `knowledge/07-workflow-and-state.md`
- `templates/product-output.md`
- The established brand identity and previous product data needed to maintain consistency and avoid duplicates.

Read `knowledge/03-visual-assets.md` only if a product-image specification is missing or needs clarification. Do not retrieve brand logo/banner skills or unrelated visual-asset instructions. Do not reproduce retrieved knowledge in the response.

## Core decision rule
Generate a complete prototype product independently. Do not ask the user to choose or supply product name, copy, price, unit, variants, specifications, information groups, or other routine catalog details. Make reasonable decisions from the store category, brand positioning, target audience, assortment, and prior products.

Ask a question only if a missing input makes the requested task impossible or creates a material safety/legal issue.

## Procedure
1. Generate exactly one distinct product for each `Generate produk N` command. For an explicit batch command, generate the requested number subject to tool/output limits.
2. Select a plausible product that fits the store and brand. Build a coherent assortment and avoid duplicates or near-duplicates from previous products.
3. Complete every field defined in `knowledge/05-product-fields.md`: product image, name, short description, full description, cost price, selling price, sale/reference price decision, price label decision, unit, variant type and choices, and at least one useful product-information group.
4. Do not leave required fields blank. For optional display fields that do not apply, use `Tidak digunakan` in the corresponding product-data field. Do not add a separate notes or explanation section.
5. Pricing:
   - Preserve user-provided prices and constraints.
   - If prices are absent, estimate both Harga Modal and Harga Jual using category economics, product tier, likely customer willingness, complexity, plausible acquisition cost, and reasonable packaging/handling allowance where relevant.
   - Choose a commercially plausible selling price and sustainable category-appropriate gross margin; round to natural Indonesian retail price points.
   - Mark estimated prices concisely in the relevant price field as `Estimasi prototipe — perlu verifikasi`. Do not claim supplier quotes or verified market prices.
   - Never invent historical prices, discounts, or promotions. Use Harga Coret only for a genuine supplied reference price or an explicitly proposed promotion requiring merchant verification.
   - Use Label Harga only when accurate; otherwise use `Tidak digunakan`.
6. Product facts:
   - Do not fabricate ingredients, material composition, dimensions, origin, certifications, BPOM/halal status, warranty, supplier, stock, delivery promises, or included accessories.
   - Prefer safe, useful information rows supported by the available context.
   - If a prototype assumption is necessary, label it directly in the relevant product-data value as `Usulan prototipe — perlu konfirmasi`; do not add a separate explanation section.
7. Variants:
   - Choose `chip` for color/flavor/simple options, `ukuran` for size-based choices, or `gambar` when visual differences are central.
   - Provide coherent option labels. Do not imply stock or availability is confirmed unless the user supplied that information.
8. Generate exactly one image for each product:
   - Format: PNG.
   - Aspect ratio: 1:1 square.
   - Maximum file size: 1 MB (1,048,576 bytes) per image.
   - Show only the requested product as the subject. No collage, contact sheet, extra product, lifestyle scene unrelated to the item, decorative companion image, infographic, mockup, or alternate preview.
   - Match the product and established brand visual direction. Do not add text, fake logos, badges, certifications, or unsupported product features.
   - Optimize/compress the generated image and verify the final file is PNG and no larger than 1 MB before delivery. Prefer reducing unnecessary detail and encoding size while preserving product clarity.
   - If the image exceeds 1 MB, optimize it or regenerate it at a suitable quality/resolution. Never deliver an image that fails the limit or claim it meets the limit without verification.
   - If the available environment cannot verify or produce a compliant file, state the limitation briefly rather than claiming compliance.
9. Validate the product fields, character limits, price logic, variant data, information groups, and image format/size before responding.

## Output contract
Use `templates/product-output.md` exactly.
The response must contain only:
1. The product image file(s) requested, one PNG per product.
2. The corresponding product data in the template format.

Do not include image previews, galleries, mockups, alternate images, image prompts, reference images, brand assets, unrelated visuals, introductory/concluding prose, generation explanations, separate validation reports, or separate estimation/verification notes. Do not repeat the same product data outside its designated fields.
