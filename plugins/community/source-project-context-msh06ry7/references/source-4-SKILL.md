---
name: eduprint-design-system
description: Apply the EDUPRINT visual language to educational printing, materials, catalog, order, and service interfaces.
user-invocable: true
---

# EDUPRINT design-system skill

## What is inside

The package includes canonical foundations in `DESIGN.md`, reusable CSS in `colors_and_type.css`, preserved brand artwork in `assets/`, focused review cards in `preview/`, the full source example in `examples/`, and a working request-flow reference in `ui_kits/app/`.

## Source context

This system is derived from the Open Design project “Design system EDUPRINT”. Read `context/source-context.md` and `context/provenance.md` when provenance or confidence matters.

## When to use

Use this skill for EDUPRINT catalog, educational-material, printing-service, request, upload, order-progress, and operational interfaces. Do not use it as a generic education brand or for unrelated products.

## Design-system highlights

Navy structures the interface; cyan, magenta, and yellow are brief printing-derived signals. Poppins creates a friendly utilitarian voice. The 4/8 px rhythm, 8–12 px control radii, and explicit order states make service workflows calm and legible.

## How to use

### Required reads

Read `DESIGN.md` and `colors_and_type.css` completely before creating or editing an EDUPRINT artifact. For implementation examples, inspect `ui_kits/app/index.html`. Use `assets/eduprint-logo.png` rather than recreating the mark.

### Workflow

1. Identify the user's primary task and keep the interface centered on it.
2. Bind the canonical variables from `colors_and_type.css`; do not introduce alternate palette tokens.
3. Use white and cool gray as the canvas, navy for structure, and no more than two CMYK accents per viewport.
4. Build with an 8 px layout rhythm, 8–12 px control radii, and 44 px minimum targets.
5. Keep one solid primary action per action group and pair every state color with text.
6. Write direct, friendly Spanish with explicit next steps.
7. Verify responsive layout, keyboard focus, hover contrast, reduced motion, and empty/error/success states.

### Asset handling

Keep the logo proportional and on a light background with clear space. Do not recolor or add effects. Do not fabricate missing icons or fonts; use rounded line icons from the product runtime or accessible text labels.

### Completion checklist

- [ ] Canonical CSS tokens are used.
- [ ] No orange, pale sky blue, or gradients appear.
- [ ] No more than two CMYK accents appear in one viewport.
- [ ] Poppins/Avenir Next/system fallback stack is shipped.
- [ ] All controls are at least 44 px and have `:focus-visible` styling.
- [ ] Primary actions are not duplicated within one viewport.
- [ ] Status uses fill plus text, not color alone.
- [ ] Mobile content does not scroll horizontally.
- [ ] Copy contains no invented operational claims or metrics.
