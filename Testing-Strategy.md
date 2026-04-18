# Testing Strategy

ironpress uses a multi-layer testing approach: unit tests, property-based tests, integration smoke tests, fuzzing, and a visual parity dashboard.

## Unit Tests (2200+)

Embedded in each module via `#[cfg(test)]`. Key areas:

| Module | Tests | Coverage |
|--------|-------|----------|
| `parser/html.rs` | HTML parsing, DOM construction | Tag parsing, attributes, nesting, comments |
| `parser/css/` | CSS parsing, selectors, @rules | Cascade, specificity, media queries, calc(), var(), 4/8-digit hex colors |
| `parser/markdown.rs` | Markdown → HTML | Headings, lists, code, links, images, math |
| `parser/math.rs` | LaTeX → MathNode AST | Fractions, scripts, roots, Greek, matrices, edge cases |
| `layout/*.rs` | DOM → LayoutElement | Text wrapping, tables, flex, grid, floats, pagination, inline padding, float right, margin, parity tests |
| `layout/math.rs` | MathNode → MathGlyph | Style levels, spacing, fraction layout, radicals |
| `render/pdf.rs` | LayoutElement → PDF | Font encoding, text rendering, gradients, bookmarks |
| `style/computed.rs` | CSS property resolution | Inheritance, defaults, box model |
| `fonts.rs` | AFM character widths | Helvetica, Times, Courier metrics |
| `security/sanitizer.rs` | HTML sanitization | Script removal, event handlers, URL filtering |

### Parity-Focused Tests

Tests added to verify browser-parity behavior:
- Inline element padding (single BT block, boundary-only padding)
- `float: right` positioning on Container and TextBlock elements
- `margin-left`/`margin-right` on block elements
- Percentage `width` resolution against layout parent
- List indentation via `padding-left`
- Descendant CSS selectors in text runs (`pre code`, `div span`)
- `box-shadow` with blur rendering
- `vw`/`vh` resolution against actual page size
- Body background confined to content area (not propagated to page edges)
- Body margin-top/bottom applied per Chrome print-model (page 1 / last page only)
- Margin collapse through root (first in-flow child + body/html)

## Property-Based Tests (15)

Located in `tests/proptest_properties.rs`. Uses [proptest](https://crates.io/crates/proptest) for randomized invariant testing:

- `html_to_pdf_never_panics`: arbitrary UTF-8 input
- `markdown_to_pdf_never_panics`: arbitrary UTF-8 input
- `html_output_starts_with_pdf_header`: valid PDF header
- `pdf_always_has_pages`: at least one `/Type /Page`
- `css_in_style_never_panics`: generated CSS rules
- `nested_html_no_stack_overflow`: up to 50 levels deep
- `table_dimensions_never_panic`: up to 10x8 tables
- `font_size_values_never_panic`: 1pt to 200pt
- `color_values_never_panic`: all RGB combinations
- `inline_math_never_panics`: arbitrary LaTeX in `$...$`
- `display_math_never_panics`: arbitrary LaTeX in `$$...$$`
- `math_html_never_panics`: arbitrary `data-math` attribute
- `complex_math_never_panics`: nested fractions/roots

## Integration Tests (28)

Located in `tests/pdf_smoke_tests.rs`. End-to-end PDF generation:

- Simple HTML, Markdown, styled HTML
- Tables, flexbox, forms, SVG
- Custom fonts, streaming output
- **Math**: inline, display, fractions, roots, Greek, sums/integrals, matrices
- Complex multi-feature documents

### Helpers

```rust
fn pdf_is_valid(pdf: &[u8]) -> bool    // checks %PDF-1.4, Catalog, Pages, %%EOF, xref
fn pdf_has_text(pdf: &[u8], text: &str) // searches PDF content streams
fn pdf_page_count(pdf: &[u8]) -> usize  // extracts /Count from /Type /Pages
```

## Fuzzing (6 targets)

Located in `fuzz/fuzz_targets/`. Uses [cargo-fuzz](https://github.com/rust-fuzz/cargo-fuzz):

| Target | Input |
|--------|-------|
| `fuzz_html` | Arbitrary HTML strings |
| `fuzz_css` | Arbitrary CSS strings |
| `fuzz_markdown` | Arbitrary Markdown strings |
| `fuzz_full_pipeline` | End-to-end conversion |
| `fuzz_svg` | Arbitrary SVG elements |
| `fuzz_table_flex` | Complex table/flex layouts |

## Running Tests

```bash
# All tests
cargo test

# Specific module
cargo test parser::math

# Property-based only
cargo test --test proptest_properties

# Integration only
cargo test --test pdf_smoke_tests

# Fuzzing (requires nightly)
cargo +nightly fuzz run fuzz_html -- -max_total_time=60
```

## Visual Parity Dashboard

HTML fixtures under `tests/fixtures/` (12 features, 6 combined scenarios, 6 edge cases — 24 total) are rendered by both ironpress and headless Chrome, rasterised to PNG, and compared pixel-by-pixel. The dashboard is published at <https://gastongouron.github.io/ironpress/parity/> and is regenerated on every CI run.

```bash
# Render all fixtures with ironpress (matches Chrome's --print-to-pdf defaults: Letter, 28.8pt margins)
./scripts/render-fixtures.sh /tmp/parity-pdfs

# Generate the reference PDFs via headless Chrome
./scripts/generate-references.sh

# Diff them
./scripts/compare-parity.sh
```

Fixture categories:
- `features/` — isolated CSS features (typography, flexbox, grid, tables, positioning, transforms, backgrounds, SVG, math, pseudo-elements, colors, box-model)
- `combined/` — realistic documents exercising multiple features (article, dashboard, invoice, math-paper, resume, simple-report)
- `edge-cases/` — stress tests (deep-nesting, empty-elements, long-table, overflow, page-breaks, unicode)
