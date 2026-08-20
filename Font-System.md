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

See `unicode_to_symbol()` in `src/render/pdf/math.rs` for the full mapping table.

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

Characters outside ASCII 32-126 use script-aware width estimates:

| Script / Range | AFM Width | Notes |
|----------------|-----------|-------|
| CJK ideographs (U+3000–U+9FFF, U+AC00–U+D7AF, etc.) | 1000 | Full-width |
| Emoji (U+1F600–U+1FAFF, etc.) | 1000 | Full-width |
| Fullwidth forms (U+FF01–U+FF60) | 1000 | Full-width |
| Hebrew, Arabic (U+0590–U+08FF) | 556 (600 bold) | Proportional |
| Greek (U+0370–U+03FF) | 556 (600 bold) | Proportional |
| Box drawing (U+2500–U+257F) | 600 | Monospaced |
| Em-dash (U+2014) | 1000 | Full-width |
| En-dash (U+2013) | 500 | Half-width |
| Ellipsis (U+2026) | 1000 | Full-width |
| Smart quotes | 222–333 | Narrow |
| All other non-ASCII | 556 | Default |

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

Supports local files authorized by `base_path` and remote URLs authorized by
the `remote` feature policy. See [Resource Security](Resource-Security).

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

Custom fonts are embedded as composite Type0 fonts with glyph subsetting:

```
/Type /Font
/Subtype /Type0
/BaseFont /ABCDEF+FontName    (subset tag + sanitized name)
/Encoding /Identity-H
/DescendantFonts [CIDFont]
/ToUnicode (CMap stream)
/FontDescriptor (metrics + /FontFile2)
```

Only used glyphs are included in the embedded font data (`/FontFile2`), reducing PDF size. The subsetting is performed by the `subsetter` crate, and a `/ToUnicode` CMap derived from shaped glyph clusters enables text extraction and copy-paste from the PDF.

File: `src/render/pdf_fonts.rs`

## Text Shaping

File: `src/text.rs`

Text is shaped using HarfBuzz via [rustybuzz](https://crates.io/crates/rustybuzz). This provides:

- Correct glyph selection (ligatures, contextual alternates)
- Accurate advance widths and kerning
- Proper cluster-to-Unicode mapping for ToUnicode CMap generation

```
Input text → rustybuzz::shape() → Vec<ShapedGlyph> { glyph_id, x_advance, unicode }
```

For standard PDF fonts (Helvetica, Times, Courier), AFM-based width lookup is used instead.

## System Font Discovery

File: `src/system_fonts.rs`

When a CSS `font-family` references a font not registered via `add_font()`, ironpress attempts to load it from the system:

1. Parse all `font-family` declarations from stylesheets and inline styles
2. For each requested family, try loading all 4 variants (regular, bold, italic, bold-italic)
3. Resolution order per variant:
   - **fontconfig** (`fc-match`): queries the system font database (Linux/macOS), with a 5-second timeout
   - **fontdb**: scans system font directories as fallback
4. Generic families (`ui-sans-serif`, `system-ui`, `-apple-system`) resolve through a fallback chain: DejaVu Sans → Arial → Noto Sans → Liberation Sans → FreeSans → system sans-serif

Font variant keys follow the pattern: `family` / `family__bold` / `family__italic` / `family__bold_italic`.

### Caching

System font discovery (fontdb scan) runs once per process and is cached via `OnceLock`. Repeated calls to `html_to_pdf()` reuse the scanned database rather than walking system font directories each time. Registered custom fonts are attached per-converter and do not share the cache.

## Unicode Fallback

File: `src/font_pack`, `src/system_fonts.rs`, `src/text.rs`

Core embeds Noto Sans and Noto Sans Arabic for Latin, Greek, Cyrillic, Hebrew,
Arabic, and common Unicode coverage. This behavior is deterministic on native
and WebAssembly builds.

Full CJK and monochrome emoji fonts are large and regional CJK glyph forms are
not interchangeable. They are distributed as five optional packs:

| Pack | Role |
|---|---|
| `cjk-jp` | Japanese glyph forms |
| `cjk-kr` | Korean glyph forms and Hangul |
| `cjk-sc` | Simplified Chinese glyph forms |
| `cjk-tc` | Traditional Chinese glyph forms |
| `emoji` | Monochrome outline emoji |

The renderer never downloads these artifacts. Applications load only the packs
they need and install their bytes on a converter. Inherited HTML `lang` values
select the matching regional face for nested text.

```rust
use ironpress::{FontPack, FontPackKind, HtmlConverter};

fn render_japanese() -> Result<Vec<u8>, Box<dyn std::error::Error>> {
    let japanese = FontPack::parse(
        FontPackKind::CjkJapanese,
        std::fs::read("ironpress-font-cjk-jp.ttf")?,
    )?;
    Ok(HtmlConverter::new()
        .add_font_pack(japanese)
        .convert("<p lang='ja'>日本語</p>")?)
}
```

Native builds may also discover compatible CJK or outline emoji fonts from the
operating system. Explicit packs take precedence for their matching language.
WASM has no access to system font files, so its host must provide the pack.

Fallback preserves each Unicode grapheme cluster on one face and only selects
a font when that face contains every scalar in the cluster. Embedded fallback
fonts use CIDFontType2 plus a ToUnicode map for extraction and copy/paste.

### TrueType Collections (.ttc)

The TTF parser supports TrueType Collection files via `parse_ttf_with_index()`.
Native discovery uses this for platform CJK collections such as Hiragino and
PingFang.

## Font Resolution Order

1. Check `font-family` CSS property (may be a `FontStack` with multiple families)
2. For each family in the stack:
   - If custom font name matches a registered or system-discovered TTF font, use it
   - If standard family name (`sans-serif`, `serif`, `monospace`), use corresponding PDF standard font
3. If text contains non-WinAnsi characters and a Unicode fallback font is available, use it
4. Fallback to Helvetica
