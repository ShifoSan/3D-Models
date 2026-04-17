## 2024-04-10 - Dynamic Text Accessibility in 3D Scenes
**Learning:** When displaying dynamic textual overlays derived from interactions in a 3D canvas (e.g., hovering or selecting 3D planets), screen readers fail to automatically detect and announce these changes unless explicitly instructed. Wrapping the dynamic text container (`<h1>` and `<p>`) with `aria-live="polite"` and `aria-atomic="true"` solves this, ensuring state changes are seamlessly conveyed to assistive technologies. Additionally, inputs like `<input type="range">` must always have explicitly associated `<label>` tags using `htmlFor` and `id`.
**Action:** Always wrap dynamically changing text driven by canvas/WebGL interactions in `aria-live` regions and verify form element associations.

## 2024-04-11 - Canvas Affordance in React Three Fiber
**Learning:** Adding interactive affordances like `cursor: pointer` to WebGL/Canvas elements can be tricky because the DOM doesn't inherently understand 3D meshes. Mutating `document.body.style` directly from inside R3F components violates React patterns and can cause side effects or get stuck.
**Action:** Lift the hovered state to a top-level parent component that contains the Canvas, and apply dynamic CSS (like `cursor: hoveredMesh ? 'pointer' : 'default'`) to that parent `div`. This adheres to React data flow and ensures reliable cursor updates.
