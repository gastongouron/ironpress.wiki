# Layout Engine

The layout engine converts styled DOM nodes into positioned elements ready for PDF rendering.

## Module Structure

The layout engine lives under `src/layout/` and is organized into top-level modules, several of which expand into subdirectories with their own internal modules.

### Top-level modules

| Module | Responsibility |
|--------|---------------|
| `engine.rs` | Dispatch core: `flatten_nodes()`, `flatten_element()`, `route_element()`, types, entry points |
| `context.rs` | `LayoutContext`, `LayoutEnv`, `Viewport`, `ParentBox`, `ContainingBlock` |
| `block.rs` | `layout_block_element()` -- `display:block` / `inline-block` |
| `flex.rs` | `layout_flex_container()` -- `display:flex` |
| `grid.rs` | `layout_grid_container()`, `resolve_grid_columns()` -- `display:grid` |
| `inline.rs` | `layout_inline_block_group_with_spacing()`, `layout_inline_mixed_sequence_with_env()` |
| `inline_box.rs` | `InlineBox`, `CenteredStroke` -- inline-level box paint and geometry |
| `inline_formatting.rs` | `InlineFormattingContext`, inline content segmentation and atomic layout |
| `table.rs` | `flatten_table()`, `anonymous_table_from_cells()` |
| `text.rs` | `wrap_text_runs()`, `InlineTextSequence`, text measurement, whitespace collapsing |
| `text_emphasis.rs` | `resolve_text_emphasis_metrics()` -- CSS `text-emphasis` mark geometry |
| `list_markers.rs` | `build_list_bullet_marker()`, `format_list_marker()` -- built-in list markers as vector shapes |
| `helpers.rs` | Pseudo-elements, overflow, BFC establishment, margin collapsing helpers |
| `paginate.rs` | `paginate()`, `paginate_with_context()`, page breaks |
| `math.rs` | `layout_math()` -- LaTeX math layout |
| `multicol.rs` | `layout_multicol_container()` -- CSS multi-column layout (see below) |
| `box_model.rs` | `ResolvedBoxDimensions` -- content-box / border-box dimension resolution |
| `cells.rs` | `CellContent`, `CellPaint` -- shared cell layout for table and grid cells |
| `flow_metrics.rs` | `BlockMargins` -- block-axis margin tracking for flow layout |
| `traversal.rs` | `LayoutTreeContext` -- inherited state threaded through DOM descent |
| `root_formatting.rs` | Root formatting-context construction after page geometry projection |
| `page_context.rs` | `PageGeometry`, `@page` rule resolution, page-margin boxes |
| `page_values.rs` | Page-scoped values: CSS GCPM `running()`, `string-set`, named strings |
| `print_scale.rs` | `PrintContentScale` -- browser print-to-page scaling for flow overflow |
| `units.rs` | `LayoutUnit` -- fixed-point CSS-px / pt conversion helpers |
| `roundoff.rs` | Floating-point comparison helpers for accumulated layout lengths |
| `vertical_text.rs` | `upright_lines()` -- vertical inline composition, `text-combine-upright` |

### Subdirectories

| Directory | Contents |
|-----------|----------|
| `elements/` | Concrete post-layout node types (`Container`, `TextBlock`, `Image`, `FlexRow`, `GridRow`, `TableRow`, `MulticolContainer`, etc.), background, placement, stacking, fragmentation, paint groups |
| `images/` | `loader.rs` (data-URI / file / remote loading), `placement.rs` (replaced-content sizing), `raster.rs` (crop, decode), `source.rs` (fetch, base64), `svg.rs` (SVG intrinsic sizing, viewBox sync) |
| `filter/` | CSS filter compositing pipeline: `paint_space.rs`, `raster_frame.rs`, `cells.rs`, `vector_source.rs`, plus `surface/` (canvas, clip, geometry, painter) and `materialize/` (page-level filter materialization) |
| `fragmentation/` | `forced_break.rs` (`split_flow_at_descendant_break()`), `graphical_overflow.rs` (`transfer_page_spanning_graphical_effects()`) |
| `grid/` | `fragmentation.rs` -- grid-specific fragmentation support |
| `inline/` | `row_cursor.rs` -- inline row cursor state |
| `inline_formatting/` | `flow.rs` (`layout_mixed_flow_children()`) |
| `multicol/` | `distribution.rs`, `fill.rs`, `flow.rs`, `fragments.rs`, `geometry.rs`, `items.rs`, `page_rows.rs`, `tests.rs` |
| `table/` | `collapsed_borders/` -- collapsed border conflict resolution and painting |
| `paginate/` | `measurement.rs` -- element height estimation for pagination |
| `page_context/` | `tests.rs` |
| `print_scale/` | `tests.rs` |
| `tests/` | Integration tests: atomic inline, filter cells, generated content, grid, inline selectors, paged breaks, root formatting, stacking, text decoration |

