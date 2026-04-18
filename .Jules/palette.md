## 2024-04-10 - Dynamic Text Accessibility in 3D Scenes
**Learning:** When displaying dynamic textual overlays derived from interactions in a 3D canvas (e.g., hovering or selecting 3D planets), screen readers fail to automatically detect and announce these changes unless explicitly instructed. Wrapping the dynamic text container (`<h1>` and `<p>`) with `aria-live="polite"` and `aria-atomic="true"` solves this, ensuring state changes are seamlessly conveyed to assistive technologies. Additionally, inputs like `<input type="range">` must always have explicitly associated `<label>` tags using `htmlFor` and `id`.
**Action:** Always wrap dynamically changing text driven by canvas/WebGL interactions in `aria-live` regions and verify form element associations.
## 2024-04-18 - R3F Hover Cursors
**Learning:** 3D canvases do not natively provide visual affordances (like pointer cursors) when interactive objects are hovered.
**Action:** Apply dynamic `cursor: pointer` styles to the parent HTML container holding the canvas based on hover state.
