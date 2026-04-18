# Layout Engine

The layout engine converts styled DOM nodes into positioned elements ready for PDF rendering.

## Module Structure

The layout engine is split into 12 modules under `src/layout/`:

| Module | Responsibility |
|--------|---------------|
| `engine.rs` | Dispatch core: `flatten_element()`, `route_element()`, types, entry points |
| `context.rs` | `LayoutContext`, `LayoutEnv`, `Viewport`, `ParentBox`, `ContainingBlock` |
| `block.rs` | `layout_block_element()` -- `display:block` / `inline-block` |
| `flex.rs` | `layout_flex_container()` -- `display:flex` |
| `grid.rs` | `layout_grid_container()` -- `display:grid` |
| `inline.rs` | `layout_inline_block_group()` |
| `table.rs` | `flatten_table()`, `TableCell` |
| `text.rs` | `collect_text_runs()`, `wrap_text_runs()`, text measurement |
| `images.rs` | Image/SVG loading, blur, base64 |
| `helpers.rs` | Pseudo-elements, `BackgroundFields`, list markers, positioning |
| `paginate.rs` | Pagination, page breaks |
| `math.rs` | LaTeX math layout |

### LayoutContext

`LayoutContext` flows through the layout tree, replacing scattered width/height/containing-block parameters. Contains the current available width, position, viewport dimensions, and parent box information.

### LayoutEnv

`LayoutEnv` bundles read-only environment data: CSS rules, font state, and counter state. Passed alongside `LayoutContext` to all layout functions.

### route_element

`route_element()` is the display-mode dispatcher. It inspects `display` on the computed style and routes to the appropriate layout function (`layout_block_element`, `layout_flex_container`, `layout_grid_container`, etc.).

### Text Metrics

Standard font metrics use per-family AFM data (Helvetica, Times, Courier), not a single approximation for all serif/monospace fonts.

### Bidirectional Text

