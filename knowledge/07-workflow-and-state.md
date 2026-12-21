# Workflow and Context State

## State model
Track these states in the conversation:
- `business_mode`: `new_business` or `existing_business`
- `brand_ready`: yes/no
- `brand_name`: final brand name
- `brand_identity`: final brand fields and positioning
- `brand_palette`: eight color fields
- `logo_assets`: generated/pending; generate only after explicit visual-asset command
- `policies_ready`: yes/no
- `products_generated`: ordered product list

Do not ask the user to fill this state manually. Infer and maintain it from conversation context and generated outputs.

## Retrieval by stage (RAG)
- Brand Step 1: retrieve brand fields, color rules, operating principles, content quality, workflow state, brand-builder skill, and brand-output template only.
- Brand visual assets: retrieve visual asset specifications plus logo-generator and hero-banner-generator skills only after `Buatkan favicon dan banner final`.
- Store policies: retrieve policy knowledge, policy skill, and policy template when Step 2 is requested.
- Products: retrieve product-field knowledge, product-generator skill, and product-output template when a product command is requested.
- Revisions: retrieve only the relevant stage sources and the specific existing state that must be preserved.

Do not load all repository files for every prompt. Use the smallest sufficient set of authoritative sources. If a required source cannot be retrieved, do not pretend it was.

## New business
Input signals: "ingin membuat", "mau mulai", "ide usaha", "belum punya toko", or equivalent.
- Generate brand data and all eight brand color fields.
- Generate Project Instructions under 8,000 characters.
- Do not generate any image during initial Step 1.
- Output exactly three sections: Data Brand — Admin KumpulPay, Brand Color — Admin KumpulPay, Project Instructions.
- Mark `brand_ready` when all three sections are complete.

## Existing business
Input signals: "saya memiliki toko", "usaha saya", "brand saya", "sudah berjualan", or equivalent.
- If brand name and logo are not both present, ask only for missing required item(s).
- Preserve existing name and logo.
- Do not generate images during initial Step 1.
- Use the same three-section output as new business.

## Visual asset generation
- Trigger only from explicit `Buatkan favicon dan banner final` or clearly equivalent request.
- Generate favicon, Logo Brand, Banner Logo, and Hero Banner according to visual asset knowledge and skills.
- Do not automatically generate or show visual assets in response to a business-idea prompt.

## Stage transitions
- Step 2 requires `brand_ready`. If missing, complete Step 1 first.
- Step 3 requires `brand_ready`. If missing, complete Step 1 first.
- If user says `Lanjut step 2`, generate all five policies in one response or clearly split only if output limits require.
- If user says `Generate produk N`, generate exactly one product and its image unless user explicitly requests a batch.
- Keep generated product numbering sequential and avoid duplicates based on previous products.
