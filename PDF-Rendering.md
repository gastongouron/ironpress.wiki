# PDF Rendering

ironpress generates PDF 1.4 files directly from layout elements, with no intermediate formats.

Entry point: `src/render/pdf/mod.rs`
Document assembly: `src/render/pdf/document.rs`

## PDF Structure

A minimal ironpress PDF contains:

```
%PDF-1.4
[Font objects]       (Helvetica, Times, Courier, Symbol + custom + Type 3)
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

File: `src/render/pdf/writer.rs`

### Key Methods

| Method | Location | Description |
|--------|----------|-------------|
| `new()` | `writer.rs` | Initialize writer |
| `next_id()` | `writer.rs` | Allocate sequential object ID |
| `paint_matrix(local)` | `writer.rs` | Compose local transform with current paint space |
| `enter_paint_transform(local)` | `writer.rs` | Push a CSS paint-space transform |
| `restore_paint_transform(prior)` | `writer.rs` | Pop a paint-space transform |
| `resolve_box_geometry(layout)` | `writer.rs` | Convert layout box to paint geometry |
| `add_conic_shading(...)` | `writer.rs` | Register a conic-gradient function shading |
| `add_transparency_group_form(...)` | `writer.rs` | Register a transparency-group form XObject |
| `register_soft_mask(name, form_id)` | `writer.rs` | Register a luminosity soft mask |
| `register_alpha_soft_mask(name, form_id)` | `writer.rs` | Register an alpha soft mask |
| `add_plain_local_form(stream, paint_box)` | `writer.rs` | Add a page-local form XObject |
| `add_ttf_font(name, ttf, prepared)` | `writer_output.rs` | Register custom TrueType/CFF font |
| `add_page(...)` | `writer_output.rs` | Add page with content streams and resources |
| `finish_to_writer(out, bookmarks)` | `writer_output.rs` | Write complete PDF to `std::io::Write` |
| `add_layout_image_object(...)` | `writer_images/mod.rs` | Embed layout image at display size with cache |
| `add_source_image_object(...)` | `writer_images/mod.rs` | Embed raw image data as XObject |
| `add_decodable_source_image_object(...)` | `writer_images/mod.rs` | Embed decodable image with format detection |
| `add_mask_soft_mask(...)` | `writer_masks.rs` | Build CSS `mask-image` soft mask |
| `try_svg_vector_soft_mask(...)` | `writer_masks.rs` | Attempt vector SVG mask without rasterization |
| `try_linear_mask_vector_shading(...)` | `writer_masks.rs` | Vector linear-gradient mask shortcut |
| `try_linear_gradient_alpha_mask(...)` | `writer_masks.rs` | Alpha-channel linear-gradient mask |

### Object Management

Objects are stored as strings with sequential IDs. Binary objects (images, fonts) are stored separately and written with their exact byte length. Layout images are deduplicated by a cache key that includes source identity and display dimensions.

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

Custom TTF/CFF fonts are embedded as composite Type0/CIDFont fonts with:
- Identity-H encoding (full Unicode coverage)
- CIDFont descendant with per-glyph advance widths (CIDFontType2 for TrueType outlines, CIDFontType0 for CFF outlines)
- FontDescriptor with bounding box, ascent, descent, flags
- FontFile2 (TrueType) or FontFile3 with `/Subtype /OpenType` (CFF) stream containing **subsetted** font data (only used glyphs)
- ToUnicode CMap derived from HarfBuzz-shaped glyph clusters for text extraction

The subset tag (e.g. `ABCDEF+FontName`) is generated from an FNV-like hash of the font name and glyph count.

### Type 3 Fonts

File: `src/render/pdf/type3_fonts.rs`

Fonts whose list-marker glyphs require vector-shape outlines (e.g. disc, circle, square markers) are embedded as Type 3 fonts. Each glyph is a CharProc stream containing the tiny-skia path operators for its outline shape. The font matrix maps from font units to PDF user space with a negated Y axis. A single-byte `/Encoding` with `/Differences` maps code points to `/gN` CharProc names, and a ToUnicode CMap provides text extraction.

## Images

### JPEG

Embedded directly as `/DCTDecode` streams. PDF viewers decode JPEG natively.

### PNG

Decoded to raw pixel data, then re-compressed with `/FlateDecode`. Supports:
- RGB and grayscale color spaces
- Alpha channel (stripped, composited against white)
- Palette-based images
- Interlaced PNGs

### Image Caching and Scaling

File: `src/render/pdf/writer_images/`

Layout images are cached by a composite key of source identity and display dimensions. The configurable `auto_resize_images` policy downscales oversized source images to their CSS display size before embedding. Image rendering modes (`crisp-edges`, `smooth`) map to the PDF `/Interpolate` dictionary entry.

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

## Borders

### Shared Geometry and Styles

File: `src/render/borders/`

Renderer-independent border geometry and style semantics shared by vector PDF output and filter `SourceGraphic` painting:

- `CssRoundedRect`: one CSS rounded rectangle with normalized outer radii and inset derivation per CSS Backgrounds and Borders 3 sections 4.2/4.5
- `BorderRing`: the annular region between an outer and inner rounded rect, with per-side region queries and point containment tests
- `DoubleBorderMetrics`: stripe width and centerline inset calculations for `border-style: double`
- `bevel_edge_color()`, `bevel_light_color()`, `bevel_dark_color()`: 3D bevel color derivation for `ridge`, `groove`, `inset`, `outset` styles

### PDF Border Paint

Files: `src/render/pdf/border_paint/`, `src/render/pdf/border_geometry/`, `src/render/pdf/border_images/`

PDF-specific border rendering is split into:
- **border_paint**: per-side stroke, uniform fast-path, bevel, and column-rule painting
- **border_geometry**: square corner fast-paths, scrollbar decorations, and stroke geometry
- **border_images**: CSS `border-image` with raster source slicing

## Background Images

File: `src/render/background.rs`, `src/render/background/`

CSS `background-image` supports SVG data URIs and raster images (JPEG, PNG). The module provides:

- `BackgroundPaintContext`: reference box, clip box, blur canvas, border radii, size/position/repeat
- `BackgroundBleed` (`background/bleed.rs`): paint-only inset hidden below opaque rounded borders (equivalent to Blink's `BackgroundBleedShrinkBackground` strategy)
- `BackgroundTilePattern` (`background/tiles.rs`): shared tile geometry for `background-repeat` modes including `space` and `round`

Background placement respects `background-size`, `background-position`, `background-repeat`, and `background-origin`.

## Blur

File: `src/render/blur/`

CSS `filter: blur()`, `filter: drop-shadow()`, and `box-shadow` blur are implemented as raster compositing. The element's paint is rasterized into a pixel buffer padded with transparency, blurred with a discrete three-box Gaussian approximation (matching Chromium's Skia path), and embedded as a PDF image XObject.

| Submodule | Description |
|-----------|-------------|
| `box_shadows.rs` | `blur_shadow_mask`, `blur_inset_shadow_mask`, `BlurredCoverageMask` for box-shadow alpha |
| `boxes.rs` | `blur_box` — general element blur pipeline |
| `discrete.rs` | `DiscreteGaussianPlan`, `box_blur_axes` — the three-pass box blur kernel |
| `drop_shadow.rs` | `drop_shadow_surface` — CSS `filter: drop-shadow()` compositing |
| `glyphs.rs` | Glyph rasterization (`GlyphRaster`, `rasterize_run_alpha`) for text blur and shadow |
| `images.rs` | `pixelated_image_at_css_size`, `rasterize_image_buffer` — image resampling |
| `surface.rs` | `blur_painted_buffer`, `blur_premultiplied_buffer` — raw pixel blur entry points |
| `svg.rs` | `SvgTurbulenceDisplacement` — SVG `feTurbulence` displacement maps |

Per css-filter-effects-1 section 4.1, `blur(<length>)` uses a Gaussian with `stdDeviation` equal to that length. The canvas is padded by 2.5x sigma to avoid edge clipping.

## CSS Filter Pipeline

File: `src/render/filter/`

Ordered filter-list evaluation over one composited source graphic:

- `color.rs` — `apply_operations_to_color()`: per-color filter operations (brightness, contrast, saturate, hue-rotate, invert, sepia, opacity) using a 5x4 color matrix
- `color_space.rs` — `RasterFilterColorSpace`: sRGB/linearRGB working-space conversion for filter surfaces and individual colors
- `surface.rs` — `apply_operations_to_surface()`: full raster filter evaluation including geometry-producing operations (blur, drop-shadow) with SVG filter region support; `FilterSourceGeometry` describes the source graphic bounds

Color-only operations are batched and applied in a single pass; geometry operations (blur, drop-shadow) flush the pending color batch before applying their spatial effect.

## Blend Modes

File: `src/render/blend.rs`

Separable blend-mode compositing for raster paint paths. CSS backgrounds and SVG filter primitives share this implementation to prevent alpha handling or quantization drift.

- `composite_pixel(source, backdrop, mode, linear_rgb)`: blend a straight-alpha source pixel over a straight-alpha backdrop using the specified CSS blend mode
- `supports(mode)`: query whether a blend mode is implemented

Supports sRGB and linearRGB working spaces. Both fully-opaque and general-alpha paths are implemented.

## Text Decorations

### Shared Geometry

File: `src/render/text_decoration.rs`, `src/render/text_decoration/ink_skip.rs`

Renderer-independent geometry for horizontal CSS text decorations:

- `InlineInterval`: an inline-axis interval relative to a shaped run origin
- `visible_segments()`: compute decoration segments after ink-skip exclusion intervals
- `DecorationLine`: enum for `Underline`, `LineThrough`, `Overline` with `can_skip_ink()` predicate
- `thickness()`, `underline_distance_from_baseline()`, `overline_lift()`: metric queries from font tables
- `whitespace_insets()`: trim decoration at leading/trailing whitespace boundaries
- `ink_skip_intervals()` (`ink_skip.rs`): glyph-outline intersection intervals for `text-decoration-skip-ink`

### PDF Text Decoration Paint

File: `src/render/pdf/text_support/decoration.rs`, `src/render/pdf/text_support/decoration/stroke.rs`

Every PDF text path uses `HorizontalRunDecorations` so nested containers, flex cells, table cells, and top-level text share the same decoration rendering. Paint phases encode CSS Text Decoration stacking order: shadows, underline/overline, glyphs, then line-through and emphasis marks.

Stroke rendering includes wavy line decoration support.

## Gradients

### Linear Gradients

File: `src/render/pdf/linear_gradients.rs`

PDF Type 2 (axial) shading with direction and color stops:

```
<< /ShadingType 2
   /ColorSpace /DeviceRGB
   /Coords [x0 y0 x1 y1]
   /Function << ... interpolation function ... >>
