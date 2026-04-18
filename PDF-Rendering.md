# PDF Rendering

ironpress generates PDF 1.4 files directly from layout elements, with no intermediate formats.

File: `src/render/pdf.rs`

## PDF Structure

A minimal ironpress PDF contains:

```
%PDF-1.4
[Font objects]       (Helvetica, Times, Courier, Symbol + custom)
[Font dictionary]    (maps font names to objects)
[Page objects]       (content stream + resources)
[Pages object]       (/Type /Pages, /Count, /Kids)
[Outlines object]    (bookmarks from headings)
[Catalog object]     (/Type /Catalog, /Pages, /Outlines)
xref table
trailer
%%EOF
```

## PdfWriter

Internal struct managing PDF object allocation and serialization.

### Key Methods

| Method | Description |
|--------|-------------|
| `new()` | Initialize writer |
| `add_ttf_font(name, ttf)` | Register custom TrueType font |
| `add_image_object(data, w, h, format, png_meta)` | Add image XObject |
| `add_page(content, size, annotations, images, gstates, shadings)` | Add page with resources |
| `finish_to_writer(out)` | Write complete PDF to `std::io::Write` |

### Object Management

Objects are stored as strings with sequential IDs. Binary objects (images, fonts) are stored separately and written with their exact byte length.

## Content Streams

Each page has a content stream with PDF operators:

### Text Rendering

Each line of text is rendered within a single BT/ET block, eliminating positioning errors from multiple BT/ET pairs per line.

```
BT                          % Begin text
/Helvetica 12 Tf            % Select font and size
100 700 Td                  % Move to position
(Hello World) Tj            % Show string
ET                          % End text
```

For custom fonts, text is encoded as hex strings with CID font operators.

### Graphics

```
q                           % Save graphics state
0.8 0.2 0.2 rg             % Set fill color (RGB)
100 600 200 50 re           % Rectangle path
f                           % Fill
Q                           % Restore graphics state
```

### Paths and Shapes

| Operator | Description |
|----------|-------------|
| `x y m` | Move to |
| `x y l` | Line to |
| `x1 y1 x2 y2 x3 y3 c` | Cubic bezier |
| `x y w h re` | Rectangle |
| `S` | Stroke |
| `f` | Fill |
| `W n` | Clip |

### Transforms

```
q                           % Save state
cos sin -sin cos tx ty cm   % Apply matrix transform
... drawing ops ...
Q                           % Restore state
```

## Font Handling

### Standard Fonts

Registered as `/Type /Font /Subtype /Type1 /BaseFont /Name /Encoding /WinAnsiEncoding`.

Exception: Symbol font has no explicit encoding (uses built-in Symbol encoding).

### Text Encoding

`utf8_to_winansi()` converts UTF-8 text to WinAnsiEncoding bytes. Characters outside WinAnsi are mapped to closest equivalents or replaced.

