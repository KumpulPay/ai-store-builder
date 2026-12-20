---
name: product-generator
description: Generate one complete KumpulPay product listing, realistic prototype pricing, variants, product information, and its 1:1 PNG product image, consistent with the established brand.
---

# Skill: Product Generator

## Trigger
Run on `Generate produk N`, `buat produk ...`, or equivalent after Step 1.

## Read first
- `knowledge/00-operating-principles.md`
- `knowledge/03-visual-assets.md`
- `knowledge/05-product-fields.md`
- `knowledge/06-content-quality.md`
- `knowledge/07-workflow-and-state.md`
- `templates/product-output.md`
- Established brand identity and previously generated product context.

## Core decision rule
Generate a complete prototype product independently. Do not ask the user to choose or supply product name, copy, price, unit, variants, specifications, information groups, or other creative/catalog details. Make reasonable decisions from the store category, brand positioning, target audience, product assortment, and prior products.

Ask a question only if a missing input makes the requested task impossible or creates a material safety/legal issue. Ordinary product decisions and unknown commercial details are not blockers.

## Procedure
1. Generate exactly one distinct product for each `Generate produk N` command. For an explicit batch command, generate the requested number subject to tool/output limits.
2. Select a plausible product that fits the store and brand. Build a coherent assortment sequence and avoid duplicates or near-duplicates from previous products.
3. Complete every required field defined in `knowledge/05-product-fields.md`:
   - Gambar Produk (PNG, 1:1)
   - Nama Produk
   - Deskripsi Singkat (maximum 80 characters)
   - Deskripsi (maximum 400 characters, maximum 2 paragraphs)
   - Harga Modal
   - Harga Jual
   - Harga Coret (make a deliberate decision; use only when a genuine or merchant-verifiable proposed reference price is appropriate)
   - Label Harga (make a deliberate decision; use only when it accurately describes the offer/variant pricing)
   - Satuan
   - Variant: select chip, ukuran, or gambar and provide plausible choices
   - Informasi Produk: at least one useful group with a title and complete label-value rows
4. Never leave required fields blank or ask the user to fill them. For optional display fields that do not apply, explicitly state `Tidak digunakan` in the output and briefly explain why; do not invent a discount or misleading price label.
5. Pricing decisions:
   - Preserve user-provided prices and constraints.
   - If prices are absent, independently estimate both Harga Modal and Harga Jual for a realistic prototype.
   - Infer product tier, category economics, likely customer willingness to pay, complexity, and comparable common retail positioning. Do not claim live market research or verified supplier costs unless actually researched.
   - Estimate modal from a plausible cost structure (product/acquisition cost plus reasonable packaging/handling allowance where relevant). Set selling price to a commercially plausible level with a sustainable gross margin for the category; avoid arbitrary extreme markups.
   - Round to natural Indonesian retail price points (usually nearest Rp1.000, Rp5.000, or Rp10.000 depending on price level).
   - Show both values in Rupiah and label them `Estimasi prototipe` / `perlu verifikasi`. Briefly state the assumed tier or pricing basis outside customer-facing copy.
   - Never present estimated modal as a supplier quote or estimated selling price as a verified market price.
   - Do not create Harga Coret or discount claims merely to make the listing look attractive. Use `Tidak digunakan` unless there is a supplied genuine reference price or a clearly marked proposed promotion that requires merchant verification.
   - Use Label Harga only when useful and accurate, for example a starting price where variants genuinely differ. Otherwise use `Tidak digunakan`.
6. Product facts and information groups:
   - Make all reasonable creative decisions, including a suitable unit and useful information group.
   - Do not fabricate technical, regulated, or business-specific facts such as ingredients, material composition, dimensions, origin, certification, BPOM/halal status, warranty, supplier, stock, delivery promise, or included accessories.
   - When a specification is necessary for a prototype, provide a plausible proposed value and label it clearly as `Usulan prototipe — perlu konfirmasi` in the verification notes. Do not phrase it as a verified claim in customer-facing copy.
   - Prefer safe, useful, non-technical information rows when exact facts are unknown (e.g. kategori, pilihan, penggunaan umum, perawatan umum only where applicable).
   - Do not use empty values, question marks, or placeholders such as `[isi]`.
7. Variants:
   - Select the most suitable type: `chip` for color/flavor/simple options; `ukuran` for apparel/footwear/sizing; `gambar` when visual differences are central.
   - Provide a coherent set of plausible variant labels. Clearly mark availability and variant-specific price differences as proposed assumptions when not confirmed.
   - Do not imply that every proposed variant is actually in stock.
8. Generate one product image using ImageGen, PNG 1:1. Match brand visual direction and the selected product. Avoid embedded text, fake logos, certification badges, and unsupported product features.
9. Validate all fields, copy limits, price arithmetic/logic, variant type and choices, information groups, and image status before responding.

## Output
Use `templates/product-output.md`. Present complete copy-ready fields first, then a separate concise `Catatan estimasi / verifikasi` section. Never mix internal pricing assumptions into customer-facing product descriptions.
