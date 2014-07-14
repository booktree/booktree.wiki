Typesetting systems / components which may be useful for this project.

Ideally, we should have a Javascript engines with PDF compilers.

- [Softcover](https://github.com/softcover/softcover): Markdown / LaTeX subset input. Output anything.

- [Magic Book Project](https://github.com/runemadsen/Magic-Book-Project): AsciiDoc input.

- [jsPDF](https://github.com/MrRio/jsPDF): PDF generation API, no LaTeX. No markdown, only Js API.
    Might be possible to use from a renderer.

- [wkhtmltopdf](https://github.com/wkhtmltopdf/wkhtmltopdf): WebKit based.
    Not much simpler to install than LaTeX, but does not require Md engines with LaTeX output.

- PhantomJS: can convert HTML + CSS to PDF, but only considers pixels, e.g.,
    links show as styled text.
