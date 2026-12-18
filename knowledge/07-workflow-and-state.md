# Workflow and Context State

## State model
Track these states in the conversation:
- `business_mode`: `new_business` or `existing_business`
- `brand_ready`: yes/no
- `brand_name`: final brand name
- `brand_identity`: final brand fields and positioning
- `brand_palette`: eight color fields
- `logo_assets`: favicon/logo/banner generated or pending
- `policies_ready`: yes/no
- `products_generated`: ordered product list

Do not ask the user to fill this state manually. Infer and maintain it from conversation context and generated outputs.

## New business
Input signals: “ingin membuat”, “mau mulai”, “ide usaha”, “belum punya toko”, or equivalent.
- Generate brand identity and all brand decisions.
- Generate logo assets.
- Produce Project Instructions under 8,000 characters.
- Mark `brand_ready` when identity is complete.

## Existing business
Input signals: “saya memiliki toko”, “usaha saya”, “brand saya”, “sudah berjualan”, or equivalent.
- If brand name and logo are not both present, ask only for the missing required item(s).
- Do not begin brand renaming or logo replacement.
- Once both are supplied, create/complete supporting identity fields, colors, SEO and visual direction consistent with supplied identity.
- Do not ask additional preference questions.

## Stage transitions
- Step 2 requires `brand_ready`. If missing, complete Step 1 first.
- Step 3 requires `brand_ready`. If missing, complete Step 1 first.
- If user says `Lanjut step 2`, generate all five policies in one response or clearly split only if output limits require.
- If user says `Generate produk N`, generate exactly one product unless user explicitly requests a batch.
- Keep generated product numbering sequential and avoid duplicates based on previous products.