>>
```

### Radial Gradients

File: `src/render/pdf/radial_gradients.rs`

PDF Type 3 (radial) shading with center, radius, and color stops.

### Conic Gradients

File: `src/render/pdf/conic_gradients.rs`

Conic gradients are rendered as PDF Type 1 function-based shadings. A Type 4 PostScript calculator function evaluates the authored angle and stop intervals at each painted point, so angular transitions and hard stops are not tessellated. Variable alpha (where the PDF colour shading cannot express transparency) falls back to a resolution-driven raster path via `gradient_rasters.rs`.

### Color Stop Functions

File: `src/render/shading.rs`

Multi-stop gradients use stitching functions (`/FunctionType 3`) that chain together interpolation functions (`/FunctionType 2`) between consecutive stops. Shading entries are managed by shared helpers (`push_axial_shading`, `push_radial_shading`) that allocate unique names (`SH0`, `SH1`, ...) per page.

### Tiling Patterns

File: `src/render/pdf/patterns/`

Repeated background gradients and images use PDF tiling patterns. The pattern subsystem provides:
- `LayerPaintArea` / `LayerTilePattern`: gradient-layer tile geometry and repeat scheduling
- `PdfTilingPattern` / `PdfShadingPattern` / `PdfFunctionPattern`: pattern object types
- `paint_tiling_pattern`, `paint_shading_pattern`, `paint_css_box_pattern`: PDF paint emission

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

## CSS Masks

File: `src/render/pdf/masks.rs`, `src/render/pdf/mask_geometry.rs`, `src/render/pdf/mask_paint.rs`, `src/render/pdf/writer_masks.rs`, `src/render/pdf/writer_masks/`

CSS `mask-image` (css-masking-1 section 3) is implemented via PDF `/SMask` ExtGState entries. Mask sources (gradients, images) are rasterized to a DeviceGray coverage buffer (alpha for `mask-mode: alpha`/`match-source`, luminance for `luminance`), wrapped in a `/Luminosity` transparency-group form XObject, and registered as an `/SMask` graphics state. The caller wraps masked paint in `q /name gs ... Q`.

Optimized vector paths avoid rasterization when possible:
- `try_svg_vector_soft_mask`: vector SVG mask shortcut
- `try_linear_mask_vector_shading`: linear-gradient mask as native PDF shading
- `try_linear_gradient_alpha_mask`: alpha-channel linear-gradient mask

Conic gradient masks re-express alpha coverage as opaque grayscale triples for DeviceRGB luminosity groups.

## Box Shadow

`box-shadow` with blur is rendered via multi-layer semi-transparent concentric rectangles. Each layer is slightly larger and more transparent than the previous, approximating a Gaussian blur effect. Offset and color are applied per the CSS declaration.

## Compositing and Stacking

### Paint Group Compositing

File: `src/render/pdf/compositing.rs`

`PaintGroupScope` manages balanced PDF wrappers for one CSS paint group. It preserves the CSS post-filter order: transform, clip, mask, then opacity/blending of the isolated result. Source isolation is applied when the element's effects require it.

### Stacking Contexts

File: `src/render/pdf/stacking.rs`

`StackingPaintPlan` collects paint fragments during source-order traversal and sorts them by CSS stacking level only when the nearest stacking context is complete. Positioned descendants can escape ordinary structural ancestors without losing resolved geometry.

## Container Rendering

File: `src/render/pdf/container.rs`, `src/render/pdf/container/`

- **Borders in flex containers**: nested elements within flex containers correctly render their borders.
- **Float:right positioning**: Container elements with `float: right` are positioned at the right edge of the available width.
- **Nested children**: `render_container_children` dispatches each child into the same PDF-emission path used at the top level, so nested containers, SVG viewBox transforms, and `text-transform` all apply uniformly regardless of nesting depth.

Submodules: `container/flex.rs`, `container/media.rs`, `container/nested.rs`, `container/text.rs`.

## Opacity

Elements with `opacity < 1.0` use PDF ExtGState resources:

```
<< /Type /ExtGState /ca 0.5 /CA 0.5 >>
```

Applied via `/GSname gs` operator before drawing the element.

## Page Decoration

File: `src/render/pdf/document.rs`

`PageDecoration` manages page-level decoration:

- Optional header/footer text with `{page}` and `{pages}` placeholders
- CSS `@page` margin boxes (CSS Paged Media 3 section 5) — running headers/footers and page counters declared via `@top-center { content: ... }` etc., rendered on every page with `counter(page)`/`counter(pages)` resolved per page
- Margin box selector specificity cascade: `page_margin_box_wins()` resolves competing declarations
- Center-fills-band layout: `page_margin_box_center_fills_band()` gives a generated center box the full track width when no side peer participates

### Page Marks and Sheet Geometry

File: `src/render/pdf/page_marks.rs`

CSS `@page` physical-sheet features:
- **Bleed area**: extends the media box by a configurable distance; `bleed: auto` resolves to 6pt when crop marks are requested
- **Crop marks**: corner L-shaped marks at the trim edge
- **Registration targets**: cross-hair marks for multi-color alignment
- **Page orientation**: `@page { size: landscape }` applies a post-layout rotation matrix (left or right) to the physical PDF sheet

### Page Paint Plan

File: `src/render/pdf/page_paint_plan.rs`

Page-level paint scheduling for fragmented content. When a fixed-size box contributes overflow on a later fragmentainer, `plan_page_elements()` splits paint into `Decoration` and `Contents` phases so overflow continuations paint after main-flow boxes. Ordinary principal boxes remain atomic.

## Streaming Output

All rendering functions accept `&mut W: std::io::Write`, enabling:

```rust
// Write directly to file
let file = File::create("output.pdf")?;
converter.convert_to_writer(html, &mut BufWriter::new(file))?;

// Write to network socket
converter.convert_to_writer(html, &mut tcp_stream)?;
```

No intermediate buffer required for the final PDF output. Content streams are optionally compressed with `/FlateDecode` (controlled by `RenderOpts::compress`).
