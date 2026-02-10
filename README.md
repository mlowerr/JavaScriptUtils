# JavaScriptUtils

Small JavaScript snippets for browser debugging and accessibility checks.

## Included scripts

### `ListAllFocusableElements.txt`

Prints a numbered table of focusable elements in the current page, ordered by effective tab order:

- Positive `tabindex` values first (ascending).
- Then all naturally focusable items / `tabindex="0"` in DOM order.

#### Usage

1. Open the page you want to inspect.
2. Open browser DevTools.
3. Paste the script from `ListAllFocusableElements.txt` into the console.
4. Press Enter and review the `console.table` output.

#### Notes

- Disabled form controls are excluded.
- Elements with `tabindex="-1"` are excluded.
- The `Text` column uses visible text first, then placeholder, then `aria-label`.

## Contributing

When adding new utility scripts:

- Keep each snippet self-contained.
- Add a short usage section for the script in this README.
- Prefer clear, copy-paste-ready snippets for DevTools usage.
