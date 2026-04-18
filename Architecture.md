# Architecture

## Pipeline Overview

ironpress converts HTML/CSS/Markdown to PDF in 6 stages:

```mermaid
graph LR
    A[HTML / Markdown] --> B[Sanitize]
    B --> C[Parse<br/>html5ever]
    C --> D[Style<br/>Cascade]
    D --> E[Layout<br/>Engine]
    E --> F[PDF 1.4]

    style A fill:#3498db,color:#fff,stroke:none
    style F fill:#27ae60,color:#fff,stroke:none
```

### Stage 1: Sanitization (`src/security/sanitizer.rs`)

Strips dangerous elements: `<script>`, `<iframe>`, event handlers (`onclick`, etc.), `javascript:` URLs. Runs before parsing to prevent injection.

### Stage 2: HTML Parsing (`src/parser/html.rs`)

Uses `html5ever` + `markup5ever_rcdom` to build a DOM tree. The internal DOM uses:

- `DomNode::Element(ElementNode)`: tag, attributes, children
- `DomNode::Text(String)`: text content

`<html>` and `<body>` wrappers are unwrapped. `<head>` is skipped (but `<style>` blocks are extracted).

### Stage 3: Markdown Parsing (`src/parser/markdown.rs`)

For Markdown input, `pulldown-cmark` converts to HTML first. Extensions enabled:
- GFM tables, strikethrough, task lists, footnotes
- LaTeX math (`$...$` inline, `$$...$$` display)

Math events are converted to `<span class="math-inline" data-math="...">` / `<div class="math-display" data-math="...">`.

### Stage 4: Style Resolution (`src/style/computed.rs`, `src/parser/css/`)

CSS cascade with full selector matching (tokenisation delegated to `lightningcss`):
- Parses `@page`, `@font-face`, `@media`, `@import` rules
- Resolves custom properties (`var()`)
- Evaluates `calc()` expressions
- Supports modern hex colors including 4-digit (`#rgba`) and 8-digit (`#rrggbbaa`) forms emitted by lightningcss
- Applies inheritance and defaults via `ComputedStyle`

### Stage 5: Layout (`src/layout/`)

The layout engine is split into 12 focused modules (previously a single 16,500-line `engine.rs`, now ~10,300 lines for the dispatch core):

```
src/layout/
├── mod.rs        — re-exports
├── context.rs    — LayoutContext, LayoutEnv, Viewport, ParentBox, ContainingBlock
├── block.rs      — layout_block_element (display:block/inline-block)
├── flex.rs       — layout_flex_container (display:flex)
├── grid.rs       — layout_grid_container (display:grid)
├── inline.rs     — layout_inline_block_group
├── table.rs      — flatten_table, TableCell
├── text.rs       — collect_text_runs, wrap_text_runs, text measurement
├── images.rs     — image/SVG loading, blur, base64
├── helpers.rs    — pseudo-elements, BackgroundFields, list markers, positioning
├── paginate.rs   — pagination, page breaks
├── math.rs       — LaTeX math layout
└── engine.rs     — dispatch core (flatten_element, route_element) + types + entry points
```

`LayoutContext` flows through the layout tree, replacing scattered width/height/containing-block parameters. `LayoutEnv` bundles rules, fonts, and counter_state.

Converts styled DOM nodes into positioned `LayoutElement`s:

```
LayoutElement::TextBlock  : paragraphs, headings, inline content
LayoutElement::TableRow   : table rows with cells
LayoutElement::GridRow    : CSS grid rows
LayoutElement::FlexRow    : flexbox rows
LayoutElement::Image      : JPEG/PNG images
LayoutElement::Svg        : inline SVG, SVG backgrounds
LayoutElement::MathBlock  : LaTeX math expressions
LayoutElement::ProgressBar: <progress>/<meter>
LayoutElement::HorizontalRule
LayoutElement::PageBreak
```

