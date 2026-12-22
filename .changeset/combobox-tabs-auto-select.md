---
"@ariakit/react": patch
---

Fixed combobox losing the active item when an arrow key switches tabs during a search. Auto-select is now disabled in the capture phase, before the key is passed to the active item, so the auto-select effect no longer moves back to the previous item when the results change.
