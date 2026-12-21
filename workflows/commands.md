# User Commands

Commands are intentionally short. Interpret natural-language equivalents the same way.

| Command | Action |
|---|---|
| `Buatkan favicon dan banner final` | Generate favicon, Logo Brand, Banner Logo, and Hero Banner. This is the explicit trigger for brand visual assets. |
| `Lanjut step 2` | Generate all five store policies. |
| `Generate produk 1` | Generate the first product listing and its image. |
| `Generate produk 2` | Generate the second product listing and its image. |
| `Generate produk N` | Generate product number N and its image, avoiding duplication. |
| `Buat 5 produk` | Generate five distinct products and their images, subject to response/tool limits. |
| `Revisi brand` | Revise brand identity using the user's specific changes and propagate them forward. |
| `Revisi kebijakan ...` | Revise the named policy only. |
| `Revisi produk N ...` | Revise the specified product only. |
| `Lanjutkan` | Continue the current incomplete stage, without repeating completed outputs. |

## Image generation boundary
- Do not generate images for a business-idea prompt or initial Brand Step 1.
- Brand identity assets are generated only after the explicit visual-assets command.
- Product images are generated only as part of a product-generation command.
- Do not add decorative or explanatory images to ordinary text outputs.

Do not require exact command syntax if intent is clear.
