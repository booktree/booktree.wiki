Typesetting systems / components which may be useful for this project.

Fundamental features:

- one page HTML output
- multi page HTML output
- PDF output
- math support

Other desired features:

- EPUB, MOBI, etc. output
- Javascript based to allow preview as you type.
- number and reference equations, and floats like images and tables
- bibliography

Options:

- [GitBook](https://github.com/GitbookIO/gitbook).
    Marked based system, uses Calibre `ebook-convert` for formats other than HTML.

- Calibre ebook-convert: <http://manual.calibre-ebook.com/conversion.html>
    Used by GitBook for PDF output. Does an anything to internal format to anything conversion.

- [Softcover](https://github.com/softcover/softcover): Markdown / LaTeX subset input. Output anything.
    Similar to GitBook, but closed source viewer / sales server.
    Does not consider pull requests in reasonable amounts of time:
    <https://github.com/softcover/softcover/pull/94>
    <https://github.com/softcover/softcover/pull/103>
    <https://github.com/softcover/softcover/pull/104>

- [Magic Book Project](https://github.com/runemadsen/Magic-Book-Project): AsciiDoc input.

- [wkhtmltopdf](https://github.com/wkhtmltopdf/wkhtmltopdf): WebKit based.
    Not much simpler to install than LaTeX, but does not require Md engines with LaTeX output.
    Used by StackEdit.

- PhantomJS: can convert HTML + CSS to PDF, but only considers pixels, e.g.,
    links show as styled text.

- [https://github.com/manuels/texlive.js](https://github.com/manuels/texlive.js)
    TeX Live ported to browser Javascript port through Emscripten.

- [jsPDF](https://github.com/MrRio/jsPDF): PDF generation API, no LaTeX. No markdown, only Js API.
    Might be possible to use from a Markdown renderer, but this is likely hard.

- [PDFKit](https://github.com/devongovett/pdfkit): Seems similar to jsPDF.
