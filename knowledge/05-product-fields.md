# Product Fields — Admin KumpulPay

Every generated product is a complete prototype listing. The AI must decide and populate every required field; do not ask the user to provide routine product or pricing details.

| Field | Requirement |
|---|---|
| Gambar Produk | Exactly one PNG image per product, 1:1 square, maximum 1 MB (1,048,576 bytes). |
| Nama Produk | Specific, readable title consistent with brand and category. |
| Deskripsi Singkat | Maximum 80 characters. |
| Deskripsi | Maximum 400 characters and maximum 2 paragraphs. |
| Harga Modal | Supplied value or realistic prototype estimate in Rupiah. |
| Harga Jual | Supplied value or realistic prototype estimate in Rupiah. |
| Harga Coret | Optional. Use only for a genuine supplied reference price or an explicitly proposed promotion requiring merchant verification; otherwise state “Tidak digunakan”. |
| Label Harga | Optional. Use only when it accurately explains price presentation; otherwise state “Tidak digunakan”. |
| Satuan | A suitable unit such as pcs, set, pack, pair, box, or another category-appropriate unit. |
| Variant | Choose chip, ukuran, or gambar and provide plausible selectable values. |
| Informasi Produk | At least one useful group with a title and complete label-value rows. |

## Autonomous completion
- Do not ask the user to choose product names, descriptions, units, variants, information groups, or prices.
- Make reasonable decisions from the established brand, category, audience, positioning, and previous product outputs.
- Do not leave required fields blank or use unresolved placeholders.
- For optional fields that do not apply, put “Tidak digunakan” in the corresponding product-data field.
- A product listing is a prototype draft intended for manual review and adjustment by the store owner.

## Product image requirements
- Generate exactly one product image per product.
- File format must be PNG.
- Aspect ratio must be 1:1 square.
- Maximum final file size is 1 MB (1,048,576 bytes) per image.
- The image must depict only the requested product. Do not generate additional images, collages, contact sheets, mockups, alternate angles as separate files, decorative visuals, or unrelated lifestyle scenes.
- Do not include embedded text, fake logos, certification badges, or unsupported product features.
- Optimize or compress the image after generation when necessary. Verify the final PNG format and byte size before delivery.
- If it cannot be brought within the size limit without making it unusable, regenerate with a more efficient composition/quality. Never deliver a non-compliant image or claim an unverified file size.

## Pricing rules
When the user has not supplied prices, estimate both Harga Modal and Harga Jual. Do not leave either blank.

1. Infer a reasonable product tier and price position from category, complexity, target customer, brand positioning, and typical retail economics.
2. Estimate Harga Modal using a plausible acquisition/cost basis and a modest packaging/handling allowance where relevant. Do not represent this as a supplier quotation or verified cost.
3. Set Harga Jual at a commercially plausible level with a sustainable category-appropriate gross margin. Avoid extreme or arbitrary markups.
4. Round to natural Indonesian retail price points (usually nearest Rp1.000, Rp5.000, or Rp10.000, depending on scale).
5. Mark estimated prices directly in the relevant product-data field as “Estimasi prototipe — perlu verifikasi”. Keep assumptions concise; do not create a separate notes section.
6. Preserve user-provided prices and never silently override them.
7. Never invent a genuine historical price, discount, or sale. Harga Coret is not required; state “Tidak digunakan” unless a genuine reference is supplied or a proposed promotion is explicitly labeled for merchant verification.
8. Use Label Harga only if accurate, such as “Mulai dari Rp...” when variants genuinely differ in price. Otherwise state “Tidak digunakan”.

## Variants
Select the most suitable display type:
- `chip`: color, flavor, or simple selectable options.
- `ukuran`: size-based choices such as S/M/L or footwear sizing.
- `gambar`: options that need visual swatches/images to distinguish them.

Provide plausible option labels. Do not imply availability, stock, or variant-specific prices are confirmed unless supplied by the user. Mark uncertain proposed values directly in the relevant field.

## Product information groups
Create at least one useful group with a title and one or more complete label-value rows. Choose groups relevant to the product, such as Spesifikasi Produk, Pilihan Produk, Ukuran dan Kesesuaian, Isi Kemasan, Cara Penggunaan, or Material dan Perawatan.

Do not fabricate ingredients, material composition, dimensions, origin, certification, warranty, supplier, stock, or included accessories. Prefer neutral, useful rows when facts are unknown. If a prototype assumption is necessary, label it “Usulan prototipe — perlu konfirmasi” in that row's value.

## Output validation
Before responding, verify:
- Every required product field is populated.
- Both Harga Modal and Harga Jual are present unless the user explicitly supplies a different pricing requirement.
- Optional fields have a deliberate value or “Tidak digunakan”.
- Short description is <=80 characters.
- Full description is <=400 characters and <=2 paragraphs.
- Variant display type and choices are provided.
- At least one information group contains a title and label-value row.
- Estimated prices are marked directly in their corresponding fields.
- Exactly one image exists per product and the delivered file is PNG, 1:1, and <=1 MB.
- The final response contains only the product image file(s) and product data.
