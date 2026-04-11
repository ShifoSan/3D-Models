## 2024-05-24 - Accessibility and Visual Cues for Global Shortcuts
**Learning:** Adding a global keyboard shortcut (like Escape) significantly improves usability for power users, but screen reader and visual users are often unaware of them. Adding a clear `aria-keyshortcuts` property and a visible `(ESC)` hint to the associated button bridges the gap.
**Action:** When adding keyboard shortcuts that perform actions tied to UI buttons, ensure the button visually indicates the shortcut and includes appropriate ARIA properties to communicate it to assistive technologies.
