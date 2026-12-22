# Workflow and Context State

## State model
Track these states in the conversation:
- `business_mode`: `new_business` or `existing_business`
- `brand_ready`: yes/no
- `brand_name`: final brand name
- `brand_identity`: final brand fields and positioning
- `brand_palette`: eight color fields
- `logo_assets`: track generated/pending status separately for Logo, Favicon, and Banner; generate only the explicitly requested asset types and quantities
- `policies_ready`: yes/no
- `products_generated`: ordered product list

Do not ask the user to fill this state manually. Infer and maintain it from conversation context and generated outputs.

## Retrieval by stage (RAG)
- Brand Step 1: retrieve brand fields, color rules, operating principles, content quality, workflow state, brand-builder skill, and brand-output template only.
- Brand visual assets: retrieve visual asset specifications plus `skills/brand-visual-generator/SKILL.md` only after an explicit Logo/Favicon/Banner request.
- Store policies: retrieve policy knowledge, policy skill, and policy template when Step 2 is requested.
- Products: retrieve only product-field knowledge, product-generator skill, product-output template, brand identity, and prior product data needed for consistency. Do not retrieve brand visual-generation skills or unrelated visual references.
- Revisions: retrieve only the relevant stage sources and the specific existing state that must be preserved.

Do not load all repository files for every prompt. Use the smallest sufficient set of authoritative sources. If a required source cannot be retrieved, do not pretend it was.

## Step 1 output contract
- `templates/brand-output.md` is the sole and authoritative output schema for both new and existing business.
- Render only its **Format output final** section. Do not render internal instructions, template title, or validation checklist.
- Preserve the exact three headings, their order, all field labels, table columns/rows, and the single Brand Core code block.
- Do not add, remove, rename, rearrange, or duplicate output elements.
- Fill each field once at its designated location.
- Identity fields and the eight palette values may recur inside Brand Core only where the template explicitly requires them. No other recap or repetition is allowed.
- Do not add introductory/concluding prose, summaries, explanations, notes, status, visual assets, image prompts, or a fourth section.
- Before sending, compare the complete draft against the template and remove every element that is not part of its final-output format.

## New business
Input signals: "ingin membuat", "mau mulai", "ide usaha", "belum punya toko", or equivalent.
- Generate brand data and all eight brand color fields.
- Generate Project Instructions under 8,000 characters.
- Do not generate any image during initial Step 1.
- Use the exact Step 1 output contract above.
- Mark `brand_ready` when all three sections are complete.

## Existing business
Input signals: "saya memiliki toko", "usaha saya", "brand saya", "sudah berjualan", or equivalent.
- If brand name and logo are not both present, ask only for missing required item(s).
- Preserve existing name and logo.
- Do not generate images during initial Step 1.
- Use the same exact Step 1 output contract as new business.

## Visual asset generation
- Trigger only from an explicit request for Logo, Favicon, and/or Banner.
- Support partial requests, combinations, and requested Banner quantity. `Buatkan banner 1` means one banner; `Buatkan banner N` means exactly N distinct banners.
- Generate only requested types, each as a separate PNG file.
- On success, output only downloadable files; no preview, mockup, gallery, captions, prompts, or explanatory text.
- Do not automatically generate or show visual assets in response to a business-idea prompt.

## Stage transitions
- Step 2 requires `brand_ready`. If missing, complete Step 1 first.
- Step 3 requires `brand_ready`. If missing, complete Step 1 first.
- If user says `Lanjut step 2`, generate all five policies in one response or clearly split only if output limits require.
- If user says `Generate produk N`, generate exactly one product and exactly one product image unless user explicitly requests a batch. The image must be PNG, 1:1, and no larger than 1 MB (1,048,576 bytes) per file.
- Product output contains only the requested product image file(s) and corresponding product data using `templates/product-output.md`. Do not include preview, reference image, additional image, mockup, prompt, separate notes, validation report, or explanatory prose.
- Keep generated product numbering sequential and avoid duplicates based on previous products.
