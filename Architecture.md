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

The layout engine spans 40+ modules organized into subdirectories (previously a single 16,500-line `engine.rs`, now ~13,300 lines for the dispatch core):

```
src/layout/
├── mod.rs              — re-exports
├── engine.rs           — dispatch core (flatten_element, route_element) + types + entry points
├── context.rs          — LayoutContext, LayoutEnv, Viewport, ParentBox, ContainingBlock
├── block.rs            — layout_block_element (display:block/inline-block)
├── flex.rs             — layout_flex_container (display:flex)
├── grid.rs             — layout_grid_container (display:grid)
├── grid/               — grid fragmentation
├── inline.rs           — layout_inline_block_group
├── inline/             — row_cursor
├── inline_box.rs       — inline box model
├── inline_formatting.rs— inline formatting context
├── inline_formatting/  — flow helpers
├── table.rs            — flatten_table, TableCell
├── table/collapsed_borders/ — collapsed border conflict resolution, grid, model
├── text.rs             — collect_text_runs, wrap_text_runs, text measurement
├── text_emphasis.rs    — CSS text-emphasis marks
├── vertical_text.rs    — vertical writing modes
├── images/             — image/SVG loading, placement, raster, source (replaces images.rs)
├── helpers.rs          — pseudo-elements, BackgroundFields, positioning
├── list_markers.rs     — list marker vector shapes (disc, circle, square, etc.)
├── paginate.rs         — pagination, page breaks
├── paginate/           — measurement helpers
├── math.rs             — LaTeX math layout
├── elements/           — concrete layout node structs (see below)
├── filter/             — CSS filter pipeline (blur, drop-shadow, surface compositing)
├── multicol.rs         — CSS multi-column layout entry
├── multicol/           — distribution, fill, flow, fragments, geometry, items, page_rows
├── fragmentation/      — forced breaks, graphical overflow
├── page_context.rs     — @page rule context
├── page_values.rs      — @page descriptor values
├── print_scale.rs      — print-fit scaling
├── flow_metrics.rs     — margin collapsing, MarginHolder trait
├── box_model.rs        — box model geometry
├── cells.rs            — cell layout helpers
├── root_formatting.rs  — root formatting context (ICB)
├── roundoff.rs         — subpixel rounding
├── traversal.rs        — tree traversal utilities
├── units.rs            — layout unit conversions
└── tests/              — integration tests
```

`LayoutContext` flows through the layout tree, replacing scattered width/height/containing-block parameters. `LayoutEnv` bundles rules, fonts, and counter_state.

Converts styled DOM nodes into a heterogeneous layout tree. `LayoutElement` is a trait (not an enum), with concrete structs in `src/layout/elements/`:

```
TextBlock           — paragraphs, headings, inline content
TableRow / Table    — table rows with cells, collapsed border geometry
GridRow / GridContent — CSS grid rows
FlexRow / FlexContent — flexbox rows
Container           — nested block containers with children
Image / Svg         — JPEG/PNG images, inline SVG
MathBlock           — LaTeX math expressions
ProgressBar         — <progress>/<meter>
HorizontalRule      — <hr>
ColumnRule           — column-rule between multicol columns
PageBreak           — forced page breaks
MulticolContainer   — CSS multi-column containers
```

Each struct owns its data and exposes shared behavior via capability traits (`MarginHolder`, `InlineFlowExtent`, `ReplacedElement`, etc.). Visitor dispatch (`LayoutVisitor`) is the single object-safe boundary.

Additional layout subsystems:
- **Multicol** (`src/layout/multicol/`): CSS multi-column layout with column balancing, fragmentation, and column rules
- **Filter pipeline** (`src/layout/filter/`): CSS filter effects (blur, drop-shadow) with surface compositing, raster frames, and paint-space calculations
- **Collapsed table borders** (`src/layout/table/collapsed_borders/`): border conflict resolution per CSS 2.1 spec
- **Text emphasis** (`src/layout/text_emphasis.rs`): CSS `text-emphasis` marks
- **List markers** (`src/layout/list_markers.rs`): list marker glyphs as vector shapes (disc, circle, square, etc.)

