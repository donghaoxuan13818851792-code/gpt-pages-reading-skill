# Pages Reading Experiment Report

## Scope

This placeholder report summarizes one Pages-reading experiment. Extraction methods used only the `.pages` file as input. An external PDF export may be used only after extraction as a validation reference. No private source document is included here.

This was one sample, not a universal benchmark.

## Methods Tested

- Raw Pages package + IWA strings
- LibreOffice direct TXT conversion
- LibreOffice PDF conversion + `pdftotext`
- LibreOffice DOCX conversion + XML parsing
- Internal preview image OCR
- Hybrid method using TXT base + DOCX/XML supplement

## Key Findings

- The `.pages` file can be inspected as a ZIP/package.
- The sample contained `preview.jpg`, `preview-web.jpg`, `preview-micro.jpg`, and IWA files under `Index/`.
- No `QuickLook/Preview.pdf` was found in the tested sample.
- LibreOffice TXT recovered most English text but missed Chinese/text-box content.
- DOCX XML parsing recovered missed Chinese/text-box content.
- OCR preserved visible order but missed some content and damaged spacing.
- Raw IWA string extraction was not reliable.
- LibreOffice PDF/text extraction may recover text but can reflow the layout.
- The safest tested method was a hybrid TXT + DOCX/XML pipeline, with preview image used for visual checking.

## Notes on Marker Coverage

Marker coverage was useful as a practical check for whether known regions appeared in the extraction. It should not be treated as proof of full-document fidelity, accurate layout, or complete reading order.

## Cautious Conclusion

For this tested sample, the hybrid method was the safest tested approach. TXT conversion provided a clean base, DOCX/XML parsing recovered missed Chinese/text-box content, and preview image evidence helped check visible layout. Results should be reported with source labels and confidence levels, and the workflow should be retested on additional `.pages` samples before making broader claims.
