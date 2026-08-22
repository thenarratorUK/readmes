# Converter

Converter turns PDF, DOCX, Fountain, and Fountain-formatted TXT files into useful working formats. Upload one document and the app will show the output choices that apply to it.

Open it at [apps.thenarrator.co.uk/converter](https://apps.thenarrator.co.uk/converter).

## Quick Start

1. Upload a PDF, DOCX, Fountain, or TXT file.
2. Choose an available output format.
3. If you choose EPUB, enter the title and author and optionally add a cover image.
4. Click `Convert`.
5. Download every output you need before closing the page.

## Which Formats Are Offered?

| What you upload | What Converter offers |
| --- | --- |
| PDF | DOCX, EPUB, or DOCX and EPUB |
| Radio-play formatted DOCX | Fountain |
| Other DOCX | Quote-corrected DOCX, PDF, or EPUB |
| Fountain | Radio Play DOCX or Radio Play PDF |
| TXT with recognisable Fountain structure | Radio Play DOCX or Radio Play PDF |

If you choose `DOCX and EPUB` for a PDF, the converted files have separate download buttons.

## Radio-Play Detection

When you upload a DOCX, Converter checks it automatically.

- A DOCX with the radio-play styles or matching dialogue and indentation structure is treated as a radio play and can be converted to Fountain.
- Other DOCX files are treated as ordinary documents and can be downloaded as a quote-corrected DOCX or converted to PDF or EPUB.

For an ordinary DOCX, all three outputs correct British outer single quotation marks to double smart quotation marks. Apostrophes in words and leading contractions are preserved. Nested quotations are changed from double to single quotation marks where the document is detected as British style.

When you upload TXT, Converter checks for recognisable Fountain structure before offering radio-play output. Fountain files are also checked to make sure they contain readable script content.

## Fountain To Radio Play

Radio Play DOCX and Radio Play PDF use the same script model. It recognises common Fountain elements including:

- title-page details
- scene headings
- character cues and dialogue
- action and technical directions
- transitions and centred text
- lyrics
- page breaks
- bold and italic text

The DOCX output includes named radio-play styles, which allows Converter to recognise it if you later upload it for conversion back to Fountain.

## PDF To DOCX: What To Expect

PDF conversion is useful, but it is never magic. A PDF is built around page layout rather than clean document structure, so the converted DOCX may need manual tidying.

The resulting DOCX also receives the same British-to-double quote correction used for an uploaded ordinary DOCX.

Check especially for:

- chapter headings
- headers and footers
- page numbers
- drop caps
- tables
- odd spacing
- unusual fonts
- scanned or image-only pages

If the PDF contains only scanned images, conversion may fail or produce very little usable text unless suitable OCR has already been applied.

## DOCX To PDF: What To Expect

The PDF is a readable working conversion. It preserves the main paragraph flow and common formatting, but complex Word layouts may not reproduce exactly.

Check documents containing:

- tables or columns
- floating images
- text boxes
- unusual fonts
- complicated page furniture

No paid PDF-conversion licence is involved; the app uses an open-source BSD-licensed PDF toolkit.

## DOCX To EPUB: What To Expect

The EPUB output is a practical EPUB 3 file. It aims to preserve the main text flow plus common inline formatting such as bold and italics.

Chapter splitting works best when the DOCX uses clear headings. Converter also recognises common chapter labels such as:

- `Chapter 1`
- `Chapter One`
- `Prologue`
- `Epilogue`
- short numbered headings
- short roman-numeral headings

Always open and check the EPUB afterwards, especially if the manuscript has unusual chapter titles or inconsistent styles.

## If Something Goes Wrong

- If PDF-to-DOCX conversion fails, check whether the PDF text can be selected. Scanned pages may need OCR first.
- If a radio-play DOCX is offered as an ordinary DOCX, check that it still has its `Radio ...` styles or the expected dialogue and indentation layout.
- If a TXT file is rejected, save it as UTF-8 and check that it contains recognisable Fountain structure.
- If a DOCX-to-PDF result loses complex layout, use Word or another full document-layout application for the final PDF.
- If EPUB chapters split badly, fix the heading styles in the DOCX and convert again.
- If an EPUB cover does not appear, try a PNG or JPEG with a simple filename.

## Safe Working Habit

1. Keep the original file.
2. Download the converted file.
3. Open the converted file and check it.
4. Only use the converted file once you are happy it has not lost anything important.

Converter does not modify the uploaded original. It is a working-format converter, not a final proofreading tool, page-layout application, or commercial EPUB validator.
