# EDUPRINT Design System

## 1. Product context and principles

EDUPRINT serves students, families, and educators who need books, educational materials, printing, binding, laminating, and clear order follow-up. The system should make a practical production service feel approachable, organized, and dependable.

1. **Clarity before decoration.** Each screen explains what happens now and what follows.
2. **Color with purpose.** Navy structures the product; CMYK accents identify state or emphasis.
3. **Human scale.** Generous controls, direct language, and visible help reduce uncertainty.
4. **Print craft, digitally translated.** Paper, crop marks, and CMYK details may appear once as a distinctive flourish, never as background noise.

## 2. Visual foundations

The visual atmosphere is bright, educational, and orderly. White is the working canvas, cool gray separates regions, and navy carries nearly all text and primary actions. Cyan, magenta, and yellow are short signals inspired by the printing process. Orange and pale sky blue are outside the system.

The source logo is a 1983 × 793 RGB PNG without transparency. Preserve its proportions, use it on light surfaces, and request the master vector before production export.

## 3. Color

Canonical tokens are defined in `colors_and_type.css`.

| Token | Value | Role |
|---|---|---|
| `--bg` | `oklch(100% 0 89.88)` | Page and control background |
| `--surface` | `oklch(96.65% 0.0045 258.32)` | Grouped content and quiet states |
| `--fg` | `oklch(31.54% 0.0418 259.78)` | Main text |
| `--muted` | `oklch(54.44% 0.035 265.11)` | Secondary text |
| `--border` | `oklch(87.15% 0.0123 259.82)` | Dividers and control borders |
| `--accent` | `oklch(29.17% 0.0676 260.37)` | Primary action and navigation |
| `--cyan` | `oklch(72.06% 0.1241 214.05)` | Information and focus |
| `--magenta` | `oklch(59.73% 0.2175 354.5)` | Brief editorial emphasis |
| `--yellow` | `oklch(84.98% 0.1528 89.56)` | Caution and review |
| `--success` | `oklch(56.14% 0.1216 159.66)` | Completed state |
| `--danger` | `oklch(54.43% 0.1831 25.73)` | Error and destructive state |

Use no more than two CMYK accents in one viewport. Cyan owns informational usage; do not introduce a separate sky-blue token. Primary text remains navy, not black. Tinted state backgrounds derive from each state color with low chroma and high lightness.

## 4. Typography

- Display and UI: `"Poppins", "Avenir Next", system-ui, sans-serif`.
- Mono and technical values: `"SFMono-Regular", Consolas, "Liberation Mono", monospace`.
- H1: 48–72/1.06, 700, letter-spacing `-0.03em`.
- H2: 32–44/1.15, 700, letter-spacing `-0.02em`.
- H3: 20/1.4, 600.
- Body: 16/1.6, 400. Large introduction: 18/1.6.
- Label: 13/1.4, 600. Kicker: 12/1.35, 700, `0.08em`, uppercase.

Use scale, weight, and spacing to create hierarchy. Avoid mixing decorative display faces into the product.

## 5. Spacing, radius, and elevation

The base unit is 4 px with an 8 px layout rhythm.

- Space: 4, 8, 12, 16, 24, 32, 48, 64 px.
- Control radius: 8 px. Buttons and compact cards may use 12 px.
- Large composed panels: 20 px.
- Control height: 44 px minimum; fields default to 48 px.
- Shadow: `0 4px 16px oklch(29.17% 0.0676 260.37 / 0.10)` for lifted paper only.

Borders are preferred to shadows. Do not stack multiple elevations or turn every region into a floating card.

## 6. Layout and composition

Desktop product surfaces use a 240–272 px left rail and a flexible content canvas. Editorial documentation uses two-column section headers and 12-column content grids. Keep readable copy under 64 characters per line. Major sections use 64–80 px vertical padding; operational screens use 24–32 px.

Below 900 px, navigation becomes horizontal or collapsible and content becomes one column. Below 600 px, use 20 px page gutters and linear order-progress steps. Never squeeze desktop tables into horizontal page scrolling; convert them into stacked rows.

## 7. Components

### Buttons

One solid navy primary action per action group. Secondary actions are white with a navy border; tertiary actions are text links. Minimum target is 44 × 44 px. Hover changes the background while preserving foreground contrast; active moves down by 2 px; focus uses a 2 px cyan ring.

### Inputs and upload

Labels sit above fields. Inputs are 48 px high with an 8 px radius and a visible border. Helper text explains file naming, format, or turnaround. Errors pair a danger border, message, and icon/text cue; color is never the sole signal.

### Cards

Service cards group title, concise description, attributes, and at most one action. Default radius is 12 px with a border. Applied service cards may use a single CMYK top rule, never a colored side bar.

### Status and progress

Order stages are `Recibido`, `En revisión`, `En preparación`, and `Listo para retirar`. Use filled dots and a filled progress segment. Always show a text label. Yellow is reserved for review/caution; green means completed.

### Navigation

Active items use a quiet gray surface and navy text. Navigation remains restrained so the task content carries visual priority. Icons, when present, are rounded line icons and never replace labels for primary routes.

### Alerts and feedback

Toasts are navy with white text, fixed to the lower-right on desktop and inset full-width on mobile. Keep feedback concise and announce it through `aria-live`.

## 8. Motion and interaction

Use `cubic-bezier(0.23, 1, 0.32, 1)`. Enter transitions are about 200 ms; exit transitions are about 140 ms. Animate opacity and transform only. Buttons move no more than 2 px. Respect `prefers-reduced-motion` and keep essential state changes immediate and legible.

Every focusable element needs `:focus-visible`. Never reduce text contrast on hover. Disabled controls are the only state permitted to reduce contrast.

## 9. Voice and brand

Voice is close, practical, and reassuring. Use plain Spanish, short verbs, and explicit next steps: “Sube tus archivos”, “Revisaremos el formato”, “Listo para retirar”. Prefer “pedido”, “material”, and “archivo” over technical production jargon. Avoid exaggerated promises, childish copy, and corporate formality.

## 10. Asset rules

- Primary logo: `assets/eduprint-logo.png`.
- Clear space: at least the visible height of the initial “E”.
- Provisional digital minimum: 120 px wide.
- Do not rotate, distort, recolor, outline, shadow, crop, or place on busy/dark imagery.
- The source example is preserved at `examples/eduprint-design-system-source.html`.

## 11. Anti-patterns

- Orange, pale sky blue, gradients, or large CMYK color washes.
- More than two CMYK accents in one viewport.
- Multiple primary buttons for the same action.
- Decorative icons beside every heading or emoji as controls.
- Excessive shadows, pill-shaped everything, or dense card grids.
- Text-only status conveyed by color, undersized touch targets, or muted hover text.
- Generic educational illustrations that compete with real materials or student tasks.
- Fabricated prices, turnaround times, order counts, or testimonials.

