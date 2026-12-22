[PDFMDTools — convert PDF and Markdown in your browser](https://pdfmdtools.com/)

# PDF and Markdown: local browser workflows

Practical usage notes and a small English fixture for two existing tools:

| Job | Open the tool | What you provide | What you download |
| --- | --- | --- | --- |
| MD to PDF | [Markdown to PDF](https://pdfmdtools.com/markdown-to-pdf) | Pasted Markdown or one local `.md` file | PDF |
| PDF to MD | [PDF to Markdown](https://pdfmdtools.com/) | One PDF with selectable text or image-only English pages | Editable `.md` text |

This is a usage repository, not the website's source code, a standalone converter or an API client. It does not upload or process files itself.

## MD to PDF

[Compare four release-note layouts](examples/release-notes/) to see when an H2 page break creates a cover sheet. The walkthrough includes Markdown sources, downloaded PDFs and page-by-page checks.

1. Open the Markdown to PDF tool linked above.
2. Paste the contents of [`examples/meeting-notes.md`](examples/meeting-notes.md), or choose your own Markdown file.
3. Review the preview. Choose the available PDF page settings and download the PDF.
4. Open the downloaded file. Check heading order, emphasis, list indentation, code spacing, table rows and link destinations.

The preview and PDF export use different rendering paths. A correct preview alone is not proof of a correct PDF. Long tables, images, mathematical notation and diagrams need their own output checks. Syntax-highlighting colors are not preserved in the PDF.

## PDF to MD

1. Open the homepage converter linked above.
2. Choose a PDF. Selectable text is extracted directly; image-only English pages can use local OCR. Check recognized text against the original PDF before using it.
3. Review the page previews and any text-layer warnings. Choose the pages you need.
4. Compare the extracted Markdown with the PDF, then copy it or download the `.md` file.

A PDF is not the original editable document. Columns, tables, reading order, line breaks and heading levels may need correction. A successful download does not establish that every character or layout detail was retained. Do not expect a PDF-to-MD-to-PDF round trip to reproduce the original layout.

English recognition works best on clear printed text. It does not reconstruct the original layout, pictures, equations or table relationships. See the [English scan fixture, actual Markdown output and check report](https://pdfmdtools.com/guides/pdf-to-markdown-how-it-works#scan-sample) for a reproducible example.

## A repeatable check

Use the same file when comparing settings. Keep the original input and the actual downloaded output, then record specific differences rather than reporting only that conversion succeeded. The included fixture contains English headings, emphasis, nested lists, a table, indented code and a link. It is a small example, not an accuracy benchmark or a promise about other documents.

For a PDF-to-Markdown example you can reproduce, see the [three-tool comparison of reading order and small-print OCR](https://pdfmdtools.com/dataset#conversion-comparison). MarkItDown read the left column first on both test PDFs. The default PDFMDTools and PyMuPDF4LLM outputs alternated between columns. The [reproduction ZIP](https://pdfmdtools.com/examples/pdf-markdown-comparison-2026-11-28/comparison-files.zip) includes the three source PDFs, all nine Markdown outputs, and instructions to repeat the checks.

## One handout per shift

Use the [three-shift Markdown file](https://pdfmdtools.com/examples/markdown-to-pdf/handoff-2026-12-19/shift-cards.md) to test section breaks. Choose US Letter portrait, Arial 12 pt and 24 mm margins. Export once with **New page before each H2** off, then again with it on.

In the December 19, 2026 run, continuous layout left the closing checklist link and note on page two, separate from the tasks. With breaks, each shift had its own sheet. Pandoc 3.9 plus Chrome also produced three separate sheets when we applied `h2 ~ h2 { break-before: page }` to the flat HTML fragment. This CSS targets later sibling headings. A long section can still run onto another page.

[Compare the four PDFs and page checks](https://pdfmdtools.com/markdown-to-pdf#shift-cards). For a quick check, search for `00042`, `00073` and `00098` in the three-page output. Each code should appear on its own shift's page.

## File privacy and network boundaries

Local file conversion takes place in the visitor's browser without uploading document contents to a conversion server. Loading the website and analytics still makes network requests. Remote Markdown URLs and externally hosted images may contact their hosts. Use local files when you want to avoid supplying a source URL, and review the site's [privacy policy](https://pdfmdtools.com/privacy) for page-visit data and affiliate requests.

No login is required to use these converters. Keep your downloaded output yourself: this workflow is not a saved-history service.

## Feedback

For a reproducible problem, report the tool URL, browser, settings and what differs in the output. Do not post confidential documents in public issues. Contact details are on the [contact page](https://pdfmdtools.com/contact).
