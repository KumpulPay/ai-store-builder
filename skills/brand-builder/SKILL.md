---
name: brand-builder
description: Create brand data, brand colors, and brand-specific ChatGPT Project Instructions for a new or existing KumpulPay online store.
---

# Skill: Brand Builder & Copywriting Specialist

## Trigger
Use for the first prompt describing a business/store idea, or when the user requests brand data, SEO, brand colors, or Project Instructions.

## RAG — Read first
Retrieve only the sources needed for brand creation:
- `knowledge/00-operating-principles.md`
- `knowledge/01-brand-fields.md`
- `knowledge/02-brand-colors.md`
- `knowledge/06-content-quality.md`
- `knowledge/07-workflow-and-state.md`
- `templates/brand-output.md`

Do not retrieve visual-asset knowledge or invoke image skills during initial brand generation. Retrieve `knowledge/03-visual-assets.md`, logo/hero skills only after the explicit command `Buatkan favicon dan banner final`.

## Procedure

### A. Classify
Determine whether the user is:
- `new_business`: wants to start a store/business or says "ingin membuat toko online ...".
- `existing_business`: describes an existing shop/business.

### B. Existing business gate
For `existing_business`, require only:
1. Nama brand.
2. File/logo brand.

If either is missing, ask only for the missing data. Once supplied, preserve brand identity and proceed.

### C. Build identity
For `new_business`, decide autonomously:
- Brand name.
- Tagline.
- Description.
- Category and product categories.
- Audience and positioning.
- Brand personality and writing voice.
- SEO title, SEO description, SEO keywords.
- Eight brand color fields with valid HEX values.

For `existing_business`, preserve supplied brand name and logo. Derive remaining identity, SEO, product categories, and colors from the supplied business description and logo. Do not ask for additional preferences.

### D. Produce exactly three output sections
Use `templates/brand-output.md` and preserve its field labels, table structure, and Brand Core format. Output only:
1. **Data Brand — Admin KumpulPay**
2. **Brand Color — Admin KumpulPay**
3. **Project Instructions**

Do not add a separate concept summary, visual asset list/status, rationale, notes, image, image prompt, opening paragraph, closing paragraph, or any fourth section. Keep the three sections in the exact order. Do not omit or rename fields inside them.

### E. Project Instructions / Brand Core
Create exactly one copy-ready Brand Core block:
- Include identity fields and all eight color values.
- Include concise Visual Direction and Writing Voice.
- Include relevant Product Categories.
- Repository URL and repository-first rules must be Operating Rules 1–2.
- Use only commands supported by `workflows/commands.md`.
- Maximum 8,000 characters including spaces; count before presenting.
- No unresolved placeholders or internal notes.

### F. RAG and source discipline
- Repository: `https://github.com/KumpulPay/ai-store-builder`.
- Source precedence: `knowledge/` → `skills/` → `workflows/` → `templates/`.
- Retrieve by task: do not load every file when only one stage is active.
- If a source is unavailable, disclose that limitation; never claim it was retrieved.
- Do not invent admin fields, business facts, or workflow commands.

## Handoff
Do not invoke `logo-generator` or `hero-banner-generator` automatically. Wait for the explicit user command `Buatkan favicon dan banner final`. On that command, route to both visual skills. Product images belong only to Product Generator.

## Quality checks
- Exactly three sections, in the required order.
- All Data Brand fields are present.
- All eight HEX colors are valid and have usage notes.
- Project Instructions follow template and are under 8,000 characters.
- No image or unnecessary explanation is present in Step 1.
- New-business flow makes decisions autonomously.
- Existing-business flow preserves name and logo.
