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

### D. Render the template without deviation
Treat `templates/brand-output.md` as the sole output schema for Step 1. Follow its **Format output final** section exactly:
1. **1. Data Brand — Admin KumpulPay**
2. **2. Brand Color — Admin KumpulPay**
3. **3. Project Instructions**

Rules:
- Render only those three sections, in that order.
- Preserve every field label, table column, row, and Brand Core heading from the template.
- Fill each field once at its defined location. Never add a duplicate summary, recap, alternate table, or repeated field.
- The Brand Core may repeat core identity values and the eight colors only because the template explicitly requires those values there. Do not repeat SEO fields or other values outside their designated location.
- Project Instructions must contain exactly one markdown fenced code block, with no explanatory text before or after it.
- Do not render the template's internal instructions or validation checklist.
- No opening/closing prose, extra title, fourth section, rationale, notes, asset status, image, image prompt, or visual asset list.
- If a requested field is unknown, make a conservative content decision where appropriate; do not invent factual business claims.

### E. Project Instructions / Brand Core
- Fill the exact Brand Core structure in the template.
- Include brand identity and all eight color values as required by that structure.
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
- Output matches the template's three-section final format exactly.
- All Data Brand fields are present once.
- All eight HEX colors are valid and appear in the table and Brand Core as required by the template.
- Project Instructions contain one complete Brand Core block, no placeholders, and are under 8,000 characters.
- No content outside the template's final output format.
- No image or unnecessary explanation is present in Step 1.
- New-business flow makes decisions autonomously.
- Existing-business flow preserves name and logo.
