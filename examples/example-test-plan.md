# Example Test Plan

Use this plan to evaluate whether the Pages reading workflow extracts available content, checks layout evidence, and reports confidence without overclaiming.

## Test Cases

### 1. Simple One-Page Test

Create a one-page Pages document with a title, short paragraph, and footer.

Expected evaluation:
- Title and body text are recovered or explicitly marked missing.
- Footer is detected or explicitly marked missing.
- Report names the source of recovered text.

### 2. Multi-Page Test

Create a document with at least three pages, page headings, and repeated footer text.

Expected evaluation:
- Page-level content is mostly recovered or gaps are clearly identified.
- The report explains whether preview assets cover all pages.
- Reading order confidence is stated.

### 3. Layout-Heavy Test

Create a document with columns, images, captions, callouts, and visual spacing.

Expected evaluation:
- Main text is recovered or gaps are clearly identified.
- Captions and callouts are checked against preview evidence.
- Layout reflow is reported when conversion output differs from visual order.

### 4. Bilingual/CJK Test

Create a document with English text plus Chinese, Japanese, or Korean text.

Expected evaluation:
- CJK text is recovered from TXT, DOCX/XML, or OCR, or marked incomplete.
- Missing or damaged CJK output is identified.
- The report does not invent unrecovered translations or text.

### 5. Table/Text-Box Test

Create a document with a table, several text boxes, and anchored shapes containing text.

Expected evaluation:
- Table content is recovered, partially recovered, or marked incomplete.
- Text-box content is checked through DOCX/XML parsing.
- Anchored content is identified separately when reading order is uncertain.

## Suggested Marker Anchors

Add unique marker phrases to make recovery checks practical:

- `MARKER_TITLE_ALPHA`
- `MARKER_BODY_BRAVO`
- `MARKER_TEXTBOX_CHARLIE`
- `MARKER_TABLE_DELTA`
- `MARKER_CJK_ECHO_中文`
- `MARKER_FOOTER_FOXTROT`

Markers help confirm whether important regions were recovered, but marker coverage is not the same as full-document fidelity.

## Success Criteria

- Content recovery: key headings, body text, tables, text boxes, and multilingual content are recovered, partially recovered, or clearly marked missing.
- Page/layout awareness: the report uses preview PDF/image evidence where available and identifies likely reflow.
- Confidence reporting: the report states source methods and confidence levels.
- No hallucinated text: unrecovered content is never guessed or filled in.
