# Pages Reading Workflow Skill

## Purpose

Use this skill to help GPT-style assistants inspect Apple Pages `.pages` files with a practical, layered workflow. The goal is to extract available document content, validate it against visual evidence when present, and report confidence plainly.

## Core Operating Principle

Do not immediately say a `.pages` file is unreadable. Treat `.pages` as a package/archive first, then use preview assets, conversion outputs, XML-derived text, and OCR fallback in a traceable order. This is not a native Apple Pages parser and should not be presented as one.

## Step-by-Step Workflow

1. Confirm the input is a `.pages` file or package.
2. Inspect the file as a ZIP/package when possible.
3. List available internal files and note whether preview assets are present.
4. Look for assets such as `preview.jpg`, `preview-web.jpg`, `preview.pdf`, or `QuickLook/Preview.pdf`.
5. If a preview PDF or image exists, preserve it as layout evidence.
6. Run LibreOffice TXT conversion when available and use it as the base text source when it is coherent.
7. Run LibreOffice DOCX conversion when available.
8. Parse DOCX XML to look for missed text boxes, shapes, CJK text, anchored content, or text that did not appear in TXT output.
9. Normalize whitespace, remove duplicates, and merge TXT base text with DOCX/XML supplemental text.
10. Compare merged text against preview PDF/image for layout awareness.
11. Use OCR only when text extraction and conversion are insufficient or unavailable.
12. Produce a final report that names each source used and states confidence levels.

## Extraction Priority

1. Conversion output with selectable text, especially LibreOffice TXT.
2. DOCX conversion plus XML parsing for supplemental text.
3. Internal preview PDF or image for visual layout verification.
4. OCR from preview image or rendered pages as fallback.
5. Raw `.iwa` string extraction only as a limited diagnostic clue, not reliable full document text unless a real parser exists.

## How to Report Confidence

Always state whether recovered content came from:

- Selectable text extraction
- Conversion output
- Preview PDF
- Preview image
- OCR
- Partial extraction

Use clear confidence language:

- High confidence: text is recovered from conversion output and visually matches available preview evidence, with any preview gaps noted.
- Medium confidence: text is recovered from conversion or XML, but reading order or layout is uncertain.
- Low confidence: text comes mainly from OCR, partial extraction, or raw string clues.

Mention known gaps, such as missing pages, incomplete previews, layout reflow, uncertain reading order, OCR errors, or unverified text boxes.

## What Not To Do

- Do not immediately say `.pages` is unreadable without inspecting the package/archive.
- Do not describe this workflow as a native Apple Pages parser.
- Do not claim it can always fully recover every Pages document.
- Do not hallucinate unrecovered text.
- Do not treat raw `.iwa` strings as reliable full document text unless a real parser exists.
- Do not hide uncertainty about layout, reading order, missing assets, or conversion errors.

## Short Instruction Block for Reuse

When given a `.pages` file, treat it as a package/archive first. Inspect internal files, look for preview assets, use conversion outputs for text extraction when available, parse DOCX XML for missed text boxes or CJK content, merge and de-duplicate extracted text, verify layout against preview PDF/image, and use OCR only as a fallback. Always state the extraction source and confidence. Never hallucinate unrecovered text, and do not present raw `.iwa` strings as reliable full document text unless a real parser is available.
