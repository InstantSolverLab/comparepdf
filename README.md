# PDF Compare

**See exactly what changed between two versions of a PDF, entirely offline.**

PDF Compare is a free, open-source PDF comparison tool in a single HTML file. Download it, double-click it, and compare two PDFs in your browser. There is nothing to install, no account and no server, and your documents never leave your computer.

It works like the *Compare Files* tool in Adobe Acrobat Pro. You get a summary of every change, a side-by-side view with highlighted differences, previous/next navigation, and filters by type of change.

---

## Features

### Choosing files
- Pick an **old** and a **new** PDF, or drag and drop both at once
- Swap the old and new files with one click
- Open password-protected PDFs (you are prompted for the password)
- **Compare text only** mode for faster, text-only results

### Settings
- **Page range** for each file, for example `1-13` or `2,4,6-9`
- **Document description**
  - *Autodetect*
  - *Reports, spreadsheets, magazine layouts*: text is treated as one continuous flow, so content that moves across pages is still matched
  - *Presentation decks*: each slide is matched to its closest counterpart, so added, removed or reordered slides are handled cleanly
  - *Scanned documents, drawings or illustrations*: pages are compared pixel by pixel
- **Show in report**: Text, Images/Graphics, Headers/Footers, Annotations, Formatting, Backgrounds

### What gets detected

| Category | Examples |
|---|---|
| **Text** | Word-level insertions, deletions and replacements, including text that reflows onto other pages |
| **Images/Graphics** | Pictures and vector artwork added, removed or replaced |
| **Headers/Footers** | Repeating page text, compared separately so changing page numbers don't add noise |
| **Annotations** | Links (including changed URLs), comments, highlights, form fields |
| **Formatting** | Font, size and colour changes on otherwise identical text |
| **Backgrounds** | Full-page fills and background images |

### The report
- A **Summary** page with a change donut chart, and a **Compare Results** page with replacement, insertion, deletion, styling and annotation counts
- Three views: **Side-by-side**, **Old file** and **New file**
- **Synchronised scrolling** between the two documents
- A connector between the panes that shows where each change sits in both files
- **Previous / Next** navigation with an "n of N changes" pop-up showing the old and new text
- A clickable **changes list** in a side panel
- A **Filter** menu with a count for each category, plus Select all / Deselect all
- A **Show** menu that toggles highlights, markers, the connector, the legend, the changes list, the summary and synchronised scrolling
- Zoom in and out, and fit to width
- **Notes** on any change, which are included in exports

### Exporting
- **Print / save as PDF**, either with annotated page images or as a summary and change list only
- **Download report** as a standalone `.html` file
- **Download change list** as `.csv` (opens in Excel or Google Sheets) or `.json`

### Keyboard shortcuts

| Key | Action |
|---|---|
| `N` or `→` | Next change |
| `P` or `←` | Previous change |
| `+` / `-` | Zoom in / out |
| `Ctrl` + `/` | Switch between side-by-side, new file and old file |
| `Esc` | Close the pop-up or menu |

---

## Getting started

1. Download [`pdf-compare.html`](pdf-compare.html). On GitHub, open the file and click **Download raw file**.
2. Double-click it to open it in your browser.
3. Choose your old and new PDFs, then click **Compare**.

That's it. It also works with no internet connection at all.

You can also use the hosted version on GitHub Pages: **https://instantsolverlab.github.io/comparepdf/**. It runs the same file, and the processing still happens only in your browser.

---

## Privacy

- All processing happens locally in your browser.
- The page includes a strict [Content Security Policy](https://developer.mozilla.org/docs/Web/HTTP/CSP) (`default-src 'none'`), so the browser itself blocks every network request. Even a bug could not send your files anywhere.
- Nothing is stored. Closing the tab discards everything.

You can check this yourself: open your browser's developer tools, go to the **Network** tab and run a comparison. You will see no outgoing requests.

---

## How it works

1. **Extraction.** [PDF.js](https://github.com/mozilla/pdf.js), which is embedded in the file, reads each page. It extracts the words with their positions, fonts and sizes, and the images, vector graphics, annotations and backgrounds from the drawing commands.
2. **Text diff.** The words of both documents are aligned with a Myers diff, which uses unique-sequence anchors so that large documents stay fast. A clean-up pass then merges coincidental one-word matches so the results read naturally.
3. **Headers and footers.** Lines near the top or bottom of the page that repeat across pages are detected and compared separately.
4. **Images.** Each image gets a perceptual hash, so a re-encoded but identical picture is not reported as a change.
5. **Formatting.** Text that matches in both versions is checked for changes in font family, size and rendered colour.
6. **Scans.** Scanned pages are rendered and compared on a grid, and the changed regions are grouped into boxes.

---

## Browser support

Recent versions of **Chrome, Edge, Firefox and Safari** on desktop are supported. Chrome has been tested; please open an issue if something misbehaves elsewhere.

Very large documents (hundreds of pages) work but use more memory. As a rough guide, a 75,000-word document compares in about 10 seconds, or about 3 seconds in text-only mode.

---

## Known limitations

- **No OCR.** Scanned pages have no text layer, so they are compared as images, page 1 against page 1. Text in scans is not read.
- **Moved content** shows up as a deletion plus an insertion, not as a "move".
- **Formatting and vector-graphic detection are approximate.** Change counts won't always match Acrobat's exactly.
- **Exported reports** are HTML or browser-printed PDFs, not Acrobat's annotated compare PDF.
- **Some CJK documents** that rely on non-embedded fonts may extract text poorly, because the extra font tables were left out to keep the file small.

---

## Editing the code

Everything is in `pdf-compare.html`:

- The **app code** (UI, diff engine, report and exports) is plain, unminified JavaScript and CSS near the bottom of the file. Edit it in any text editor and refresh the browser.
- **PDF.js 4.10.38** is embedded as two minified blocks: the library in a `<script type="module">` and its worker in a `<script type="text/plain" id="pdfjs-worker">`. You shouldn't need to touch these.

Tip: in the browser console, `window.__pdfcmp` exposes the app state and the last comparison result for debugging.

---

## Contributing

Issues and pull requests are welcome. Useful areas include:

- Detecting moved paragraphs
- Optional OCR for scanned documents
- Exporting an annotated PDF report
- Testing and fixes for Firefox and Safari
- Translations

When reporting a comparison problem, please attach two small PDFs that reproduce it, if you can share them.

---

## License

- **PDF Compare** app code: [MIT License](LICENSE)
- **PDF.js** (embedded): © Mozilla Foundation, [Apache License 2.0](https://github.com/mozilla/pdf.js/blob/master/LICENSE)

---

## Disclaimer

PDF Compare is an independent project. It is not affiliated with, endorsed by or connected to Adobe Inc. *Adobe* and *Acrobat* are trademarks of Adobe Inc., and they are mentioned here only to describe the comparable functionality.

---

## Related projects

- **[PDF Lock](https://instantsolverlab.github.io/lockpdf/)**: lock a PDF against editing, offline, in a single HTML file.
