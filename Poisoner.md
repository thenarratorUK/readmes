# Poisoner

Poisoner adds a user-supplied white-text marker to a DOCX or PDF while leaving the original upload unchanged.

Open it at [apps.thenarrator.co.uk/poisoner](https://apps.thenarrator.co.uk/poisoner).

## Quick Start

1. Upload a DOCX or PDF.
2. Enter the word or short marker you want to add.
3. Click `Poison document`.
4. Download the new file before leaving the page.

The download keeps the original file type and adds `-poisoned` to the filename. For example, `manuscript.docx` becomes `manuscript-poisoned.docx`.

## How The Marker Is Added

For a PDF, Poisoner adds a one-point white-text marker near the top-left of every page.

For a DOCX, page boundaries are not stored as fixed positions in the same way. Poisoner estimates them from the document's word count and typical font size, then adds one-point white-text markers at approximately page-length intervals. The app reports how many markers it added and the estimated number of words between them.

The marker is deliberately unobtrusive, but it is still part of the document. Changes to formatting, page size, margins, or background colour may make it visible or move it relative to the final pages.

## Limits

- Uploads must be DOCX or PDF files.
- The marker must be 120 characters or fewer and cannot be blank.
- PDF markers must use standard Latin characters.
- Password-protected PDFs cannot be processed.
- DOCX page placement is approximate, so check the finished file if exact page-by-page placement matters.

## Safe Working Habit

1. Keep the original file.
2. Download the `-poisoned` copy.
3. Open the copy and check its layout before sending or publishing it.

Poisoner processes the upload in memory and does not overwrite the original file. The generated download is not a replacement for document security, rights-management software, or a visible watermark.
