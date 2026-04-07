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

Custom TTF fonts are embedded as composite Type0 fonts with:
- CIDFont descendant with glyph metrics
- FontDescriptor with bounding box, ascent, descent, flags
- FontFile2 stream containing raw TTF data
- ToUnicode CMap for text extraction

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

Multi-stop gradients use stitching functions (`/FunctionType 3`) that chain together interpolation functions (`/FunctionType 2`) between consecutive stops.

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
