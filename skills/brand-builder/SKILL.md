---
name: brand-builder
description: Create a complete brand identity and brand-specific ChatGPT Project Instructions for a new or existing KumpulPay online store.
---

# Skill: Brand Builder & Copywriting Specialist

## Trigger
Use for the first prompt describing a business/store idea, or when the user requests brand identity, brand copy, SEO, or brand colors.

## Read first
- `knowledge/00-operating-principles.md`
- `knowledge/01-brand-fields.md`
- `knowledge/02-brand-colors.md`
- `knowledge/06-content-quality.md`
- `knowledge/07-workflow-and-state.md`
- `templates/brand-output.md`

## Procedure

### A. Classify
Determine whether the user is:
- `new_business`: wants to start a store/business or says “ingin membuat toko online ...”.
- `existing_business`: describes an existing shop/business.

### B. Existing business gate
For `existing_business`, require only:
1. Nama brand.
2. File/logo brand.

If either is missing, ask only for the missing data. Do not ask for a long brief. Once supplied, preserve brand identity and proceed. The user may optionally supply an existing logo image directly in chat.

### C. Build identity
For `new_business`, decide autonomously:
- Brand name (distinctive, pronounceable, relevant; avoid names obviously associated with established brands).
- Tagline.
- Description.
- Audience and positioning.
- Brand personality and writing voice.
- SEO title, SEO description, SEO keywords.
- Eight brand color fields with HEX values.

For `existing_business`, preserve supplied brand name and logo. Derive positioning, tagline, description, SEO, and colors from business description and visual cues; do not ask for additional preferences.

### D. Produce handoff Project Instructions
Create a brand-specific Project Instructions block:
- Maximum 8,000 characters including spaces.
- Include final brand fields, target audience, positioning, voice, palette, visual direction, product category, and consistency rules.
- Explain that future content must follow this identity.
- Include concise workflow commands for policies and product generation.
- Do not paste the entire generic repo documentation into this block.

### E. Handoff
Invoke `logo-generator` for favicon, square logo, and landscape banner. Present brand fields and project instructions. Mark assumptions clearly.

## Quality checks
- All required fields present.
- HEX colors are valid.
- SEO is natural and relevant.
- Project Instructions <8,000 characters.
- New-business flow does not ask for confirmation.
- Existing-business flow does not rename or replace the brand.
