# Math Engine

LaTeX math support in ironpress, from parsing to PDF rendering.

## Overview

The math pipeline has 3 stages:

```
LaTeX string → MathNode AST → MathLayout (positioned glyphs) → PDF operators
```

All stages are pure Rust with zero external dependencies.

## Stage 1: Parser (`src/parser/math.rs`)

Parses a LaTeX math subset into a `MathNode` AST.

### MathNode variants

| Variant | Example | Description |
|---------|---------|-------------|
| `Symbol(char)` | `x`, `+`, `=` | Single character |
| `Number(String)` | `42`, `3.14` | Digit sequence |
| `Greek(char)` | `\alpha` → α | Greek letter (Unicode) |
| `Operator(String)` | `\sin`, `\lim` | Named operator (upright) |
| `LargeOp { symbol, limits }` | `\sum`, `\int` | Large operator with optional limits |
| `Superscript { base, sup }` | `x^2` | Superscript |
| `Subscript { base, sub }` | `a_i` | Subscript |
| `SubSup { base, sub, sup }` | `x_i^2` | Both sub and superscript |
| `Fraction { num, den }` | `\frac{a}{b}` | Fraction with bar |
| `Root { index, radicand }` | `\sqrt{x}`, `\sqrt[3]{x}` | Square/nth root |
| `Row(Vec<MathNode>)` | `a + b` | Horizontal sequence |
| `Delimited { open, close, body }` | `\left( ... \right)` | Scaled delimiters |
| `Accent { accent, body }` | `\hat{x}` | Accent above base |
| `Text(String)` | `\text{hello}` | Upright text |
| `Space(f32)` | `\quad` | Explicit space (em units) |
| `Matrix { rows, delimiters }` | `\begin{pmatrix}...\end{pmatrix}` | Matrix/array |

### Atom Types (Knuth classification)

Each node has a TeX atom type used for inter-atom spacing:

| Type | Examples | Description |
|------|----------|-------------|
| Ord | `x`, `1`, `\alpha` | Ordinary symbol |
| Op | `\sum`, `\sin` | Operator |
| Bin | `+`, `-`, `\times` | Binary operator |
| Rel | `=`, `<`, `\leq` | Relation |
| Open | `(`, `[`, `\{` | Opening delimiter |
| Close | `)`, `]`, `\}` | Closing delimiter |
| Punct | `,`, `;` | Punctuation |
| Inner | `\frac{}{}`, `\left..\right` | Fraction, delimited |

## Stage 2: Layout Engine (`src/layout/math.rs`)

Converts `MathNode` AST into positioned `MathGlyph`s following TeX conventions.

### Style Levels

TeX uses 4 style levels that control font sizing:

| Style | Factor | Used for |
|-------|--------|----------|
| Display | 1.0 | Display equations (`$$...$$`) |
| Text | 1.0 | Inline math (`$...$`) |
| Script | 0.7 | Superscripts, subscripts |
| ScriptScript | 0.5 | Scripts of scripts |

Style propagation:
- Display/Text → Script (for sub/superscripts)
- Script → ScriptScript
- ScriptScript → ScriptScript (minimum)
- Display → Text (for fraction numerator/denominator)
- Text → Script (for fraction in inline)

### Knuth Spacing Matrix

Inter-atom spacing follows Knuth's rules (The TeXbook, Chapter 18):

```
         Ord  Op  Bin  Rel  Open Close Punct Inner
Ord       0   thin med  thick  0    0    0     0
Op       thin thin  0    0     0    0    0    thin
Bin      med   0    0    0    med   0    0    med
Rel      thick 0    0    0   thick  0    0   thick
Open      0    0    0    0     0    0    0     0
Close     0   thin med  thick  0    0    0     0
Punct     0   thin  0    0    thin  0    0    thin
Inner     0   thin med  thick  0    0    0     0
```

Where: thin = 3mu, med = 4mu, thick = 5mu, 1mu = 1/18 em.

### MathGlyph output types

| Variant | Description |
|---------|-------------|
| `Char { ch, x, y, font_size, italic }` | Single positioned character |
| `Text { text, x, y, font_size }` | Upright text string |
| `Rule { x, y, width, thickness }` | Horizontal line (fraction bar) |
| `Radical { x, y, width, height, font_size }` | Radical sign path |
| `Delimiter { ch, x, y, height, font_size }` | Scaled delimiter |

### Layout parameters

Key constants from TeX:
- Superscript shift up: 0.45em
- Subscript shift down: 0.25em
- Fraction bar thickness: 0.04em
- Fraction gap (content to bar): 0.15em
- Math axis height: 0.25em (center of +, =, etc.)
- Display large operator scale: 1.5x