Mixed LTR/RTL content (Arabic, Hebrew interleaved with Latin) is reordered per the Unicode Bidirectional Algorithm (UAX #9) via the `unicode-bidi` crate. `src/bidi.rs` takes a list of text runs in logical order and returns them in visual order, reversing RTL segments so they render correctly in a LTR PDF context. Triggered automatically when runs contain RTL characters or when the paragraph is marked `dir="rtl"`.

## Supported HTML Elements

| Category | Elements |
|----------|----------|
| Headings | `<h1>` through `<h6>` with default sizes and bold |
| Block containers | `<p>`, `<div>`, `<blockquote>`, `<pre>`, `<figure>`, `<figcaption>`, `<address>` |
| Semantic sections | `<section>`, `<article>`, `<nav>`, `<header>`, `<footer>`, `<main>`, `<aside>`, `<details>`, `<summary>` |
| Inline formatting | `<strong>`, `<b>`, `<em>`, `<i>`, `<u>`, `<small>`, `<sub>`, `<sup>`, `<code>`, `<abbr>`, `<span>` |
| Text decoration | `<del>`, `<s>` (strikethrough), `<ins>` (underline), `<mark>` (highlight) |
| Form controls | `<input>`, `<select>`, `<textarea>` with static visual rendering (borders, value/placeholder text) |
| Media | `<video>`, `<audio>` rendered as placeholder rectangles with play icon |
| Gauges | `<progress>`, `<meter>` with filled bar (meter supports `low`/`high` color thresholds) |
| Links | `<a>` with clickable PDF link annotations |
| Images | `<img>` with JPEG and PNG support (data URIs, local files, remote URLs) |
| SVG | Inline `<svg>` with shapes, paths, transforms, gradients, clip paths, viewBox |
| Line breaks | `<br>`, `<hr>` |
| Lists | `<ul>`, `<ol>` with nested support, `<li>`, `<dl>`, `<dt>`, `<dd>` |
| Tables | `<table>`, `<thead>`, `<tbody>`, `<tfoot>`, `<tr>`, `<td>`, `<th>`, `<caption>` with colspan, rowspan |

## Pipeline

```
DomNode[] + ComputedStyle → flatten_nodes() → LayoutElement[] → paginate() → Page[]
```

### flatten_nodes

Walks the DOM tree, resolving CSS styles and producing flat `LayoutElement` variants:

- `TextBlock`: paragraphs, headings, inline content
- `Container`: block-level nesting with background, border, padding, clip, and child elements
- `TableRow`: table rows with cells
- `GridRow`: CSS grid rows with container border support
- `FlexRow`: flexbox rows with per-cell border support
- `Image`: JPEG/PNG
- `Svg`: inline SVG
- `MathBlock`: LaTeX math expressions
- `ProgressBar`: `<progress>` and `<meter>`
- `HorizontalRule`: `<hr>`
- `PageBreak`: forced page breaks

### paginate

Splits the flat element list into pages based on content height. Handles:

- Margin collapsing (adjacent vertical margins merge per CSS spec, including collapse-through-root with the body/html margin-top)
- Chrome print-model body margins: `margin-top` applies only on page 1, `margin-bottom` only on the last page; left/right apply on every page
- `page-break-before` / `page-break-after` / `page-break-inside: avoid`
- Float regions (left/right)
- Repeating `<thead>` on every page spanned by a long table

## Text Wrapping

Function: `wrap_text_runs()`

1. Collects inline content as `TextRun` structs (text, font, size, color, bold, italic, underline, link URL)
2. Splits text into words at whitespace boundaries
3. Measures word width using TTF metrics (custom fonts) or AFM metrics (standard fonts)
4. Fits words onto lines, wrapping when exceeding available width
5. Supports hyphenation via `try_hyphenate()` with minimum character counts
6. Handles `white-space: pre` / `pre-wrap` (preserves newlines)
7. Applies `text-overflow: ellipsis` when `overflow: hidden` and `white-space: nowrap`

### Inline Content Collection

`collect_text_runs()` recursively walks inline children of a block element:

- Inherits font properties from parent styles
- Tracks link URLs through `<a>` elements
- Handles `::before` / `::after` pseudo-element content
- Splits at math element boundaries (elements with `data-math` attribute produce separate `MathBlock` elements)

## Flexbox

Function: `flatten_flex_container()`

### Supported Properties

| Property | Values |
|----------|--------|
| `flex-direction` | row, column, row-reverse, column-reverse |
| `flex-wrap` | wrap, nowrap |
| `justify-content` | flex-start, center, flex-end, space-between, space-around |
| `align-items` | flex-start, center, flex-end, stretch |
| `flex-grow` | number |
| `flex-shrink` | number |
| `flex-basis` | length, auto |
| `gap` | length |

### Layout Algorithm

1. Compute initial sizes from `flex-basis` or content width
2. Distribute remaining space using `flex-grow` ratios
3. Handle wrapping when items exceed container width
4. Apply `justify-content` spacing between items
5. Apply `align-items` vertical alignment within rows
6. Output as `FlexRow` elements with `FlexCell` children

## CSS Grid

Function: `flatten_grid_container()`, `resolve_grid_columns()`

### Track Resolution

Supports `grid-template-columns` with:

- Fixed widths: `200px`, `10em`
- Fractional units: `1fr`, `2fr`
- Auto sizing: `auto`
- Repeat: `repeat(3, 1fr)`, `repeat(auto-fill, 200px)`
- Minmax: `minmax(100px, 1fr)`

Algorithm:
1. Resolve fixed tracks to their declared size
2. Resolve `auto` tracks to minimum content width
3. Distribute remaining space among `fr` tracks proportionally

### Item Placement

Items are placed left-to-right, top-to-bottom into the resolved grid. Each row becomes a `GridRow` element.

## Table Layout

Function: `flatten_table()`

```html
<table>
  <thead>
    <tr><th>Name</th><th>Role</th><th>Status</th></tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">Alice</td>
      <td>Engineer</td>
      <td>Active</td>
    </tr>
    <tr>
      <td colspan="2">On project X</td>
    </tr>
  </tbody>
</table>
```

### Column Width Algorithm

1. Calculate minimum content width for each column
2. Distribute remaining table width proportionally
3. Respect explicit `width` on `<td>` / `<th>`
4. Handle `colspan` by distributing spanned width

### Row Layout

Each `<tr>` becomes a `TableRow` with `TableCell` children containing:
- Wrapped text lines
- Padding (top, bottom, left, right)
- Background color
- Border properties
- Colspan/rowspan tracking

### Border Modes

- `border-collapse: collapse`: borders between adjacent cells merge
- `border-collapse: separate`: each cell has independent borders with `border-spacing`

## Float Handling

Floats are tracked as `FloatRegion` structs with position and extent:

- `float: left`: element moves to left edge, subsequent content wraps right
- `float: right`: element moves to right edge, subsequent content wraps left
- `clear: left/right/both`: element moves below floated elements

## Page Breaks

The paginator respects CSS page-break properties:

- `page-break-before: always`: starts a new page before the element
- `page-break-after: always`: starts a new page after the element
- `page-break-inside: avoid`: tries to keep the element on one page (moves to next page if it doesn't fit)

## Special Elements

### Images

`load_image_from_element()` handles:
- Local files (relative to `base_path`)
- Data URIs (`data:image/png;base64,...`)
- Remote URLs (with `remote` feature, capped at 10 MB)
- Auto-sizing to available width while preserving aspect ratio

```html
<!-- Data URI -->
<img src="data:image/jpeg;base64,/9j/4AAQ..." width="200" height="150">

<!-- Local file (relative to base_path) -->
<img src="photo.jpg" width="300" height="200">

<!-- Remote URL (requires "remote" feature) -->
<img src="https://example.com/photo.jpg" width="300" height="200">
```

JPEG images are embedded with DCTDecode (native PDF). PNG images are decoded and re-compressed with FlateDecode. See [PDF Rendering](PDF-Rendering#images) for embedding details.

### SVG

Inline `<svg>` elements are parsed into an `SvgTree` AST and rendered directly to PDF drawing operators (not rasterized).

```html
<svg width="200" height="200" viewBox="0 0 100 100">
  <rect x="10" y="10" width="80" height="80" fill="#e74c3c" stroke="#333" stroke-width="2"/>
  <circle cx="50" cy="50" r="30" fill="#3498db"/>
  <path d="M 20 80 L 50 20 L 80 80 Z" fill="#2ecc71"/>
  <g transform="translate(50, 50) rotate(45)">
    <rect x="-10" y="-10" width="20" height="20" fill="#f39c12"/>
  </g>
</svg>
```

Supported elements: `<rect>`, `<circle>`, `<ellipse>`, `<line>`, `<polyline>`, `<polygon>`, `<path>` (full command set: M, L, H, V, C, S, Q, T, A, Z with relative variants), `<g>` groups with `transform` (translate, scale, rotate, matrix), `<text>` with style inheritance, `<image>` with embedded raster data, `<use>` references (depth-limited), `<defs>` with `<linearGradient>` and `<clipPath>`, and `viewBox` scaling with `preserveAspectRatio`.

SVG can also be used as CSS background via `background-image: url("data:image/svg+xml;...")`.

SVG content is automatically sanitized: `<script>`, `<foreignObject>`, and event handlers are stripped.

### Math

Elements with `data-math` attribute are parsed as LaTeX and rendered via the math engine. See [Math Engine](Math-Engine) for details.
