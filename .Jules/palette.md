## 2024-04-10 - Dynamic Text Accessibility in 3D Scenes
**Learning:** When displaying dynamic textual overlays derived from interactions in a 3D canvas (e.g., hovering or selecting 3D planets), screen readers fail to automatically detect and announce these changes unless explicitly instructed. Wrapping the dynamic text container (`<h1>` and `<p>`) with `aria-live="polite"` and `aria-atomic="true"` solves this, ensuring state changes are seamlessly conveyed to assistive technologies. Additionally, inputs like `<input type="range">` must always have explicitly associated `<label>` tags using `htmlFor` and `id`.
**Action:** Always wrap dynamically changing text driven by canvas/WebGL interactions in `aria-live` regions and verify form element associations.
## 2024-04-14 - 3D Object Pointer Feedback
**Learning:** React Three Fiber meshes don't automatically change the mouse cursor like standard HTML links or buttons do when hovered, which makes discovering interactive 3D elements difficult.
**Action:** Always add `document.body.style.cursor = 'pointer'` (and reset to 'auto') on `onPointerOver` / `onPointerOut` events for interactive 3D objects in canvas environments.
