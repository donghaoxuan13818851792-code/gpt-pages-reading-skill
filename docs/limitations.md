# Limitations

This project documents a workflow for practical `.pages` inspection. It is not a native Apple Pages parser and cannot guarantee full recovery of every document.

## Known Limitations

- `.pages` internals vary by Apple Pages version.
- Password-protected, damaged, or partially uploaded files may block inspection.
- Required local tools such as LibreOffice, PDF text extraction, or OCR may be unavailable.
- Preview image assets may only represent one page or may be incomplete.
- Preview PDFs, when present, may not include every recoverable internal detail.
- LibreOffice conversion may reflow layout or change reading order.
- TXT conversion may miss text boxes, shapes, anchored content, or non-English/CJK text.
- DOCX XML may preserve text that TXT misses, but it can alter reading order or structural context.
- Embedded images, charts, diagrams, and media may not have meaningful text equivalents.
- Font substitution or missing fonts may affect rendered previews and conversion output.
- OCR may miss sections and damage punctuation, spacing, line breaks, or column order.
- Raw `.iwa` strings are not reliable full document text.
- Marker coverage is not the same as full document fidelity.
- A successful extraction on one sample does not prove the workflow will work equally well on all `.pages` files.

## Practical Implication

The safest approach is to compare multiple evidence sources, preserve source labels, and report uncertainty. The workflow should improve inspection discipline, but it should not be described as guaranteed parsing or complete document recovery.
