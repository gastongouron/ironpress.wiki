# Layout Engine

The layout engine converts styled DOM nodes into positioned elements ready for PDF rendering.

File: `src/layout/engine.rs`

## Pipeline

```
DomNode[] + ComputedStyle → flatten_nodes() → LayoutElement[] → paginate() → Page[]
```

### flatten_nodes

Walks the DOM tree, resolving CSS styles and producing flat `LayoutElement` variants:

- `TextBlock`: paragraphs, headings, inline content
- `TableRow`: table rows with cells
- `GridRow`: CSS grid rows
- `FlexRow`: flexbox rows
- `Image`: JPEG/PNG
- `Svg`: inline SVG
- `MathBlock`: LaTeX math expressions
- `ProgressBar`: `<progress>` and `<meter>`
- `HorizontalRule`: `<hr>`
- `PageBreak`: forced page breaks

### paginate

Splits the flat element list into pages based on content height. Handles:

- Margin collapsing (adjacent vertical margins merge per CSS spec)
- `page-break-before` / `page-break-after` / `page-break-inside: avoid`
- Float regions (left/right)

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

### SVG

Inline `<svg>` elements are parsed into an `SvgTree` AST and rendered directly to PDF drawing operators. Supports rect, circle, ellipse, line, polyline, polygon, path, text, and group elements with transforms and viewBox.

### Math

Elements with `data-math` attribute are parsed as LaTeX and rendered via the math engine. See [Math Engine](Math-Engine) for details.
