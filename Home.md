# ironpress Wiki

Pure Rust HTML/CSS/Markdown to PDF converter. No browser, no system dependencies.

## Contents

- [Architecture](Architecture): Pipeline, module map, security, async API, remote resources
- [Resource Security](Resource-Security): Local files, remote URLs, SSRF policy, migration guide
- [Layout Engine](Layout-Engine): HTML elements, text wrapping, bidi, flexbox, grid, tables, images, SVG
- [CSS Support](CSS-Support): Selectors, properties, cascade, media queries, @page
- [Font System](Font-System): Standard fonts, custom TTF, Unicode/CJK fallback, Symbol encoding
- [Math Engine](Math-Engine): LaTeX math support, parser, layout, rendering
- [PDF Rendering](PDF-Rendering): PDF 1.4 generation, streaming, fonts, images, gradients, bookmarks
- [Testing Strategy](Testing-Strategy): Unit, integration, property-based, fuzzing, parity report
- [WASM & Playground](WASM-Playground): Browser compilation, playground app
- [Language Bindings](Language-Bindings): Shared API, runtime limits, and release artifacts

## Language Bindings

ironpress ships as a Rust crate, a Python package, a Ruby gem, and an npm
package. They share one renderer and one portable converter contract. See
[Language Bindings](Language-Bindings) for the exact capability and artifact
matrix.
