## 2024-04-10 - Dynamic Text Accessibility in 3D Scenes
**Learning:** When displaying dynamic textual overlays derived from interactions in a 3D canvas (e.g., hovering or selecting 3D planets), screen readers fail to automatically detect and announce these changes unless explicitly instructed. Wrapping the dynamic text container (`<h1>` and `<p>`) with `aria-live="polite"` and `aria-atomic="true"` solves this, ensuring state changes are seamlessly conveyed to assistive technologies. Additionally, inputs like `<input type="range">` must always have explicitly associated `<label>` tags using `htmlFor` and `id`.
**Action:** Always wrap dynamically changing text driven by canvas/WebGL interactions in `aria-live` regions and verify form element associations.

## 2026-04-15 - Keyboard Accessibility for Focus States
**Learning:** Users who navigate into a focused state (like zooming in on a planet) expect a quick way to exit, commonly the `Escape` key. Visually indicating this keyboard shortcut on the exit UI (e.g., changing 'UNLOCK VIEW' to 'UNLOCK VIEW (Esc)') combined with matching ARIA labels significantly improves both usability for power users and clarity for screen readers.
**Action:** Always map the `Escape` key to exit/reset actions for modal or focus-locked views, and provide explicit visual hints in the corresponding UI controls.
