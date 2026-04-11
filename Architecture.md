# Architecture

## Pipeline Overview

ironpress converts HTML/CSS/Markdown to PDF in 6 stages:

```
Input (HTML/MD) → Sanitize → Parse → Style → Layout → Render → PDF bytes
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

### Stage 4: Style Resolution (`src/style/computed.rs`, `src/parser/css.rs`)

CSS cascade with full selector matching:
- Parses `@page`, `@font-face`, `@media`, `@import` rules
- Resolves custom properties (`var()`)
- Evaluates `calc()` expressions
- Applies inheritance and defaults via `ComputedStyle`

### Stage 5: Layout (`src/layout/engine.rs`)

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

Pagination splits elements into `Page` structs based on available content height. Margins collapse per CSS spec.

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
├── system_fonts.rs     # System font discovery (fontdb + fc-match)
├── text.rs             # Text shaping via rustybuzz (HarfBuzz)
├── util.rs             # Shared helpers (base64 decoder)
├── parser/
│   ├── html.rs         # html5ever DOM builder
│   ├── css/            # CSS parser, selector matching, @rules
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
│   ├── engine.rs       # DOM → LayoutElement → Page pipeline
│   └── math.rs         # MathNode → MathGlyph layout engine
├── render/
│   ├── pdf.rs          # LayoutElement → PDF content streams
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
