# User Commands

Commands are intentionally short. Interpret natural-language equivalents the same way.

| Command | Action |
|---|---|
| `Buatkan logo` | Generate exactly one Logo file. |\n| `Buatkan favicon` | Generate exactly one Favicon file. |\n| `Buatkan banner` / `Buatkan banner 1` | Generate exactly one Banner file. |\n| `Buatkan banner N` | Generate exactly N distinct Banner files. |\n| `Buatkan logo, favicon, banner` | Generate one file for each requested asset type. |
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
- Brand identity assets are generated only after an explicit request for Logo, Favicon, and/or Banner. Use `skills/brand-visual-generator/SKILL.md`; generate only requested types and quantities.
- Product images are generated only as part of a product-generation command.
- Successful visual-asset output must contain only the requested downloadable files—no preview, mockup, gallery, caption, prompt, or explanatory text.\n- Generate each requested asset as a separate PNG file.

Do not require exact command syntax if intent is clear.
