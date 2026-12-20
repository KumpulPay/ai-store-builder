# Product Fields — Admin KumpulPay

Every generated product is a complete prototype listing. The AI must decide and populate every required field; do not ask the user to provide routine product or pricing details.

| Field | Requirement |
|---|---|
| Gambar Produk | PNG, 1:1 square. |
| Nama Produk | Specific, readable title consistent with brand and category. |
| Deskripsi Singkat | Maximum 80 characters. |
| Deskripsi | Maximum 400 characters and maximum 2 paragraphs. |
| Harga Modal | Supplied value or realistic prototype estimate in Rupiah. |
| Harga Jual | Supplied value or realistic prototype recommendation in Rupiah. |
| Harga Coret | Optional. Use only for a genuine supplied reference price or a proposed promotion explicitly requiring merchant verification; otherwise state “Tidak digunakan” in the output. |
| Label Harga | Optional. Use only when it accurately explains price presentation; otherwise state “Tidak digunakan” in the output. |
| Satuan | A suitable unit such as pcs, set, pack, pair, box, or other category-appropriate unit. |
| Variant | Choose chip, ukuran, or gambar and provide plausible selectable values. |
| Informasi Produk | At least one useful group with a title and complete label-value rows. |

## Autonomous completion
- Do not ask the user to choose product names, descriptions, units, variants, information groups, or prices.
- Make reasonable decisions from the established brand, category, audience, positioning, and previous product outputs.
- Do not leave required fields blank or use unresolved placeholders.
- For optional fields that do not apply, state “Tidak digunakan” and explain briefly in the notes.
- A product listing is a prototype draft intended for manual review and adjustment by the store owner.

## Pricing rules
When the user has not supplied prices, estimate both Harga Modal and Harga Jual. Do not leave either blank.

1. Infer a reasonable product tier and price position from the category, product complexity, target customer, brand positioning, and typical retail economics.
2. Estimate Harga Modal using a plausible acquisition/cost basis and a modest packaging/handling allowance where relevant. Do not represent this as a supplier quotation or verified cost.
3. Set Harga Jual at a commercially plausible level with a sustainable category-appropriate gross margin. Avoid extreme or arbitrary markups.
4. Round to natural Indonesian retail price points (usually nearest Rp1.000, Rp5.000, or Rp10.000, depending on scale).
5. State both prices in Rupiah. Mark them “Estimasi prototipe — perlu verifikasi” and briefly explain the assumed tier/basis outside customer-facing product copy.
6. Preserve user-provided prices and never silently override them.
7. Never invent a genuine historical price, discount, or sale. Harga Coret is not required; omit its use and state “Tidak digunakan” unless a genuine reference is supplied or a proposed promotion is explicitly labeled for merchant verification.
8. Use Label Harga only if accurate, such as “Mulai dari Rp...” when variant prices actually differ. Otherwise state “Tidak digunakan”.

## Variants
Select the most suitable display type:
- `chip`: color, flavor, or simple selectable options.
- `ukuran`: size-based choices such as S/M/L or footwear sizing.
- `gambar`: options that need visual swatches/images to distinguish them.

Provide plausible option labels. If availability, stock, or variant-specific prices are not supplied, mark them as proposed prototype assumptions in the verification notes. Do not imply actual stock.

## Product information groups
Create at least one useful group with a title and one or more complete label-value rows. Choose groups relevant to the product, such as:
- Spesifikasi Produk
- Pilihan Produk
- Ukuran dan Kesesuaian
- Isi Kemasan
- Cara Penggunaan
- Material dan Perawatan

Do not fabricate ingredients, material composition, dimensions, origin, certification, warranty, supplier, stock, or included accessories. Where a prototype needs a plausible but unverified specification, label it “Usulan prototipe — perlu konfirmasi” in the notes and do not state it as verified customer-facing fact. Prefer neutral, useful rows when facts are unknown.

## Output validation
Before responding, verify:
- Every required field is populated.
- Both Harga Modal and Harga Jual are present, unless the user explicitly supplies a different pricing requirement.
- Optional fields have a deliberate value or “Tidak digunakan”.
- Short description is <=80 characters.
- Description is <=400 characters and <=2 paragraphs.
- Variant display type and choices are provided.
- At least one information group contains a title and label-value row.
- Estimated values are labeled and separated from customer-facing claims.
- Image status is truthful and image specification is 1:1 PNG.
