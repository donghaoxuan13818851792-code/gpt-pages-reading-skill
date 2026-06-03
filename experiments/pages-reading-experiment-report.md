# Pages Reading Experiment Report

## Scope

This report documents one Pages-reading experiment using a single tested `.pages` fixture about writing a bibliography. It is not a universal benchmark for all Apple Pages files.

Extraction methods used the `.pages` file as input. An external PDF export was used only after extraction as a validation reference, not as an extraction input.

No original `.pages`, `.pdf`, or `.zip` source files are included in this repository.

## Reproducibility Notes

| Item | Status |
|---|---|
| Exact shell commands | Not recorded in this report |
| Tool versions | Not recorded in this report |
| Original `.pages` file | Not included |
| External validation PDF | Not included |
| Private local paths | Omitted |

## Pages Package Inspection

The `.pages` file was inspected as a ZIP/package. Important discovered entries:

| Entry | Size bytes | ZIP compression type |
|---|---:|---:|
| `Index/Document.iwa` | 10592 | 0 |
| `Index/ViewState.iwa` | 786 | 0 |
| `Index/CalculationEngine-1732585.iwa` | 521 | 0 |
| `Index/AnnotationAuthorStorage-1732584.iwa` | 23 | 0 |
| `Index/DocumentStylesheet.iwa` | 45284 | 0 |
| `Index/DocumentMetadata.iwa` | 77 | 0 |
| `Index/Metadata.iwa` | 17266 | 0 |
| `Metadata/Properties.plist` | 510 | 0 |
| `Metadata/DocumentIdentifier` | 36 | 0 |
| `Metadata/BuildVersionHistory.plist` | 267 | 0 |
| `preview.jpg` | 176734 | 0 |
| `preview-micro.jpg` | 1728 | 0 |
| `preview-web.jpg` | 13064 | 0 |

Observed package contents included `Index/*.iwa`, `Metadata/*.plist`, `preview.jpg`, `preview-web.jpg`, and `preview-micro.jpg`.

No `QuickLook/Preview.pdf` was found in this tested sample.

## Methods Tested

1. **Raw Pages package + IWA strings**
   Printable-string extraction was attempted over `Index/Document.iwa`. This was treated as a diagnostic method only, not as reliable document parsing.

2. **LibreOffice direct TXT conversion**
   The `.pages` file was converted directly to TXT and used as a main text candidate.

3. **LibreOffice PDF conversion + `pdftotext`**
   The `.pages` file was converted to a PDF intermediate, then text was extracted from that generated PDF. This generated PDF came from the `.pages` input; the external PDF export was not used for extraction.

4. **LibreOffice DOCX conversion + XML parsing**
   The `.pages` file was converted to DOCX, then DOCX XML was parsed for text content.

5. **Internal preview image OCR**
   The internal `preview.jpg` was extracted from the `.pages` package and OCR was applied. OCR was evaluated as a fallback method.

6. **Hybrid TXT + DOCX/XML method**
   LibreOffice TXT was used as the base text, then DOCX/XML parsing was used to supplement text missed by TXT, especially Chinese/text-box content. The internal preview image was used for visual/layout checking.

## Marker Coverage Against Validation PDF

The marker set included headings, body text, website example text, article text, English tips, and Chinese tips. Marker coverage is a practical anchor check, not a full-document fidelity measure. A method can reach all markers while still having layout, reading-order, formatting, or punctuation issues.

| Method | Marker coverage | Main missing markers |
|---|---:|---|
| Raw IWA strings | 5/30 | Most heading/body markers, bibliography sections, examples, and tips |
| LibreOffice direct TXT | 26/30 | Chinese/text-box tips: `按作者姓氏`, `所有条目`, `检查拼写`, `确保包含` |
| LibreOffice PDF + `pdftotext` | 30/30 | None from marker set |
| LibreOffice DOCX + XML parsing | 30/30 | None from marker set |
| Internal preview image OCR | 24/30 | Some website-section content, including `For websites:`, `Title of Web Page`, `Website Name`, `Organisation`, `Johnson, Emily`, `www.scienceworld.com/plants` |
| Hybrid TXT + DOCX/XML | 30/30 | None from marker set |

## Visual Validation Notes

- `preview.jpg` extracted from the `.pages` file was useful for visual/layout checking and closely matched the supplied external PDF validation reference.
- LibreOffice PDF conversion reflowed the one-page document into two pages. For this sample, it was useful for text extraction but not reliable for preserving the original layout.
- OCR from `preview.jpg` preserved visible page order reasonably well, but missed some website-section content and introduced spacing/errors in Chinese text.

## Observed Strengths and Weaknesses

| Method | Observed result |
|---|---|
| Raw IWA strings | Not reliable as a primary method. It reached only 5/30 marker coverage. |
| LibreOffice direct TXT | Recovered much of the English text and reached 26/30 marker coverage, but missed Chinese/text-box content. |
| LibreOffice PDF + `pdftotext` | Reached 30/30 marker coverage, but the generated PDF reflowed the one-page document into two pages. |
| LibreOffice DOCX + XML parsing | Reached 30/30 marker coverage and recovered Chinese/text-box content missed by TXT. |
| Internal preview image OCR | Reached 24/30 marker coverage. It was useful as a fallback, but missed some website-section content and damaged spacing. |
| Hybrid TXT + DOCX/XML | Reached 30/30 marker coverage and was the safest tested text pipeline for this sample. |

## Practical Workflow Suggested by This Sample

For this tested sample, the safest text pipeline was:

1. Treat `.pages` as a ZIP/package and inspect internal structure.
2. Extract internal preview assets such as `preview.jpg` for visual/layout checking when available.
3. Use LibreOffice TXT conversion as the base text when coherent.
4. Use LibreOffice DOCX conversion and XML parsing to recover missed text boxes, shapes, non-English text, or anchored content.
5. Normalize and de-duplicate the TXT + DOCX/XML result.
6. Use OCR on preview images only as a fallback.
7. Avoid raw IWA string extraction as a primary method.

## Cautious Conclusion

For this tested sample, the safest tested text pipeline was TXT base plus DOCX/XML supplement, with the internal preview image used for visual/layout checking.

This conclusion should not be generalized into a guarantee for all `.pages` files. The experiment used one sample, marker coverage was only a practical anchor check, exact commands and tool versions were not recorded in this report, and the external PDF was used only as a validation reference after extraction.