### LayoutContext

`LayoutContext` flows through the layout tree, replacing scattered width/height/containing-block parameters. Contains the current available width, position, viewport dimensions, and parent box information.

### LayoutEnv

`LayoutEnv` bundles read-only environment data: CSS rules, font state, and counter state. Passed alongside `LayoutContext` to all layout functions.

### route_element

`route_element()` is the display-mode dispatcher. It inspects `display` on the computed style and routes to the appropriate layout function (`layout_block_element`, `layout_flex_container`, `layout_grid_container`, `layout_multicol_container`, etc.).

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
- `MulticolContainer`: multi-column layout containers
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

`InlineTextSequence::collect()` and `collect_box_content()` recursively walk inline children of a block element:

- Inherits font properties from parent styles
- Tracks link URLs through `<a>` elements
- Handles `::before` / `::after` pseudo-element content
- Splits at math element boundaries (elements with `data-math` attribute produce separate `MathBlock` elements)

### Text Emphasis

`text_emphasis.rs` resolves CSS `text-emphasis` marks. `resolve_text_emphasis_metrics()` computes annotation geometry from the selected font face once on the final (fallback-split) text run, keeping inline layout and painting in agreement without repeated font-lookup allocations.

## Flexbox

Function: `layout_flex_container()`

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

Function: `layout_grid_container()`, `resolve_grid_columns()`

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

### Grid Fragmentation

`grid/fragmentation.rs` handles grid-specific fragmentation when a grid spans multiple pages.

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

### Collapsed Border Grid

The `table/collapsed_borders/` directory implements the CSS 2.1 collapsed border model:

- `model.rs`: `CellPlacement`, `GridBorderRun`, `CollapsedBorderTrack` -- the data model for border segments, cell IDs, and edge-axis indexing
- `conflict.rs`: `harmonize_candidates()`, `resolved_side()` -- conflict resolution when adjacent cells declare different border styles (wider borders win, then style precedence, then color)
- `grid.rs`: `ResolvedBorderGrid`, `BorderPaintOrder` -- the resolved grid of border segments with paint ordering to avoid double-painting at shared edges

## Multi-Column Layout

Function: `layout_multicol_container()`

Implements CSS multi-column layout (`column-count` / `column-width` / `columns`). The container's block-level children are laid out top-to-bottom filling column 1, then column 2, etc., with content distributed so columns end up roughly equal height.

### Supported Properties

- `column-count`, `column-width`, and the `columns` shorthand (used-column count derived per the CSS spec when both/either are present)
- `column-gap` (with a `normal` default of 1em)
- `column-rule` painted as a vertical stroke centered in each gap; `solid` paints as a filled bar, `dashed`/`dotted`/`double` as the matching styled line
- `column-span: all` -- a child spans every column as a full-width band that breaks the balanced flow (content before/after balances independently)
- `column-fill`: `balance` (default, equal column heights) and `auto` (sequential fill to the container height, last column short)

### Internal Modules

The `multicol/` directory splits the algorithm into focused sub-modules:

