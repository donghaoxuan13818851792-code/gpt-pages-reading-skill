# gpt-pages-reading-skill

`gpt-pages-reading-skill` is a documentation-only workflow project for helping GPT-style assistants inspect Apple Pages `.pages` files with clearer source tracking. It describes a practical layered process for treating a `.pages` file as a package/archive, extracting available preview and conversion artifacts, cross-checking results, and reporting confidence plainly.

## Problem Statement

GPT systems and many general-purpose document tools may not directly read Apple Pages `.pages` files reliably. A `.pages` file can contain package/archive content, preview assets, proprietary Apple document data, and version-dependent internal structures. A useful workflow should avoid declaring the file unreadable too early, while also avoiding claims of guaranteed full recovery.

## Core Idea

Treat `.pages` as a package/archive first, then apply a layered extraction workflow. The goal is to extract available text and layout evidence, compare sources, and clearly state where each result came from.

## Recommended Pipeline

1. Inspect `.pages` as ZIP/package.
2. Look for internal preview assets such as `preview.jpg`, `preview.pdf`, or `QuickLook/Preview.pdf`.
3. Use LibreOffice TXT conversion as base text when it is coherent.
4. Use LibreOffice DOCX/XML parsing to recover missed text boxes, shapes, CJK text, or anchored content.
5. Normalize and de-duplicate results.
6. Use preview image/PDF as visual layout check.
7. Use OCR only as fallback.
8. Avoid raw `.iwa` strings as the primary method.

## Honest Limitations

This project is not a native Apple Pages parser and does not guarantee full recovery of every document. Apple Pages internals vary across versions, preview assets may be incomplete, conversion tools may reflow layout, OCR can introduce errors, and raw `.iwa` string extraction is not reliable full-document parsing. The workflow is meant to make extraction attempts easier to inspect and explain, not to replace a real Pages parser.

## Repository Structure

```text
gpt-pages-reading-skill/
  README.md
  LICENSE
  .gitignore
  skill/
    SKILL.md
  docs/
    workflow.md
    limitations.md
  experiments/
    pages-reading-experiment-report.md
    pages-hybrid-extracted-text.md
  examples/
    example-test-plan.md
```

## Usage Note

Use the documents in `skill/` and `docs/` as reusable instructions or as a manual checklist when inspecting `.pages` files. Keep outputs traceable to their source method, and do not include private source documents in this repository unless permission is clear.
