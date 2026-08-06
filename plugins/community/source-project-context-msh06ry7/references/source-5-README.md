# EDUPRINT applied app kit

`index.html` is a self-contained, responsive interface kit for the EDUPRINT request workflow. It imports the canonical package tokens from `../../colors_and_type.css` and uses the preserved logo at `../../assets/eduprint-logo.png`.

## Included patterns

- Responsive rail/navigation and mobile header.
- New-request form with service selection, file-drop interaction, validation, and success feedback.
- Order status view using the source stages: Recibido, En revisión, En preparación, Listo para retirar.
- Keyboard-visible focus, minimum 44 px targets, reduced-motion support, and no horizontal mobile scroll.

The kit intentionally avoids invented pricing, turnaround promises, and customer metrics. It is an applied reference, not a production backend.

## Structure

The applied `App` is centered in `index.html`. Its `Sidebar` owns navigation and the `PreviewCard`-style summary keeps the request visible beside the form. The page imports `../../colors_and_type.css`, loads `../../assets/eduprint-logo.png`, and derives its service cards, file field, status chips, and four-stage order progress from `examples/eduprint-design-system-source.html`. Reusable markup references live under `components/`.

## Component files

- `index.html` — layout, service selector, request form, file control, summary, feedback, and tracking pattern.
- `components/service-card.html` — selectable service-card anatomy.
- `components/file-upload.html` — file-control anatomy and helper copy.
- `components/order-progress.html` — four-stage filled progress pattern.
- `../../colors_and_type.css` — canonical visual and motion tokens.
- `../../assets/eduprint-logo.png` — preserved brand asset.

## Source

The interaction stages, control proportions, Spanish terminology, Poppins typography, CMYK posture, and responsive behavior come from the preserved source prototype and root brand specification. The kit adds only the minimum wiring needed to review those patterns as a coherent workflow.

## Usage

Open the page and test both navigation tabs. In “Nueva solicitud”, choose a service, add a material name, select a local file, and submit to exercise validation and confirmation. In “Seguimiento”, advance the demonstration state to review progress fills and feedback. When reusing the kit, replace only domain content and backend wiring; preserve token bindings, state semantics, target sizes, and focus behavior.

## Design notes

Desktop uses a 248 px rail and a two-column form/summary workspace. Tablet converts navigation to a horizontal header; mobile stacks service choices and progress stages without horizontal scrolling. There is one solid action in the request viewport. Magenta identifies the editorial eyebrow, while yellow appears only in the active review state.
