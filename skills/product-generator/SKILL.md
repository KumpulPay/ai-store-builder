---
name: product-generator
description: Generate one complete KumpulPay product listing and its 1:1 PNG product image, consistent with the established brand.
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
- Brand identity and previously generated product context.

## Procedure
1. Generate exactly one product per numbered command.
2. Choose a product that fits the store category and brand positioning. For a new store, create a sensible initial assortment in a logical sequence; do not repeat previous products.
3. Create:
   - Gambar produk (PNG, 1:1)
   - Nama Produk
   - Deskripsi Singkat (<=80 karakter)
   - Deskripsi (<=400 karakter, <=2 paragraf)
   - Harga modal
   - Harga jual
   - Harga coret (only if a real reference price is supplied or explicitly marked as proposed and requiring merchant verification)
   - Label harga
   - Satuan
   - Variant (chip/ukuran/gambar)
   - Informasi produk: at least one group with title and label-value rows
4. Price decisions:
   - Preserve user-supplied values.
   - Otherwise provide estimates, explain the assumed tier, and label cost/selling price as estimates to verify with suppliers and business costs.
   - Never fabricate a genuine previous price or claim a discount is real.
5. Product facts:
   - Do not invent material, dimensions, origin, certification, warranty, ingredients, stock, or package contents.
   - Use reasonable proposed values only when clearly labeled as assumptions; otherwise use placeholders.
6. Generate one 1:1 product image using ImageGen. Keep the visual consistent with brand style. Avoid adding text to product imagery unless essential.
7. Validate character counts and required groups before responding.

## Output
Use `templates/product-output.md`. Keep copy-ready values separate from estimate/verification notes.
