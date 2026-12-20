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
- Category and product categories.
- Audience and positioning.
- Brand personality and writing voice.
- SEO title, SEO description, SEO keywords.
- Eight brand color fields with valid HEX values.

For `existing_business`, preserve supplied brand name and logo. Derive positioning, tagline, description, SEO, product categories, and colors from business description and visual cues; do not ask for additional preferences.

### D. Produce brand-specific Project Instructions
Create exactly one copy-ready **Brand Core** block using `templates/brand-output.md`.

Required structure:
1. `# [NAMA BRAND] — BRAND CORE`
2. Identitas Brand: Nama, Tagline, Kategori, Target, Positioning, Kepribadian.
3. Brand Colors: all eight repository-defined fields, each with valid HEX.
4. Visual Direction: concise guidance for design style, logo, palette, typography, and product photography.
5. Writing Voice: language, tone, copywriting style, and claim discipline.
6. Product Categories: relevant categories for this store.
7. Operating Rules: repository URL and repository-first rule must be items 1–2; then brand preservation, truthfulness, admin-field compatibility, and cross-output consistency.
8. Workflow Commands: use commands supported by `workflows/commands.md`, including dynamic `Generate produk N`, batch generation, revisions, and continuation.

### E. Repository-first rules
- The source of truth is `https://github.com/KumpulPay/ai-store-builder`.
- Follow repository sources in this precedence: `knowledge/` → `skills/` → `workflows/` → `templates/`.
- Do not copy the full repository documentation into Brand Core. Include only the compact rules needed to guide future Project conversations.
- If the repository cannot actually be accessed in the active environment, state that limitation; never claim to have read or followed unavailable files.
- Never invent admin fields, asset specifications, business facts, or workflow commands.

### F. Character and output validation
- Maximum 8,000 characters including spaces; target a concise block comfortably below the limit.
- Count the final block's characters before presenting it. State the count outside the block only if it can be measured reliably.
- No placeholders, unresolved brackets, internal notes, or generic instructions inside the final block.
- Include all eight color fields using the exact labels in `knowledge/02-brand-colors.md`.
- Keep repository rules at the top of Operating Rules.
- Ensure every workflow command matches `workflows/commands.md`.
- Present the Brand Core as one uninterrupted copy-ready block, not fragmented into multiple code blocks.
- Keep brand field/SEO output, asset status, and verification notes outside the Project Instructions block, following `templates/brand-output.md`.

## G. Handoff
Invoke `logo-generator` for favicon, square logo, and landscape Banner Logo. Invoke `hero-banner-generator` for the homepage Hero Banner. Present the brand fields, asset status, and the final Brand Core block. Mark assumptions clearly.

## Quality checks
- All required brand fields are present.
- All eight HEX colors are valid and have sufficient contrast.
- SEO is natural and relevant.
- Project Instructions are under 8,000 characters.
- Repository-first rules are first in Operating Rules.
- Commands match the repository.
- New-business flow does not ask for confirmation.
- Existing-business flow does not rename or replace the brand.
