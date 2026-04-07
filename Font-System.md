# Font System

ironpress uses PDF standard fonts by default and supports custom TrueType font embedding.

## Standard Fonts (Base-14)

Every PDF viewer includes these fonts. No embedding required.

### Helvetica (sans-serif)

| Variant | PDF Name | CSS mapping |
|---------|----------|-------------|
| Regular | Helvetica | `font-family: sans-serif` |
| Bold | Helvetica-Bold | `font-weight: bold` |
| Oblique | Helvetica-Oblique | `font-style: italic` |
| Bold Oblique | Helvetica-BoldOblique | both |

### Times Roman (serif)

| Variant | PDF Name | CSS mapping |
|---------|----------|-------------|
| Regular | Times-Roman | `font-family: serif` |
| Bold | Times-Bold | `font-weight: bold` |
| Italic | Times-Italic | `font-style: italic` |
| Bold Italic | Times-BoldItalic | both |

### Courier (monospace)

| Variant | PDF Name | CSS mapping |
|---------|----------|-------------|
| Regular | Courier | `font-family: monospace` |
| Bold | Courier-Bold | `font-weight: bold` |
| Oblique | Courier-Oblique | `font-style: italic` |
| Bold Oblique | Courier-BoldOblique | both |

### Symbol

Used for Greek letters and mathematical symbols in the math engine. Uses its own encoding (not WinAnsiEncoding).

Key mappings:

| Unicode | Symbol byte | Character |
|---------|-------------|-----------|
| U+03B1 | 0x61 | alpha |
| U+03B2 | 0x62 | beta |
| U+03C0 | 0x70 | pi |
| U+03A9 | 0x57 | Omega |
| U+2211 | 0xE5 | summation |
| U+222B | 0xF2 | integral |
| U+221E | 0xA5 | infinity |
| U+2264 | 0xA3 | less-equal |
| U+2265 | 0xB3 | greater-equal |
| U+2260 | 0xB9 | not-equal |
| U+2192 | 0xAE | right arrow |

See `unicode_to_symbol()` in `src/render/pdf.rs` for the full mapping table.

## Adobe Font Metrics (AFM)

File: `src/fonts.rs`

Character widths for standard fonts are stored as static arrays in AFM units (1/1000 em). Covers ASCII 32-126.

```
Width in points = afm_width / 1000.0 * font_size
```

Example widths (Helvetica, 1/1000 em):

| Char | Regular | Bold |
|------|---------|------|
| space | 278 | 278 |
| A | 667 | 722 |
| a | 556 | 556 |
| W | 944 | 944 |
| i | 222 | 278 |

Characters outside ASCII 32-126 use a default width of 556.

### Typographic Metrics

| Font | Ascender | Descender |
|------|----------|-----------|
| Helvetica | 0.718 em | 0.207 em |
| Times-Roman | 0.683 em | 0.217 em |
| Courier | 0.629 em | 0.157 em |

## Custom TrueType Fonts

### API

```rust
let pdf = HtmlConverter::new()
    .add_font("MyFont", include_bytes!("font.ttf"))
    .convert("<p style='font-family: MyFont'>Hello</p>")
    .unwrap();
```

### CSS @font-face

```css
@font-face {
    font-family: "MyFont";
    src: url("path/to/font.ttf");
}
```

Supports local files (relative to `base_path`) and remote URLs (with `remote` feature).

### TTF Parser (`src/parser/ttf.rs`)

Minimal TrueType parser extracting only what's needed for PDF embedding:

| Table | Data extracted |
|-------|---------------|
| `head` | units_per_em, bounding box |
| `hhea` | ascent, descent, num_h_metrics |
| `OS/2` | typo_ascender/descender (overrides hhea) |
| `maxp` | num_glyphs |
| `hmtx` | glyph advance widths |
| `cmap` | Unicode to glyph ID mapping (format 4 preferred, format 0 fallback) |
| `name` | font family name |

### PDF Embedding

Custom fonts are embedded as composite Type0 fonts:

```
/Type /Font
/Subtype /Type0
/BaseFont /FontName
/DescendantFonts [CIDFont]
/ToUnicode (CMap stream)
/FontDescriptor (metrics + /FontFile2)
```

The raw TTF data is embedded in `/FontFile2` as a stream. A `/ToUnicode` CMap enables text extraction from the PDF.

## Font Resolution Order

1. Check `font-family` CSS property
2. If custom font name matches a registered TTF font, use its metrics and embed it
3. If standard family name (`sans-serif`, `serif`, `monospace`), use corresponding PDF standard font
4. Fallback to Helvetica
