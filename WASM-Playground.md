# WASM and Playground

ironpress compiles to WebAssembly for browser-side PDF generation.

## WASM Feature

Enable with:

```toml
[dependencies]
ironpress = { version = "1.5", default-features = false, features = ["wasm"] }
```

### Exported API

The package keeps the `htmlToPdf`, `markdownToPdf`, and `htmlToPdfCustom`
functions for simple calls. `HtmlConverter` is the reusable API for composing
page geometry, quality, sanitization, headers, footers, and fonts.

### Building

```bash
wasm-pack build --target web --no-default-features --features wasm
```

Produces:
- `pkg/ironpress_bg.wasm`: WASM binary
- `pkg/ironpress.js`: JS glue code
- `pkg/ironpress.d.ts`: TypeScript definitions

### Usage in JavaScript

```javascript
import init, { HtmlConverter } from './ironpress.js';

await init();

const converter = new HtmlConverter();
converter.pageSize('Letter');
converter.margin(36);
converter.footer('Page {page} of {pages}');

const pdfBytes = converter.htmlToPdf('<h1>Hello</h1><p>World</p>');
const blob = new Blob([pdfBytes], { type: 'application/pdf' });
const url = URL.createObjectURL(blob);
window.open(url);
converter.free();
```

### Usage with Markdown + Math

```javascript
const pdfBytes = converter.markdownToPdf(`
# Euler's Identity

$$e^{i\\pi} + 1 = 0$$
`);
```

### Optional font packs

The base module contains Latin, Arabic, Hebrew, and common Unicode coverage.
Full regional CJK and monochrome emoji coverage is distributed separately.

```javascript
const converter = new HtmlConverter();
const response = await fetch('/fonts/ironpress-font-cjk-jp.ttf');
const bytes = new Uint8Array(await response.arrayBuffer());
converter.addFontPack('cjk-jp', bytes);
const pdfBytes = converter.htmlToPdf("<p lang='ja'>日本語</p>");
```

The host owns downloading and caching. Ironpress never fetches a font pack
during conversion.

## Playground

Location: `playground/index.html`

Interactive web app for testing ironpress in the browser.

### Architecture

```
[Editor Panel]     [Preview Panel]
  textarea    →    WASM convert    →    PDF iframe
     ↑                                      ↑
  examples                              blob URL
  dropdown
```

### Features

- Split-panel UI: code editor on left, PDF preview on right
- Mode selector: HTML or Markdown
- Example loader with prebuilt templates:
  - Simple page
  - Invoice
  - Report
  - Markdown doc
  - Math paper (LaTeX formulas)
- Real-time PDF generation via WASM
- PDF download button
- Loading indicator during WASM initialization

### Example Templates

| Template | Content |
|----------|---------|
| Simple page | Basic HTML with heading and paragraph |
| Invoice | Styled invoice with table, flex layout, header/footer |
| Report | Multi-section report with charts, tables, flex metrics |
| Markdown doc | Full Markdown demo with headings, lists, code, links |
| Math paper | LaTeX formulas: quadratic, Gauss sum, Euler, integrals, matrices |

### Hosting

The playground is a single HTML file with no build step. Serve with any static file server:

```bash
cd playground
python3 -m http.server 8080
```

The WASM binary must be in the same directory. Build with `wasm-pack` first.

## Runtime notes

- Load and initialize the module once per page or worker
- PDF conversion runs synchronously on the main thread
- For large documents, consider using a Web Worker to avoid blocking the UI
- The `remote` feature is not available in WASM. Fetch bytes in host JavaScript
  and pass them to the converter.
