# Why two Markdown releases turned into a three-page PDF

A one-line title can cost a whole sheet of paper. In a test with two short releases, the first page of the [three-page PDF](with-title.pdf) contained just “Release notes” and a page number. The same two checklists fit on [one sheet](continuous.pdf) with ordinary text flow.

The difference came from a PDF layout setting and the position of the first heading. Here is how to choose the layout you want without adding blank lines to your changelog.

## Compare the files

| Goal | Markdown source | Break before H2 | Downloaded PDF | Where each release begins |
|---|---|---|---|---|
| Print one shared checklist | [Two releases](continuous.md) | Off | [1 page](continuous.pdf) | Both on page 1 |
| Hand out separate checklists | [Same source](by-version.md) | On | [2 pages](by-version.pdf) | Pages 1 and 2 |
| Keep a cover sheet | [Separate H1](with-title.md) | On | [3 pages](with-title.pdf) | Pages 2 and 3 |
| Keep the title on the first checklist | [Combined heading](inline-title.md) | On | [2 pages](inline-title.pdf) | Pages 1 and 2 |

## Try it on a copy of your changelog

1. Open [Markdown to PDF](https://pdfmdtools.com/markdown-to-pdf) and paste the example below. Keep your original README intact.
2. Select US Letter. Open **More PDF settings** and enable **New page before each H2**.
3. Select **Review PDF**. Look for Version 2.0 at the top of the second page. The live Markdown preview shows the document structure without PDF page boundaries.
4. Download the PDF and search for “London”. Check that the Seattle task is marked `[x]` and the London task is marked `[ ]`. These are printable text markers.

```markdown
## Version 2.1

### Calendar export

Calendar files now include the meeting time zone.

- [x] Check a meeting in Seattle
- [ ] Confirm the London start time

## Version 2.0

### Saved filters

Save a search and reopen it from the sidebar.

- [x] Save a filter
- [ ] Reopen the filter after signing out
```

## Where the extra page comes from

Add `# Release notes` above the first version. When the exporter reaches `## Version 2.1`, the page already has a title. The H2 setting starts the version on the next page. The three-hash feature headings stay with their versions in this example.

For a handout without a cover, replace the first two headings in your export copy with one line.

```markdown
## Release notes for version 2.1
```

If your source needs a top-level heading for navigation or accessibility, preserve it in the original. You can also give the cover a purpose by adding a release date and a short summary there.

A page break controls where a section starts. A long release can still span multiple pages. Review the last task on each page before printing.

## Test details

The PDFMDTools maintainer published this AI-assisted example using synthetic release notes. Four exports were downloaded from the live converter on December 22, 2026 in Chrome 159 on Windows with US Letter portrait, 24 mm margins and the Arial setting at 12 pt (PDF Helvetica). All eight pages were rendered and checked. The numbers apply to these samples and settings.

[Page-by-page observations](pages.csv) include the first line and the count of completed and open tasks on each page.
