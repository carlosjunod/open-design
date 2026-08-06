# EDUPRINT Design System

Reusable Open Design package for EDUPRINT, an educational printing and materials service. It is derived from the copied source project and keeps the original logo and complete design-system prototype as evidence.

## Product Overview

EDUPRINT helps primary and secondary students, families, and educators prepare books, guides, readings, and other educational materials. Its core digital surfaces are service discovery, file submission, production clarification, and order follow-up. The design system translates the clarity of a print counter into a friendly digital workflow without inventing prices or operational promises.

## Start here

1. Read `DESIGN.md` for principles and component rules.
2. Import `colors_and_type.css` for canonical tokens.
3. Open `preview/index.html` to review focused cards.
4. Open `ui_kits/app/index.html` to test the applied order workflow.

## Package contents

- `DESIGN.md` — product context, foundations, components, behavior, voice, and anti-patterns.
- `SKILL.md` — instructions for applying the system in future artifacts.
- `colors_and_type.css` — color, type, spacing, radius, shadow, and motion tokens.
- `assets/eduprint-logo.png` — preserved source logo.
- `examples/eduprint-design-system-source.html` — preserved full source prototype.
- `context/source-context.md` — original project handoff.
- `context/provenance.md` — evidence map and confidence notes.
- `preview/` — focused review cards and manifest.
- `ui_kits/app/` — applied responsive order-management interface.

No runtime icon or font files were present in the source, so `build/` and `fonts/` are intentionally omitted. Poppins falls back to Avenir Next and system UI.

## Source Context

`context/source-context.md` records the original Open Design handoff and copied-file inventory. `context/provenance.md` maps every source to the rules or assets it established. The untouched implementation reference is preserved at `examples/eduprint-design-system-source.html`.

## Preserved assets, fonts, and build artifacts

The source logo is preserved at `assets/eduprint-logo.png`. No font binaries or runtime icon artifacts were supplied, so the package does not create empty `fonts/` or `build/` directories. Poppins is referenced by family name with documented local/system fallbacks.

## Applied UI kit

`ui_kits/app/index.html` demonstrates service selection, file validation, request summary, feedback, and four-stage order tracking. Its README documents structure, source basis, and adaptation workflow.

## Preview cards

- `preview/colors-primary.html` — primary, neutral, and CMYK tokens.
- `preview/typography-specimens.html` — display, section, body, and mono specimens.
- `preview/spacing-tokens.html` — canonical spacing scale.
- `preview/radius-shadows.html` — radii and paper elevation.
- `preview/components-buttons.html` — actions, inputs, and status patterns.
- `preview/brand-assets.html` — preserved logo and usage notes.
- `preview/applied-ui.html` — embedded applied request and tracking kit.

## Review Workflow

Read the source context and provenance notes first, then review `DESIGN.md` and import `colors_and_type.css`. Inspect the preview cards in the order listed above before adapting the working kit. For a new surface, copy the interaction pattern rather than the sample content, keep the canonical tokens bound, and run the checklist in `SKILL.md`. Review brand-asset paths after moving files; the package intentionally uses relative references.

## Guardrails

Use navy for structure and actions. Use cyan, magenta, and yellow briefly and never add orange or a second pale blue. Keep one primary action per group, 44 px minimum touch targets, and visible focus states. Do not invent prices, turnaround times, or customer metrics.