Pagination splits elements into `Page` structs based on available content height. Margins collapse per CSS spec, including margin-collapse-through-root (body/html margin-top merges with the first in-flow child's margin-top). Following Chrome's print model, body `margin-top` applies only on the first page and `margin-bottom` only on the last page; left/right margins apply on every page.

### Stage 6: PDF Rendering (`src/render/`)

Generates PDF 1.4 with:
- 14 standard fonts (Helvetica, Times, Courier families + Symbol)
- Custom font embedding as CIDFontType2/Identity-H with glyph subsetting and ToUnicode CMap
- Type 3 fonts for list marker glyphs (`type3_fonts.rs`)
- Text shaping via HarfBuzz (rustybuzz) for correct ligatures and kerning
- Origin-aware text decorations (`text_decoration/`, `text_support/decoration/`) with ink-skip logic
- System font discovery via fontdb + fontconfig fallback
- Link annotations, heading bookmarks (PDF outlines)
- Image embedding (JPEG DCTDecode, PNG FlateDecode) with raster quality DPI control (`RasterQuality`)
- Background images (SVG and raster) with blur filter pipeline
- @page backgrounds with `:first`/`:left`/`:right`/`:blank` pseudo-class selectors
- Gradient shading (linear/radial/conic) via shared shading helpers; conic gradients in `conic_gradients.rs`
- SVG rendering with `<image>`, `<use>`, arc paths, `<linearGradient>`, `<clipPath>`, `preserveAspectRatio`
- CSS filter rendering pipeline (`render/filter/`): color matrix, color-space conversions, surface compositing
- Blend modes (`blend.rs`) via ExtGState
- Opacity via ExtGState
- Stacking context and compositing (`stacking.rs`, `compositing.rs`)
- Border rendering subsystem (`border_geometry/`, `border_paint/`, `border_images/`)
- Pattern fills (`patterns/`) for tiled backgrounds
- Mask geometry and paint for clipping and luminance masks

## Module Map

```
src/
├── lib.rs                # Public API (html_to_pdf, markdown_to_pdf, HtmlConverter)
├── cli.rs                # CLI binary entry point
├── types.rs              # PageSize, Margin, Color
├── error.rs              # IronpressError
├── fonts.rs              # Adobe Font Metrics (AFM) for standard fonts
├── system_fonts.rs       # System font discovery (fontdb + fc-match, cached)
├── text.rs               # Text shaping via rustybuzz (HarfBuzz)
│   └── run_coalescing.rs # Merge adjacent same-style text runs
├── bidi.rs               # Unicode Bidi Algorithm (UAX #9) for mixed LTR/RTL runs
├── util.rs               # Shared helpers (base64 decoder)
│
├── parser/
│   ├── html.rs           # html5ever DOM builder
│   ├── dom.rs            # DomNode, ElementNode, HtmlTag enum
│   ├── markdown.rs       # pulldown-cmark wrapper with math support
│   ├── math.rs           # LaTeX → MathNode AST parser
│   ├── svg.rs            # SVG element parser
│   ├── jpeg.rs           # JPEG decoder for PDF embedding
│   ├── png.rs            # PNG decoder (IHDR, IDAT, palette)
│   ├── ttf.rs            # TrueType font parser (cmap, metrics)
│   └── css/              # CSS parser (lightningcss), selector matching, @rules
│       ├── mod.rs        # Top-level CSS parsing
│       ├── lightning.rs  # lightningcss integration
│       ├── selectors.rs  # Selector matching
│       ├── rules.rs      # @-rule parsing
│       ├── values.rs     # CSS value parsing
│       ├── model.rs      # CssRule model types
│       ├── page.rs       # @page rules
│       ├── page_descriptors.rs # @page descriptor parsing
│       ├── media.rs      # @media evaluation
│       ├── imports.rs    # @import resolution
│       ├── inline/       # Inline style parsing (border-image)
│       └── math/         # calc() / CSS math functions (ast, parser, evaluate)
│
├── style/
│   ├── mod.rs            # Re-exports
│   ├── computed.rs       # CSS property resolution, ComputedStyle
│   ├── computed/         # Computed-value sub-modules
│   │   ├── borders/      # Border computed values (declaration, mapping, values)
│   │   ├── filter.rs     # CSS filter function resolution
│   │   ├── gradient_geometry.rs # Gradient endpoint computation
│   │   ├── text_decoration.rs   # text-decoration computed values
│   │   └── transforms.rs        # CSS transform resolution
│   ├── resolve/          # Length/unit resolution (calc, rem, vw/vh)
│   │   ├── mod.rs
│   │   └── tests.rs
│   ├── defaults.rs       # UA default styles (heading sizes, margins)
│   ├── font_metrics.rs   # Font metric queries for ex/ch/ic units
│   ├── html_cascade.rs   # HTML presentational-hint cascade
│   └── raster_quality.rs # RasterQuality DPI control for image rendering
│
├── layout/
│   ├── mod.rs            # Re-exports
│   ├── engine.rs         # Dispatch core (~13,300 lines)
│   ├── context.rs        # LayoutContext, LayoutEnv, Viewport, ContainingBlock
│   ├── block.rs          # display:block / inline-block
│   ├── flex.rs           # display:flex
│   ├── grid.rs           # display:grid
│   ├── grid/             # Grid fragmentation
│   ├── inline.rs         # Inline block groups
│   ├── inline/           # Row cursor
│   ├── inline_box.rs     # Inline box model
│   ├── inline_formatting.rs # Inline formatting context
│   ├── inline_formatting/   # Flow helpers
│   ├── table.rs          # Table layout
│   ├── table/collapsed_borders/ # Collapsed border conflict, grid, model
│   ├── text.rs           # Text runs, wrapping, measurement
│   ├── text_emphasis.rs  # CSS text-emphasis marks
│   ├── vertical_text.rs  # Vertical writing modes
│   ├── math.rs           # LaTeX math layout
│   ├── helpers.rs        # Pseudo-elements, positioning
│   ├── list_markers.rs   # List marker vector shapes
│   ├── paginate.rs       # Pagination, page breaks
│   ├── paginate/         # Measurement helpers
│   ├── elements/         # Concrete layout node structs (trait-based)
│   │   ├── mod.rs        # LayoutElement trait + re-exports
│   │   ├── text.rs       # TextBlock
│   │   ├── container.rs  # Container (nested children)
│   │   ├── flex.rs       # FlexRow, FlexContent
│   │   ├── grid.rs       # GridRow, GridContent
│   │   ├── table.rs      # TableRow, Table, collapsed borders
│   │   ├── media.rs      # Image, Svg, ReplacedContent
│   │   ├── multicol.rs   # MulticolContainer, MulticolColumn
│   │   ├── misc.rs       # HorizontalRule, MathBlock, ProgressBar, ColumnRule
│   │   ├── metadata.rs   # PageBreak, NamedString, RunningElement
│   │   ├── background.rs # BackgroundBox geometry
│   │   ├── placement.rs  # FragmentPlacement
│   │   ├── fragmentation.rs # Box fragmentation
│   │   ├── principal.rs  # PrincipalBox trait
│   │   ├── stacking.rs   # Stacking context participation
│   │   └── properties.rs # Property accessors + properties/paint_group.rs
│   ├── images/           # Image loading, placement, raster, SVG source
│   ├── filter/           # CSS filter pipeline
│   │   ├── mod.rs        # Filter dispatch
│   │   ├── materialize/  # Filter materialization (child frames, traversal)
│   │   └── surface/      # Surface compositing (canvas, clip, geometry, painter)
│   ├── multicol/         # Multi-column layout (distribution, fill, flow, fragments, geometry)
│   ├── fragmentation/    # Forced breaks, graphical overflow
│   ├── page_context.rs   # @page rule context
│   ├── page_values.rs    # @page descriptor values
│   ├── print_scale.rs    # Print-fit scaling
│   ├── flow_metrics.rs   # Margin collapsing
│   ├── box_model.rs      # Box model geometry
│   ├── cells.rs          # Cell layout helpers
│   ├── root_formatting.rs # Root formatting context
│   ├── roundoff.rs       # Subpixel rounding
│   ├── traversal.rs      # Tree traversal utilities
│   ├── units.rs          # Layout unit conversions
│   └── tests/            # Integration tests
│
├── render/
│   ├── mod.rs            # Re-exports
│   ├── pdf/              # PDF content stream generation
│   │   ├── mod.rs        # Top-level PDF rendering (was pdf.rs)
│   │   ├── document.rs   # PDF document structure
│   │   ├── writer.rs     # Low-level PDF object writer
│   │   ├── writer_output.rs # Writer output buffering
│   │   ├── writer_images/    # Image stream writing (cache, scale, streams)
│   │   ├── writer_masks.rs   # Mask writing (coverage, radial)
│   │   ├── writer_masks/
│   │   ├── resources.rs  # PDF resource dictionaries
│   │   ├── layout_elements.rs # Per-element PDF emission dispatch
│   │   ├── page_elements/     # Page-level element rendering (container, flex, media, tables, text)
│   │   ├── container.rs       # Container rendering + container/ (flex, media, nested, text)
│   │   ├── flow_layout.rs     # Normal flow layout rendering
│   │   ├── stacking.rs        # Stacking context rendering
│   │   ├── compositing.rs     # Blend mode compositing
│   │   ├── clipping.rs        # Clip path rendering
│   │   ├── occlusion.rs       # Occlusion culling
│   │   ├── transforms.rs      # CSS transform rendering
│   │   ├── projection.rs      # 3D projection
│   │   ├── backgrounds.rs     # Background painting
│   │   ├── background_images.rs # Background image rendering
│   │   ├── shadows.rs         # Box shadow rendering
│   │   ├── flex_cell_shadows.rs # Flex/cell shadow effects
│   │   ├── cell_effects.rs    # Table cell effects
│   │   ├── border_geometry/   # Border geometry (scrollbars, square, stroke)
│   │   ├── border_paint/      # Border painting (bevel, column rules, side paint, uniform)
│   │   ├── border_images/     # Border image rendering (raster, source)
│   │   ├── border_support.rs  # Border helpers
│   │   ├── table_borders/     # Collapsed table border rendering (background, geometry, strokes)
│   │   ├── nested_rows/       # Nested row rendering (grid, table)
│   │   ├── linear_gradients.rs    # Linear gradient rendering
│   │   ├── radial_gradients.rs    # Radial gradient rendering
│   │   ├── conic_gradients.rs     # Conic gradient rendering
│   │   ├── function_gradients.rs  # CSS gradient function evaluation
│   │   ├── gradient_support.rs    # Gradient helpers
│   │   ├── gradient_rasters.rs    # Gradient rasterization
│   │   ├── affine_solids.rs       # Affine solid fills
│   │   ├── masks.rs          # Mask rendering
│   │   ├── mask_geometry.rs  # Mask geometry computation
│   │   ├── mask_paint.rs     # Mask painting
│   │   ├── patterns.rs       # Pattern fill dispatch
│   │   ├── patterns/         # Pattern subsystem (layers, objects, paint, writer)
│   │   ├── images.rs         # Image rendering
│   │   ├── raster_effects.rs # Raster effect rendering
│   │   ├── raster_placement.rs # Raster placement
│   │   ├── pdf_text.rs       # Text rendering dispatch
│   │   ├── text_runs.rs      # Text run rendering
│   │   ├── text_lines.rs     # Text line rendering
│   │   ├── text_baselines.rs # Baseline alignment
│   │   ├── text_shaping.rs   # Shaped text output
│   │   ├── text_support.rs   # Text helpers + decoration/ (stroke)
│   │   ├── line_metrics.rs   # Line metric computation
│   │   ├── type3_fonts.rs    # Type 3 fonts for list markers
│   │   ├── math.rs           # Math expression rendering
│   │   ├── geometry/         # Geometry helpers (boxes, rounded corners)
│   │   ├── page_marks.rs     # Crop/bleed marks
│   │   ├── page_paint_plan.rs # Page painting order
│   │   └── tests/            # Render tests
│   ├── pdf_fonts.rs      # Font subsetting and CIDFont embedding
│   ├── pdf_syntax.rs     # PDF syntax helpers
│   ├── svg_to_pdf.rs     # SVG tree → PDF drawing operators
│   ├── svg_geometry.rs   # SVG viewport/viewBox placement math
│   ├── background.rs     # Background image/blur pipeline
│   ├── background/       # Background subsystem (bleed, tiles)
│   ├── blend.rs          # Blend mode definitions
│   ├── blur/             # Blur effects (box shadows, discrete, drop shadow, glyphs, images, surface, SVG)
│   ├── borders/          # Border rendering (geometry, styles)
│   ├── curves.rs         # Bezier curve utilities
│   ├── filter/           # Filter rendering (color, color space, surface)
│   ├── gradient_sampling.rs # Gradient color sampling
│   ├── raster_pixels.rs  # Raster pixel operations
│   ├── raster_scale.rs   # Raster scaling
│   ├── shading.rs        # Shared gradient shading helpers
│   ├── text_decoration.rs    # Text decoration rendering
│   └── text_decoration/      # Ink-skip logic
│
├── security/
│   ├── mod.rs            # Re-exports
│   ├── sanitizer.rs      # HTML sanitization
│   ├── sanitizer/        # Sanitizer tests
│   ├── network.rs        # Remote transport and SSRF controls
│   └── resources/        # Resource policy, loader, CSS rewriting, tests
│
└── bin/
    └── cli.rs            # CLI binary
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

Files: `src/security/sanitizer.rs`, `src/security/resources/`, and
`src/security/network.rs`.

HTML is sanitized by default before conversion. Sanitization can be disabled with `.sanitize(false)` if you trust the input.

HTML sanitization, local-file access, and remote access are separate controls.
See [Resource Security](Resource-Security) for the complete policy and the
1.5.1 migration note.

### Element sanitization

| Action | Targets |
|--------|---------|
| Stripped | `<script>`, `<iframe>`, `<object>`, `<embed>`, `<form>` |
| Preserved | `<style>` (but dangerous CSS removed) |
| Cleaned | Event handlers (`onclick`, `onload`, etc.) removed from all elements |
| Neutralized | `javascript:` URLs |

### SVG sanitization

Inline SVG blocks are additionally sanitized. Script-capable elements and
event handlers are removed. Nested image references use the same resource
policy as HTML and CSS images.

### Resource limits

| Resource | Limit |
|----------|-------|
| Input HTML size | 10 MB |
| DOM nesting depth | 500 levels |
| Remote resource size | 10 MB per resource |
| PNG IDAT decompression | 50 MB |
| CSS `@import` cumulative payload | 10 MB |

### CSS sanitization

- `expression()` and unsupported URL schemes are removed.
- CSS `url()` references pass through the shared resource policy.
- CSS `@import` remains local-only and confined to the authorized root.
- Remote fonts and images require the `remote` feature.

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
ironpress = { version = "1.5.1", features = ["remote"] }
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

Starting with 1.5.1, non-public addresses are denied by default. Redirects are
checked again, resolved addresses are pinned to the connection, and each body
is capped at 10 MB by default. Without `remote`, no network request is made and
the optional network dependencies are not compiled. The feature is unavailable
in WASM builds.

See [Resource Security](Resource-Security) for configuration examples, proxy
behavior, and server deployment guidance.