Pagination splits elements into `Page` structs based on available content height. Margins collapse per CSS spec, including margin-collapse-through-root (body/html margin-top merges with the first in-flow child's margin-top). Following Chrome's print model, body `margin-top` applies only on the first page and `margin-bottom` only on the last page; left/right margins apply on every page.

### Stage 6: PDF Rendering (`src/render/`)

Generates PDF 1.4 with:
- 14 standard fonts (Helvetica, Times, Courier families + Symbol)
- Custom font embedding as CIDFontType2/Identity-H with glyph subsetting and ToUnicode CMap
- Text shaping via HarfBuzz (rustybuzz) for correct ligatures and kerning
- System font discovery via fontdb + fontconfig fallback
- Link annotations, heading bookmarks (PDF outlines)
- Image embedding (JPEG DCTDecode, PNG FlateDecode)
- Background images (SVG and raster) with blur filter pipeline
- Gradient shading (linear/radial) via shared shading helpers
- SVG rendering with `<image>`, `<use>`, arc paths, `<linearGradient>`, `<clipPath>`, `preserveAspectRatio`
- Opacity via ExtGState

## Module Map

```
src/
├── lib.rs              # Public API (html_to_pdf, markdown_to_pdf, HtmlConverter)
├── types.rs            # PageSize, Margin, Color
├── error.rs            # IronpressError
├── fonts.rs            # Adobe Font Metrics (AFM) for standard fonts
├── system_fonts.rs     # System font discovery (fontdb + fc-match, cached)
├── text.rs             # Text shaping via rustybuzz (HarfBuzz)
├── bidi.rs             # Unicode Bidi Algorithm (UAX #9) for mixed LTR/RTL runs
├── util.rs             # Shared helpers (base64 decoder)
├── parser/
│   ├── html.rs         # html5ever DOM builder
│   ├── css/            # CSS parser (lightningcss), selector matching, @rules, @media, @page, @import
│   ├── markdown.rs     # pulldown-cmark wrapper with math support
│   ├── math.rs         # LaTeX → MathNode AST parser
│   ├── dom.rs          # DomNode, ElementNode, HtmlTag enum
│   ├── svg.rs          # SVG element parser
│   ├── jpeg.rs         # JPEG decoder for PDF embedding
│   ├── png.rs          # PNG decoder (IHDR, IDAT, palette)
│   └── ttf.rs          # TrueType font parser (cmap, metrics)
├── style/
│   ├── computed.rs     # CSS property resolution, ComputedStyle
│   └── resolve.rs      # Length/unit resolution (calc, rem, vw/vh)
├── layout/
│   ├── mod.rs          # Re-exports
│   ├── context.rs      # LayoutContext, LayoutEnv, Viewport, ParentBox, ContainingBlock
│   ├── engine.rs       # Dispatch core (flatten_element, route_element) + types + entry points
│   ├── block.rs        # layout_block_element (display:block/inline-block)
│   ├── flex.rs         # layout_flex_container (display:flex)
│   ├── grid.rs         # layout_grid_container (display:grid)
│   ├── inline.rs       # layout_inline_block_group
│   ├── table.rs        # flatten_table, TableCell
│   ├── text.rs         # collect_text_runs, wrap_text_runs, text measurement
│   ├── images.rs       # Image/SVG loading, blur, base64
│   ├── helpers.rs      # Pseudo-elements, BackgroundFields, list markers, positioning
│   ├── paginate.rs     # Pagination, page breaks
│   └── math.rs         # LaTeX math layout (MathNode → MathGlyph)
├── render/
│   ├── pdf.rs          # LayoutElement → PDF content streams
│   ├── pdf/
│   │   └── layout_elements.rs  # Per-LayoutElement PDF emission helpers
│   ├── svg_to_pdf.rs   # SVG tree → PDF drawing operators
│   ├── background.rs   # Background image/blur pipeline
│   ├── pdf_fonts.rs    # Font subsetting and CIDFont embedding
│   ├── shading.rs      # Shared gradient shading helpers
│   └── svg_geometry.rs # SVG viewport/viewBox placement math
├── security/
│   └── sanitizer.rs    # HTML sanitization
└── bin/
    └── cli.rs          # CLI binary
```

## Data Flow

```
markdown_to_pdf("# Title\n\n$x^2$")
  │
  ├─ markdown_to_html()          → "<h1>Title</h1><p><span data-math='x^2'>...</span></p>"
  ├─ sanitize_html()             → (safe HTML)
  ├─ parse_html_with_styles()    → ParseResult { nodes, stylesheets }
  ├─ parse_stylesheet()          → Vec<CssRule>
  ├─ layout_with_rules_and_fonts()
  │    ├─ flatten_nodes()        → Vec<LayoutElement>
  │    │    ├─ TextBlock (heading)
  │    │    ├─ TextBlock (text before math)
  │    │    ├─ MathBlock (x²)
  │    │    └─ TextBlock (text after math)
  │    └─ paginate()             → Vec<Page>
  └─ render_pdf_to_writer_full() → PDF bytes
```

## Security

File: `src/security/sanitizer.rs`

HTML is sanitized by default before conversion. Sanitization can be disabled with `.sanitize(false)` if you trust the input.

### Element sanitization

| Action | Targets |
|--------|---------|
| Stripped | `<script>`, `<iframe>`, `<object>`, `<embed>`, `<form>` |
| Preserved | `<style>` (but dangerous CSS removed) |
| Cleaned | Event handlers (`onclick`, `onload`, etc.) removed from all elements |
| Neutralized | `javascript:` URLs |

### SVG sanitization

Inline `<svg>` blocks are additionally sanitized: `<script>`, `<foreignObject>`, `<use>`, `<image>`, `<style>`, and event handlers are stripped.

### Resource limits

| Resource | Limit |
|----------|-------|
| Input HTML size | 10 MB |
| DOM nesting depth | 100 levels |
| Remote resource size | 10 MB per resource |
| PNG IDAT decompression | 50 MB |
| CSS `@import` cumulative payload | 10 MB |

### CSS sanitization

- External `url()` and `expression()` removed from `<style>` blocks
- `@import` and `@font-face` load local files only by default (paths sandboxed to `base_dir`)
- Remote URLs require the `remote` feature flag

### Font safety

TTF parser validates font metrics and uses checked arithmetic to prevent overflows.

## Async API

Enable the `async` feature for async file I/O:

```toml
ironpress = { version = "1.4", features = ["async"] }
```

```rust
ironpress::convert_file_async("input.html", "output.pdf").await.unwrap();
ironpress::convert_markdown_file_async("input.md", "output.pdf").await.unwrap();
```

The HTML parsing, layout, and rendering remain synchronous (CPU-bound). Async is used for file reads and writes via tokio.

## Remote Resources

Enable the `remote` feature to load images and fonts from HTTP/HTTPS URLs:

```toml
ironpress = { version = "1.4", features = ["remote"] }
```

```html
<img src="https://example.com/logo.png" width="200" height="100">

<style>
  @font-face {
    font-family: "RemoteFont";
    src: url("https://example.com/font.ttf");
  }
</style>
```

Remote resources are capped at 10 MB each. Without the `remote` feature, remote URLs are silently ignored (no network requests are made). The `remote` feature is not available in WASM builds.
