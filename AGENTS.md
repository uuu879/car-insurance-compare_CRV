# Project Instructions

## Windows Chinese Encoding

This project uses Traditional Chinese text on Windows. Treat source files as UTF-8.

- For HTML files, keep `<meta charset="utf-8">` in the document head.
- When reading Chinese text, prefer UTF-8 or UTF-8 with BOM tolerance (`utf-8-sig`) instead of relying on the PowerShell console display.
- If Chinese text looks garbled in Windows PowerShell, do not assume the file is corrupt. First verify the actual file bytes or check whether the browser renders it correctly.
- Use `apply_patch` for targeted manual edits so UTF-8 text is preserved cleanly.
- Avoid rewriting a whole file only to fix mojibake shown by the terminal.
- For generated text files that must be imported by Windows tools, write UTF-8 without BOM only when that output format is explicitly needed.

## Local Web Page

The current local page is `index.html`. It is intended to open directly in a browser without a dev server.