## Stage 3: PDF Rendering (`src/render/pdf/math.rs`)

### Font Selection

Math rendering uses two PDF standard fonts:

| Font | Used for |
|------|----------|
| Helvetica-Oblique | Variables (italic): *x*, *y*, *a*, *b* |
| Helvetica | Numbers, text, operators: 2, sin, lim |
| Symbol | Greek letters, math symbols, relations, arrows |

### Symbol Font Encoding

The PDF Symbol font uses its own encoding (not WinAnsiEncoding). Unicode characters are mapped to Symbol encoding bytes:

**Greek lowercase**: α→0x61, β→0x62, γ→0x67, δ→0x64, ε→0x65, θ→0x71, λ→0x6C, μ→0x6D, π→0x70, σ→0x73, φ→0x66, ω→0x77

**Greek uppercase**: Γ→0x47, Δ→0x44, Θ→0x51, Λ→0x4C, Σ→0x53, Φ→0x46, Ψ→0x59, Ω→0x57

**Math symbols**: ∑→0xE5, ∏→0xD5, ∫→0xF2, ∞→0xA5, ∂→0xB6, ∇→0xD1, √→0xD6, ∀→0x22, ∃→0x24

**Relations**: ≤→0xA3, ≥→0xB3, ≠→0xB9, ≈→0xBB, ≡→0xBA, ∈→0xCE, ⊂→0xCC, ⊆→0xCD

**Arrows**: →→0xAE, ←→0xAC, ⇒→0xDE, ⇐→0xDC, ⇔→0xDB

### Drawing Operations

| Element | PDF operators |
|---------|--------------|
| Characters | `BT /Font size Tf x y Td (text) Tj ET` |
| Fraction bars | `x y w h re f` (filled rectangle) |
| Radical signs | `x y m ... l S` (line path) |
| Small delimiters | Text character |
| Large delimiters | Bezier curves (parentheses) or line paths (brackets, braces) |

## Supported LaTeX Commands

### Complete list

**Fractions**: `\frac`, `\dfrac`, `\tfrac`

**Roots**: `\sqrt`, `\sqrt[n]`

**Greek**: `\alpha` through `\omega`, `\Gamma` through `\Omega`

**Large operators**: `\sum`, `\prod`, `\int`, `\iint`, `\iiint`, `\oint`, `\bigcup`, `\bigcap`, `\coprod`

**Named operators**: `\sin`, `\cos`, `\tan`, `\cot`, `\sec`, `\csc`, `\arcsin`, `\arccos`, `\arctan`, `\sinh`, `\cosh`, `\tanh`, `\log`, `\ln`, `\exp`, `\det`, `\dim`, `\ker`, `\hom`, `\deg`, `\arg`, `\gcd`, `\inf`, `\sup`, `\min`, `\max`, `\mod`, `\lim`, `\limsup`, `\liminf`

**Relations**: `\leq`, `\geq`, `\neq`, `\approx`, `\equiv`, `\propto`, `\subset`, `\supset`, `\subseteq`, `\supseteq`, `\in`, `\notin`, `\vdash`, `\models`

**Arrows**: `\to`, `\rightarrow`, `\leftarrow`, `\leftrightarrow`, `\Rightarrow`, `\Leftarrow`, `\Leftrightarrow`, `\iff`, `\mapsto`

**Binary operators**: `\times`, `\div`, `\cdot`, `\pm`, `\mp`, `\circ`, `\oplus`, `\otimes`, `\cup`, `\cap`, `\wedge`, `\land`, `\vee`, `\lor`

**Misc**: `\infty`, `\partial`, `\nabla`, `\forall`, `\exists`, `\neg`, `\emptyset`, `\aleph`, `\ell`, `\hbar`, `\Re`, `\Im`, `\dots`, `\cdots`, `\vdots`, `\ddots`, `\prime`

**Spacing**: `\,` (3mu), `\;` (5mu), `\!` (-3mu), `\quad` (1em), `\qquad` (2em)

**Accents**: `\hat`, `\bar`, `\overline`, `\vec`, `\dot`, `\ddot`, `\tilde`, `\widetilde`

**Delimiters**: `\left`, `\right` with `(`, `)`, `[`, `]`, `\{`, `\}`, `\langle`, `\rangle`, `\lfloor`, `\rfloor`, `\lceil`, `\rceil`, `|`, `\|`

**Text**: `\text`, `\mathrm`, `\textrm`, `\textit`, `\mathit`, `\textbf`, `\mathbf`, `\mathsf`, `\mathtt`, `\mathcal`, `\mathbb`, `\mathfrak`

**Environments**: `pmatrix`, `bmatrix`, `Bmatrix`, `vmatrix`, `Vmatrix`, `matrix`, `cases`
