<img src="logo.svg" alt="" width="72">

# DdDesignReport

[![Go Reference](https://pkg.go.dev/badge/github.com/gvjavx/DdDesignReport.svg)](https://pkg.go.dev/github.com/gvjavx/DdDesignReport) [![coverage](https://codecov.io/gh/gvjavx/DdDesignReport/graph/badge.svg)](https://app.codecov.io/gh/gvjavx/DdDesignReport)

A reporting library with a drag-and-drop designer. Templates are designed in the browser, saved as JSON, and rendered by one Go core to **PDF, HTML, PNG, XLSX, XLS, CSV, plain text or receipt-printer commands (ESC/POS)** from Go, Java, Kotlin, Node.js, or any language over HTTP. Templates also go to and from JasperReports (`.jrxml`). MIT licensed.

**For software houses:** embed the designer in your application and your customers change their own invoice header, payslip columns or report-card layout, with no ticket to you. Easy mode, hideable buttons and replaceable interface text suit admins and staff who do not program.

The full documentation is in Indonesian: [README.md](README.md). This page covers what you need to start; the template format is described by its [JSON Schema](designer/template.schema.json) and summarised, with a tested example, in [llms.txt](llms.txt). What is new in each version: [CHANGELOG.md](CHANGELOG.md) (Indonesian).

**Start here:** [`examples/app`](examples/app) is a whole report feature in about 120 lines of Node.js with no framework: the designer on a page, one template per customer, preview with real data, PDF and Excel downloads, and receipts to a network printer or, through Web Serial, to a USB or Bluetooth one. `npm install && node server.js`. The step-by-step guide, with Laravel and common errors, is [INTEGRASI.md](INTEGRASI.md) (Indonesian).

## The designer

A standalone app with preview and export: download the binary for your system from the [latest GitHub Release](https://github.com/gvjavx/DdDesignReport/releases/latest) (`ddreport-linux-amd64`, `ddreport-darwin-arm64`, `ddreport-windows-amd64.exe`, ...), rename it to `ddreport`, then:

```sh
./ddreport -serve 127.0.0.1:8080      # open http://127.0.0.1:8080
```

The standalone app keeps your own templates on the server (**My templates**, in the `ddreport-templates` folder or `-templates`, with the last 20 versions of each), shows every font of `DDREPORT_FONTS` in its font menu, and opens and exports JasperReports `.jrxml` files.

Or embedded in your own web app (`npm install ddreport-designer`), with no dependencies and TypeScript types:

```js
import { createDesigner } from 'ddreport-designer'

const designer = createDesigner(document.getElementById('designer'), {
  template: savedTemplate,            // optional
  onChange: t => save(t),             // after every change
  fields: ['name', 'qty', 'price'],   // optional: the data fields in the Field menu (default: those of data)
  data: sampleData,                   // optional: sample data for charts and barcodes on the canvas, the Field menu,
                                      // and the preview's warning about fields the data does not have
  simple: true,                       // optional: easy mode for first-time users
  lang: 'id',                         // optional: Indonesian interface (default 'en')
})
designer.getTemplate()                // the JSON to send to your backend
```

It comes with 13 ready-made templates (invoice, sales report, receipt, payslip, certificate, letter, stock list, labels, receipt of payment, delivery note, school report, attendance list, profit and loss): `import invoice from 'ddreport-designer/templates/invoice.json'`. Options to hide tools, rename any text and change the colours are in the [package README](release/designer-README.md). `theme: 'inherit'` takes Bootstrap's colours, font and corners (dark mode too), and `hide: ['ribbon']` with `designer.run('bold')` and `onState` lets your own toolbar drive the designer; a full Bootstrap page is in [designer/bootstrap.html](designer/bootstrap.html).

## Rendering

**Go**

```go
import ddreport "github.com/gvjavx/DdDesignReport"

pdf, err := ddreport.Render(templateJSON, data, "pdf") // "pdf" | "html" | "png" | "xlsx" | "xls" | "csv" | "jrxml" | "escpos" | "txt"
missing, err := ddreport.Missing(templateJSON, data)  // fields the template uses that the data lacks: they print empty
```

**Node.js** (`npm install ddreport`; the binary for your system comes with it)

```js
const { createRenderer } = require('ddreport')
const renderer = createRenderer({ processes: 2 }) // keeps the renderer running between reports
const pdf = await renderer.render(template, data, 'pdf')
```

**Java and Kotlin** (Maven Central `io.github.gvjavx:ddreport`, plus the binary for your system with a classifier: `linux-x64`, `linux-arm64`, `windows-x64`, `windows-arm64`, `darwin-x64`, `darwin-arm64`)

```java
try (DdReport.Renderer renderer = new DdReport.Renderer()) {
    byte[] pdf = renderer.render(templateJson, dataJson, "pdf");
}
```

**Any language over HTTP** (PHP, Python, .NET, ...): run the render server, from the binary or as a Docker image (in every release from 0.3.0):

```sh
docker run -p 8080:8080 -e DDREPORT_TOKEN=a-long-secret ghcr.io/gvjavx/ddreport
```

```sh
curl -X POST "http://localhost:8080/render?format=pdf" \
  -H "Authorization: Bearer a-long-secret" \
  -d '{"template": {...}, "data": {...}}' -o report.pdf
```

The answer is the document, `400` with the error message, or `401` without the right token. Without `DDREPORT_TOKEN` anyone who can reach the port can render, so keep such a server on `127.0.0.1`; it then only answers to `localhost` and IP addresses, so a site that points its own name at your machine cannot use it. To reach it by a domain name, set the token. The designer on `/` takes the token from its address for preview and export: `http://server:8080/#token=a-long-secret`. The browser keeps that address, token included, in its history, so do not open it on a shared computer. Past four renders per processor waiting or running, the next gets `503` with `Retry-After: 5`. `GET /healthz` answers `ok` without the token. Every render, import and My templates request is logged to stderr in one line: `POST /render?format=pdf 200 48213B 85ms`. PHP, Python and C# examples are in the [README](README.md#backend); PHP templates read with `json_decode($json, true)` work as they are.

## Templates in short

- Sizes are in points; A4 is 595 × 842.
- Bands: `header` and `columnHeader` on every page, `groupHeader` / `groupFooter` around each group (`groupBy`, up to six levels), `detail` for each data row, `summary` after the last row, `footer` on every page.
- Placeholders: `{{field}}`, `{{customer.name}}`, `{{qty * price:2}}`, `{{sum(total)}}`, `{{count()}}`, `{{page}}` / `{{pages}}`, `{{date:dd MMMM yyyy}}`, `{{if(paid, 'PAID', 'DUE')}}`, `{{terbilang(total)}}` (Indonesian number words), `{{qris(shop.qris, total)}}` (a merchant's static QRIS code made dynamic for that amount, as the content of a `qr` barcode).
- Elements: text, table (including tables that repeat a row for each item of a list in the data), image, box, line, chart (bar, horizontal bar, line, pie, donut), QR code and Code 128, sub-report, and crosstab (`rowField`, `columnField`, `measure` such as `sum(total):0`, with totals).
- Colours can follow the data: `"color": "{{if(total < 0, '#dc2626', '#000000')}}"`; in the designer, *colour from data* in the properties panel.
- JasperReports: `ddreport -format jrxml` writes a template as a JasperReports 6 `.jrxml` (Groovy expressions, fields filled by a `JsonDataSource`), and `ddreport -from-jrxml` reads one back as a template (JasperReports 6 or 7, styles applied), noting what did not come over. Data tables and sub-reports become `jr:list`s, charts Jasper charts, `terbilang` a Groovy closure; from Jasper, charts, lists, crosstabs and `c ? a : b` come over. A `.jrxml` ddreport wrote reads back as the very template it came from. Also `ToJRXML` / `FromJRXML` in Go, `"jrxml"` in `render`, and `POST /import/jrxml`.
- In XLSX and XLS, bold text, number formats, alignment, cell colours, borders and merged cells (across and down) carry over; one sheet per group is an option. XLSX also carries pictures and barcodes, and charts as Excel charts with their data in them (XLS, the 2003 XML format, has no place for either).
- Bundled fonts (Roboto, Open Sans, Lato, Montserrat, Lora, Playfair Display, Great Vibes) are embedded in PDF and HTML; your own TrueType fonts can be added (`DDREPORT_FONTS`), and `node fontpack/download.mjs` fetches 100 more from Google Fonts into `ddreport-fonts`, which the binary uses by itself when `DDREPORT_FONTS` is not set. They are read only when a report uses them. The **⋯** button next to the designer's font menu chooses which fonts it lists (kept in the browser).
- Arabic and Hebrew print right to left in PDF, Arabic letters joined (use a font such as Amiri from the font pack), and Thai with its marks.
- PDF/A-2b with `"pdfA": true`. Every PDF is digitally signed when `DDREPORT_SIGN_CERT` and `DDREPORT_SIGN_KEY` name a PEM certificate and key (`ddreport.SignPDF` in Go).
- Large reports: 100 000 rows print to PDF in about 12 seconds on a 2017 laptop, peaking at about 500 MB: pages are drawn as soon as they are laid out (`go test -bench Large`).
- Receipt printers: format `escpos` gives ESC/POS commands for 58 and 80 mm thermal printers (send the bytes as they are, e.g. to port 9100 or `/dev/usb/lp0`), and `txt` the same layout as plain text for previews and dot-matrix printers. Texts land in the character columns their boxes cover, aligned and wrapped; 11 pt and over prints double height; QR and Code 128 are drawn by the printer, pictures as dots, then the paper is cut. 32 characters a line up to 60 mm paper, 48 up to 92 mm, 80 wider, or `"textColumns"`.
- AI assistants: `ddreport -mcp` is an [MCP](https://modelcontextprotocol.io) server on stdio with `template_guide` (llms.txt and the schema), `check_template` (misspelt properties, then a trial render) and `render_template`. Claude Code: `claude mcp add ddreport -- /path/to/ddreport -mcp`.
- A field the data does not have prints empty. `DDREPORT_STRICT=1` makes the binary and the server refuse such a report instead, naming the fields; the designer's preview names them too, given sample data.
- Pictures: format `png` draws all pages one under the other in one PNG (2 px per pt) to send in a chat such as WhatsApp; texts use the bundled fonts, as PDF/A does, and break where the PDF breaks them. Longer than about 12 A4 pages is refused.
- Servers: `DDREPORT_TIMEOUT` (default `2m`) stops a render that takes longer, with `503`, and a render whose client left stops at once (`ddreport.RenderContext` in Go); `DDREPORT_MAX_ROWS` refuses reports with more rows than that (`ddreport.MaxRows` in Go); the Docker image has a HEALTHCHECK (`ddreport -healthcheck 127.0.0.1:8080`).
- Templates from the community are welcome: see "Menyumbang template" in the [README](README.md#menyumbang-template).

## Tests

```sh
go test ./...                 # core, binary, templates, schema, regression tests
node designer/run-tests.mjs   # the designer in Chromium, Firefox and WebKit (needs Playwright)
```

Sending changes: [CONTRIBUTING.md](CONTRIBUTING.md).

## Author

DdDesignReport is made by Naufal Hilmi Abdurrahman. Other projects, and websites and apps built to order (web, Android, desktop, AI): [aufaltech.my.id](https://aufaltech.my.id/).