| Module | Responsibility |
|--------|---------------|
| `geometry.rs` | `resolve_columns()`, `column_x()`, `column_rule_x()` -- column count, widths, and horizontal positions |
| `items.rs` | `MultiColItem`, `child_multicol_info()` -- per-child classification (flowable content vs. column-span bands) |
| `distribution.rs` | Balanced height distribution across columns |
| `fill.rs` | `MulticolBlockFlow` -- sequential `column-fill: auto` flow with fragmentation at column boundaries |
| `flow.rs` | `BoxFragmentPlacement` -- positioned fragment placement within columns |
| `fragments.rs` | `make_column_container()`, `make_band_container()`, `make_fragment_box()`, `make_rule_container()` -- layout-node construction for columns, spanning bands, and column rules |
| `page_rows.rs` | `build_balanced_paginated_column_rows()`, `build_paginated_column_rows()` -- multi-page column row generation |

### Fragmentation

Under `column-fill: auto` with a definite height, a block box crossing a column boundary is fragmented (css-break-3 + css-multicol-1): the part that fits stays at the bottom of column N and the remainder continues at the top of N+1, with `box-decoration-break: slice` borders at the cut. Margins adjoining a column fragmentation break are truncated per css-break-3 section 4.2.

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

The `fragmentation/` directory provides additional support for forced breaks and graphical overflow across page boundaries:

- `split_flow_at_descendant_break()`: splits a flow container at a descendant's forced break point
- `transfer_page_spanning_graphical_effects()`: carries box-shadow, outline, and other graphical effects across page splits

## Filter / Paint Pipeline

The `filter/` directory implements CSS filter compositing over laid-out element subtrees. Layout supplies one semantic source tree; filter painting turns that tree into a `SourceGraphic` once, then applies the ordered filter list to the resulting surface.

### Architecture

- `paint_space.rs`: coordinate-space ownership for post-layout filter materialization -- keeps page coordinates, layer coordinates, and CSS transform hierarchies separate
- `raster_frame.rs`: raster frame geometry for filter output
- `cells.rs`: `retain_grid_cell_filter()` -- filter retention on grid/table cells
- `vector_source.rs`: `ExactVectorFilterSource` -- vector-based filter input
- `surface/`: the surface painting pipeline (canvas compositing, clip paths, geometry mapping, gradients, overflow, source graphic/border painting, text)
- `materialize/`: `materialize_page_filters()` -- page-level filter materialization with child-frame traversal

Individual boxes, glyphs, and replaced descendants are never filtered independently when CSS requires a group.

## List Markers

`list_markers.rs` provides built-in list markers as vector shapes rather than Unicode stand-ins. This prevents font fallback, glyph metrics, or text shaping from changing the marker appearance.

- `build_list_bullet_marker()`: creates disc, circle, and square bullet shapes for unordered lists
- `format_list_marker()`: formats ordered-list counters in decimal, `lower-alpha`, `upper-alpha`, `lower-roman`, `upper-roman`, and `@counter-style` custom systems

## Special Elements

### Images

The `images/` directory handles image loading, sizing, and format detection:

| Module | Responsibility |
|--------|---------------|
| `loader.rs` | `load_image_from_element()`, `load_image_bytes()` -- image parsing and layout assets |
| `source.rs` | Raster dimensions and base64 encoding helpers |
| `placement.rs` | `compute_image_placement()`, `compute_replaced_content_placement()` -- aspect-ratio-preserving sizing within available width |
| `raster.rs` | `crop_raster_asset()`, `decode_asset_to_rgba()` -- raster image cropping and decoding |
| `svg.rs` | `resolve_svg_image_size()`, `resolve_svg_element_size()`, `sync_svg_tree_to_layout_box()` -- SVG intrinsic sizing and viewBox alignment |

```html
<!-- Data URI -->
<img src="data:image/jpeg;base64,/9j/4AAQ..." width="200" height="150">

<!-- Local file (relative to base_path) -->
<img src="photo.jpg" width="300" height="200">

<!-- Remote URL (requires "remote" feature) -->
<img src="https://example.com/photo.jpg" width="300" height="200">
```

Every source above passes through the conversion-owned loader. Local files need
an authorized base or root. Remote sources follow the SSRF policy described in
[Resource Security](Resource-Security).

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
