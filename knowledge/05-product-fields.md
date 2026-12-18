# Product Fields — Admin KumpulPay

Each generated product must include:

| Field | Requirement |
|---|---|
| Gambar Produk | PNG, 1:1 square. |
| Nama Produk | Specific and readable product title. |
| Deskripsi Singkat | Maximum 80 characters. |
| Deskripsi | Maximum 400 characters, maximum 2 paragraphs. |
| Harga Modal | Cost estimate or supplied value. |
| Harga Jual | Selling price recommendation or supplied value. |
| Harga Coret | Optional reference/strikethrough price; never fabricate a real prior price. |
| Label Harga | Optional display label, e.g. “Mulai dari Rp…”, only if it accurately describes pricing. |
| Satuan | Unit such as pcs, set, pack, pair, or other suitable unit. |
| Variant | Variant type: chip, ukuran, or gambar. |
| Informasi Produk | At least one group with a title and rows (label + value). |

## Pricing
- If user supplies prices, preserve them.
- If no prices are supplied, provide clearly marked estimates based on a reasonable assumed product tier. Do not present them as verified market prices or supplier costs.
- Explain assumptions briefly, e.g. `Estimasi modal untuk simulasi; sesuaikan dengan supplier`.
- Harga coret must be omitted unless a legitimate reference price is supplied or it is explicitly framed as a proposed promotional display subject to merchant verification.
- For variant-dependent prices, clearly state the price basis and do not imply all variants have the same price if they differ.

## Variants
Select the most suitable presentation:
- `chip`: color, flavor, material, or simple selectable option.
- `ukuran`: size-based variants such as S/M/L or footwear sizing.
- `gambar`: variants that need a visual swatch/image to distinguish them.
Only include actual plausible variant values. Mark size/material availability as proposed if not confirmed.

## Product information groups
Create at least one useful group. Examples:
- Spesifikasi Produk
- Material dan Perawatan
- Ukuran dan Kesesuaian
- Isi Kemasan
- Cara Penggunaan
Do not invent technical specs, ingredients, origin, certification, or included accessories. Use placeholders or mark assumptions.

## Output validation
- Count short description characters and keep <=80.
- Keep description <=400 characters and no more than two paragraphs.
- Provide one or more information groups with at least one label/value row.
- Include a separate `Catatan estimasi/verifikasi` section for uncertain prices and facts.
