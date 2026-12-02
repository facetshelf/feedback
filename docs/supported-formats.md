# Supported formats

FacetShelf currently accepts these book formats:

| Format | Status | Notes |
|---|---|---|
| **EPUB** | Supported | The main format. Covers most commercially produced e-books. |
| **MOBI** | Supported | Older Kindle format. |
| **AZW3** | Supported | Newer Kindle format. |
| **PDF** | Supported | Text-based PDFs read best. |
| **TXT** | Supported | Chapter structure is detected automatically where possible. |

## Not supported

<!-- TODO(owner)：确认后再发布。以下为待确认项，不要凭印象写"支持/不支持" -->
- DJVU — **unconfirmed**
- Scanned PDFs that contain only images (no text layer) — **unconfirmed**

## If a book does not open

1. Check the format is in the list above.
2. Try another book of the same format — this tells us whether the problem is
   format-wide or specific to that file.
3. Open a [bug report](https://github.com/facetshelf/feedback/issues/new?template=bug_report.yml)
   and describe **what the book is** (title, publisher, where it came from) —
   **do not attach the book**.