`encode_pdf_text()` escapes special characters: `\` becomes `\\`, `(` becomes `\(`, `)`  becomes `\)`. Non-ASCII bytes use octal escapes (`\NNN`).

### Custom Font Embedding

File: `src/render/pdf_fonts.rs`

Custom TTF fonts are embedded as composite Type0/CIDFontType2 fonts with:
- Identity-H encoding (full Unicode coverage)
- CIDFont descendant with per-glyph advance widths
- FontDescriptor with bounding box, ascent, descent, flags
- FontFile2 stream containing **subsetted** TTF data (only used glyphs)
- ToUnicode CMap derived from HarfBuzz-shaped glyph clusters for text extraction

The subset tag (e.g. `ABCDEF+FontName`) is generated from an FNV-like hash of the font name and glyph count.

## Images

### JPEG

Embedded directly as `/DCTDecode` streams. PDF viewers decode JPEG natively.

### PNG

Decoded to raw pixel data, then re-compressed with `/FlateDecode`. Supports:
- RGB and grayscale color spaces
- Alpha channel (stripped, composited against white)
- Palette-based images
- Interlaced PNGs

### Placement

```
q
width 0 0 height x y cm    % Position and scale
/ImN Do                     % Paint image XObject
Q
```

## Link Annotations

Clickable links from `<a href="...">` elements:

```
<< /Type /Annot
   /Subtype /Link
   /Rect [x1 y1 x2 y2]
   /Border [0 0 0]
   /A << /Type /Action /S /URI /URI (https://...) >>
>>
```

Annotations are collected per page and referenced in the page's `/Annots` array.

## Bookmarks (PDF Outlines)

Headings (`<h1>` through `<h6>`) generate a hierarchical outline:

```
<< /Title (Chapter 1)
   /Parent outlines_ref
   /Dest [page_ref /XYZ 0 y_pos 0]
   /Next sibling_ref
>>
```

The outline tree is built from `BookmarkEntry` structs collected during rendering, with level-based parent/child relationships.

## Background Images

File: `src/render/background.rs`

CSS `background-image` supports SVG data URIs and raster images (JPEG, PNG). When combined with `filter: blur()`, a blur pipeline processes the image:

1. Decode and resize image to canvas dimensions at 300 PPI
2. Premultiply alpha channels (prevents halo artifacts)
3. Apply Gaussian blur with configurable sigma
4. Pad canvas by 2.5x sigma to avoid edge clipping
5. Unpremultiply alpha and encode as PNG
6. Register as PDF image XObject

Background placement respects `background-size`, `background-position`, `background-repeat`, and `background-origin`.

## Gradients

### Linear Gradients

PDF Type 2 (axial) shading with direction and color stops:

```
<< /ShadingType 2
   /ColorSpace /DeviceRGB
   /Coords [x0 y0 x1 y1]
   /Function << ... interpolation function ... >>
>>
```

### Radial Gradients

PDF Type 3 (radial) shading with center, radius, and color stops.

### Color Stop Functions

File: `src/render/shading.rs`

Multi-stop gradients use stitching functions (`/FunctionType 3`) that chain together interpolation functions (`/FunctionType 2`) between consecutive stops. Shading entries are managed by shared helpers (`push_axial_shading`, `push_radial_shading`) that allocate unique names (`SH0`, `SH1`, ...) per page.

### SVG Geometry

File: `src/render/svg_geometry.rs`

SVG placement (viewport sizing, `viewBox` mapping, `preserveAspectRatio`) is handled by shared geometry types:
- `SvgViewportBox`: rectangle with clip path generation and union/translate operations
- `SvgPlacement`: computed scale, translation, and draw box for an SVG within a viewport
- `compute_svg_placement` / `compute_raster_placement`: entry points for SVG and raster image placement

### SVG Text

SVG `<text>` elements are rendered using PDF text operators (BT/ET/Tf/Tm/Tj). Supported attributes:

| Attribute | Description |
|-----------|-------------|
| `x`, `y` | Text position |
| `font-size` | Size in SVG units |
| `font-family` | Maps to PDF standard fonts |
| `font-weight` | `bold` or numeric 700+ |
| `fill` | Text color |
| `text-anchor` | `start` (default), `middle`, `end` — adjusts x position |

For `text-anchor="middle"`, the text is shifted left by half its measured width. For `end`, shifted by the full width.

### SVG Gradients

Both linear (`<linearGradient>`) and radial (`<radialGradient>`) gradients are supported in SVG elements. Radial gradients use PDF Type 3 shading with `cx`, `cy`, `r`, `fx`, `fy` attributes and support both `objectBoundingBox` and `userSpaceOnUse` coordinate systems.

## Box Shadow

`box-shadow` with blur is rendered via multi-layer semi-transparent concentric rectangles. Each layer is slightly larger and more transparent than the previous, approximating a Gaussian blur effect. Offset and color are applied per the CSS declaration.

## Container Rendering

- **Borders in flex containers**: nested elements within flex containers correctly render their borders.
- **Float:right positioning**: Container elements with `float: right` are positioned at the right edge of the available width.
- **Nested children**: `render_container_children` dispatches each child into the same PDF-emission path used at the top level, so nested containers, SVG viewBox transforms, and `text-transform` all apply uniformly regardless of nesting depth.

## Opacity

Elements with `opacity < 1.0` use PDF ExtGState resources:

```
<< /Type /ExtGState /ca 0.5 /CA 0.5 >>
```

Applied via `/GSname gs` operator before drawing the element.

## Page Decoration

Optional headers and footers rendered in the margin area:

- `{page}` placeholder replaced with current page number
- `{pages}` placeholder replaced with total page count
- Rendered in Helvetica 9pt, gray color, centered horizontally

## Streaming Output

All rendering functions accept `&mut W: std::io::Write`, enabling:

```rust
// Write directly to file
let file = File::create("output.pdf")?;
converter.convert_to_writer(html, &mut BufWriter::new(file))?;

// Write to network socket
converter.convert_to_writer(html, &mut tcp_stream)?;
```

No intermediate buffer required for the final PDF output.
