# Operational Workflow

This document describes a practical workflow for inspecting Apple Pages `.pages` files. It is intended for assisted document extraction and validation, not as a guaranteed parser.

## Input Assumptions

- The input is a `.pages` file or Pages package.
- The workflow uses only the provided `.pages` file unless an external validation reference is explicitly supplied.
- Conversion tools such as LibreOffice may or may not be available.
- Preview assets may be absent, partial, or version-dependent.

## 1. Package Inspection

Start by treating the `.pages` file as a package/archive.

Check whether it can be listed or extracted as a ZIP archive. Record the internal file list, including preview files, metadata, `Index/` contents, and any document assets. This step helps determine what extraction paths are available.

## 2. Preview Asset Check

Look for internal preview assets such as:

- `preview.jpg`
- `preview-web.jpg`
- `preview-micro.jpg`
- `preview.pdf`
- `QuickLook/Preview.pdf`

Use preview PDF or image assets as layout evidence. They may not contain the full document, so do not assume preview coverage equals full-document coverage.

## 3. LibreOffice Conversion Step

If LibreOffice is available, convert the `.pages` file to plain text.

Use TXT output as the base text when it appears coherent. Note any obvious missing sections, garbled characters, or layout loss. TXT output can be useful for body text, but may miss text boxes, shapes, anchored content, or non-English/CJK text.

## 4. DOCX XML Parsing Step

If LibreOffice can convert the file to DOCX, inspect the DOCX XML files.

Search document XML for text runs, text boxes, shapes, tables, headers, footers, and anchored content. Compare this text against the TXT output and preserve supplemental content that appears missing from the base extraction.

## 5. Hybrid Merge Step

Create a merged text result using TXT as the base and DOCX/XML text as a supplement.

Normalize whitespace, remove duplicate lines, preserve headings when possible, and mark uncertain reading order. Do not invent transitions or missing content. If the same phrase appears in multiple sources, keep the clearest version and record the source overlap.

## 6. Visual Validation Step

Use preview PDF or preview image evidence to check:

- Page count clues
- Major headings
- Visible text blocks
- Tables or columns
- Text boxes and shapes
- Approximate reading order

If layout appears reflowed in conversion output, state that clearly.

## 7. OCR Fallback

Use OCR only when conversion and selectable text extraction are unavailable or incomplete.

OCR can help recover visible text from preview images or rendered pages, but it may miss sections, damage punctuation, alter spacing, or merge columns incorrectly. Mark OCR-derived content separately.

## 8. Final Reporting Template

```text
Pages reading report

Input:
- File:
- Date inspected:

Sources used:
- Package inspection:
- Preview assets:
- TXT conversion:
- DOCX/XML parsing:
- OCR:

Extraction status:
- Complete, partial, validation-only, or unavailable:

Recovered content summary:
- Main text:
- Supplemental text:
- Tables/text boxes/shapes:
- CJK or non-English content:

Confidence:
- Text recovery:
- Layout awareness:
- Reading order:

Known limitations:
- Missing assets:
- Possible conversion reflow:
- OCR uncertainty:
- Unverified sections:

Conclusion:
- State what was recovered, what remains uncertain, and whether any external validation reference was used.
```
