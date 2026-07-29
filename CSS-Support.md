# CSS Support

Full CSS parsing and cascade implementation in pure Rust.

## Selectors

| Type | Syntax | Example |
|------|--------|---------|
| Type | `tag` | `p`, `h1`, `div` |
| Class | `.name` | `.highlight` |
| ID | `#name` | `#header` |
| Attribute | `[attr]`, `[attr="val"]` | `[type="text"]` |
| Descendant | `A B` | `div p` |
| Child | `A > B` | `ul > li` |
| Adjacent sibling | `A + B` | `h1 + p` |
| General sibling | `A ~ B` | `h1 ~ p` |
| Comma | `A, B` | `h1, h2, h3` |
| Combined | `tag.class#id` | `div.card#main` |

### Pseudo-classes

| Pseudo-class | Description |
|-------------|-------------|
| `:first-child` | First child of parent |
| `:last-child` | Last child of parent |
| `:nth-child(an+b)` | nth child matching formula |
| `:not(selector)` | Negation |

### Pseudo-elements

| Pseudo-element | Description |
|---------------|-------------|
| `::before` | Content before element |
| `::after` | Content after element |

Both support `content: "text"` and `content: counter()`.

## Properties

### Typography

| Property | Values |
|----------|--------|
| `font-family` | `sans-serif`, `serif`, `monospace`, custom names |
| `font-size` | `px`, `pt`, `em`, `rem`, `%`, named sizes |
| `font-weight` | `normal`, `bold`, numeric (100-900) |
| `font-style` | `normal`, `italic` |
| `text-align` | `left`, `center`, `right`, `justify` |
| `text-decoration` | `underline`, `overline`, `line-through`, `none` |
| `text-decoration-style` | `solid`, `wavy` |
| `text-decoration-thickness` | length |
| `text-decoration-color` | color value |
| `text-decoration-skip-ink` | `auto`, `none`, `all` |
| `text-underline-offset` | length |
| `text-transform` | `uppercase`, `lowercase`, `capitalize`, `none` |
| `text-indent` | length |
| `text-overflow` | `clip`, `ellipsis` |
| `letter-spacing` | length |
| `word-spacing` | length |
| `line-height` | number, length |
| `white-space` | `normal`, `nowrap`, `pre`, `pre-wrap` |
| `vertical-align` | `baseline`, `top`, `middle`, `bottom`, `sub`, `super` |
| `overflow-wrap` | `normal`, `break-word`, `anywhere` |

### Box Model

| Property | Values |
|----------|--------|
| `width`, `height` | length, `%`, `auto` |
| `min-width`, `max-width` | length, `%` |
| `min-height`, `max-height` | length, `%` |
| `margin` | length, `%`, `auto` (all sides, shorthand) |
| `padding` | length, `%` (all sides, shorthand) |
| `box-sizing` | `content-box`, `border-box` |

### Borders

| Property | Values |
|----------|--------|
| `border` | shorthand: `width style color` |
| `border-top/right/bottom/left` | individual sides |
| `border-radius` | length |
| `outline` | shorthand |
| `outline-width`, `outline-color` | individual |

### Backgrounds

| Property | Values |
|----------|--------|
| `background-color` | color value |
| `background` | shorthand |
| `background-image` | `linear-gradient()`, `radial-gradient()`, `conic-gradient()`, SVG data URIs, raster image URLs |
| `background-attachment` | `scroll`, `fixed`, `local` |
| `background-origin` | `padding-box`, `border-box`, `content-box` |
| `background-position` | keywords, length |
| `background-size` | keywords, length |
| `background-repeat` | keywords |

Gradient syntax: `linear-gradient(direction, color1, color2, ...)` with color stops. All three gradient functions also support a `repeating-` prefix (e.g. `repeating-conic-gradient()`).

### Layout

| Property | Values |
|----------|--------|
| `display` | `block`, `inline`, `inline-block`, `flex`, `inline-flex`, `grid`, `inline-grid`, `table`, `inline-table`, `table-row-group`, `table-header-group`, `table-footer-group`, `table-row`, `table-cell`, `table-column-group`, `table-column`, `table-caption`, `list-item`, `none` |
| `position` | `static`, `relative`, `absolute`, `fixed`, `sticky` |
| `top`, `left` | length |
| `float` | `left`, `right`, `none` (right works correctly on Container + TextBlock) |
| `clear` | `left`, `right`, `both`, `none` |
| `overflow` | `visible`, `hidden` |
| `visibility` | `visible`, `hidden` |
| `opacity` | 0.0 to 1.0 |
| `z-index` | integer |

### Flexbox

| Property | Values |
|----------|--------|
| `flex-direction` | `row`, `column`, `row-reverse`, `column-reverse` |
| `flex-wrap` | `wrap`, `nowrap` |
| `justify-content` | `flex-start`, `center`, `flex-end`, `space-between`, `space-around` |
| `align-items` | `flex-start`, `center`, `flex-end`, `stretch` |
| `flex` | shorthand for grow/shrink/basis |
| `flex-grow`, `flex-shrink` | number |
| `flex-basis` | length, `auto` |
| `gap`, `row-gap`, `column-gap` | length |

### CSS Grid

| Property | Values |
|----------|--------|
| `grid-template-columns` | fixed, `fr`, `auto`, `repeat()`, `minmax()` |
| `grid-template-rows` | fixed, `fr`, `auto` |
| `grid-gap`, `grid-column-gap`, `grid-row-gap` | length |
| `grid-auto-columns` | track sizing |

`repeat()` supports `auto-fill` and `auto-fit`.

### Tables

| Property | Values |
|----------|--------|
| `border-collapse` | `collapse`, `separate` |
| `border-spacing` | length |
| `table-layout` | `auto`, `fixed` |

### Multi-column Layout

| Property | Values |
|----------|--------|
| `column-count` | integer, `auto` |
| `column-width` | length, `auto` |
| `columns` | shorthand for `column-count` and `column-width` |
| `column-gap` | length, `%`, `normal` |
| `column-rule` | shorthand: `width style color` |
| `column-rule-width`, `column-rule-style`, `column-rule-color` | individual longhands |
| `column-span` | `none`, `all` |
| `column-fill` | `balance`, `auto` |

### Lists

| Property | Values |
|----------|--------|
| `list-style-type` | `disc`, `circle`, `square`, `decimal`, `lower-alpha`, `upper-alpha`, `lower-roman`, `upper-roman`, `none` |
| `list-style-position` | `inside`, `outside` |

### Counters

| Property | Values |
|----------|--------|
| `counter-reset` | name, name value |
| `counter-increment` | name, name value |
| `content` | `counter(name)`, `"string"` |

### Transforms

| Property | Values |
|----------|--------|
| `transform` | `rotate(deg)`, `scale(x, y)`, `scaleX(x)`, `scaleY(y)`, `translate(x, y)`, `translateX(x)`, `translateY(y)`, `skew(x, y)`, `skewX(x)`, `skewY(y)` |

Multiple transforms can be chained: `transform: rotate(10deg) scale(1.1) translateX(10px)`. Chained transforms are composed into a single affine matrix.

### Text Direction

| Property | Values |
|----------|--------|
| `dir` attribute | `ltr`, `rtl` |
| `direction` | `ltr`, `rtl` |

The HTML `dir="rtl"` attribute (or CSS `direction: rtl`) sets right-to-left text direction and auto-applies `text-align: right`. Mixed LTR/RTL content is reordered per the Unicode Bidirectional Algorithm (UAX #9) so Arabic/Hebrew runs inside a Latin paragraph (or vice versa) render in visual order.

### Effects

| Property | Values |
|----------|--------|
| `box-shadow` | `offset-x offset-y color`, `offset-x offset-y blur-radius color` (blur via multi-layer approximation) |
| `clip-path` | `circle()`, `ellipse()`, `inset()`, `polygon()`, `path()`, `rect()`, `xywh()`, `url(#id)`; applies to any element |
| `filter` | `grayscale()`, `sepia()`, `invert()`, `brightness()`, `contrast()`, `saturate()`, `hue-rotate()`, `opacity()`, `blur()`, `drop-shadow()` |
| `mix-blend-mode` | `normal`, `multiply`, `screen`, `overlay`, `darken`, `lighten`, `color-dodge`, `color-burn`, `hard-light`, `soft-light`, `difference`, `exclusion`, `hue`, `saturation`, `color`, `luminosity` |
| `background-blend-mode` | same keywords as `mix-blend-mode`; comma-separated list for multiple background layers |
| `isolation` | `auto`, `isolate` |
| `object-fit` | `fill`, `contain`, `cover`, `none`, `scale-down` |
| `object-position` | keyword/length/percentage pairs (e.g. `center`, `50% 50%`, `left 10px`) |
| `mask-image` | `linear-gradient()`, `radial-gradient()`, `conic-gradient()`, `url()` (SVG data URI or file), `url(#id)` reference; multi-layer via comma list |

## Colors

| Format | Example |
|--------|---------|
| Named | `red`, `navy`, `transparent` |
| Hex 3-digit | `#F00` |
| Hex 4-digit (RGBA) | `#F00A` |
| Hex 6-digit | `#FF0000` |
| Hex 8-digit (RRGGBBAA) | `#FF00000D` |
| `rgb()` | `rgb(255, 0, 0)` |

## Units

| Unit | Description |
|------|-------------|
| `px` | Pixels (1px = 0.75pt) |
| `pt` | Points (1/72 inch) |
| `em` | Relative to parent font-size |
| `rem` | Relative to root font-size |
| `%` | Percentage of parent |
| `vh`, `vw` | Viewport height/width (resolves against actual page size) |
| `mm`, `cm`, `in` | Physical units |

## Functions

### calc()

Arithmetic in property values: `calc(100% - 20px)`. Supports `+`, `-`, `*`, `/` with mixed units.

### var()

Custom properties with optional fallback: `var(--my-color, red)`.

## @-Rules

### @page

Controls page dimensions and margins:

```css
@page {
  size: A4 landscape;
  margin: 1in;
}
```

Supported sizes: `A4`, `A3`, `A5`, `B5`, `JIS-B4`, `JIS-B5`, `Letter`, `Legal`, `Ledger`, `portrait`, `landscape`, or custom `width height`.

#### Page selectors

| Selector | Example | Description |
|----------|---------|-------------|
| (universal) | `@page { ... }` | Matches every page |
| `:first` | `@page :first { ... }` | First page only |
| `:left` | `@page :left { ... }` | Left (even) pages |
| `:right` | `@page :right { ... }` | Right (odd) pages |
| `:blank` | `@page :blank { ... }` | Blank pages |
| Named | `@page cover { ... }` | Pages using `page: cover` |
| Compound | `@page chapter:left:first { ... }` | Selectors can be combined |
| List | `@page title, chapter:right { ... }` | Comma-separated selector list |

Additional `@page` properties: `bleed`, `marks` (crop/cross), `page-orientation`, `counter-reset`, `counter-increment`, and `background`/`background-*` for bleed-area painting.

### @font-face

Embeds custom TrueType fonts:

```css
@font-face {
  font-family: "MyFont";
  src: url("font.ttf");
}
```

### @media

Media queries for print/screen and page dimensions:

```css
@media print { ... }
@media (min-width: 500pt) { ... }
@media (orientation: landscape) { ... }
```

### @import

Imports external stylesheets (local files only, path traversal blocked):

```css
@import "styles.css";
```

## Layout Behavior Notes

- **Descendant selectors in text runs**: selectors like `pre code` and `div span` correctly apply styles within inline text collection.
- **`margin-left`/`margin-right`**: properly applied on block elements.
- **Percentage `width`**: resolves against the layout parent's width (not the style-time parent).
- **List indentation**: uses `padding-left` matching Chrome UA defaults.
- **Inline element padding**: renders correctly using a single BT block with boundary-only padding (no duplicate padding on each text segment).
- **`vw`/`vh` units**: resolve against actual `@page` size.
- **Body background**: confined to the content area (inside `@page` margins), matching Chrome's print model.
- **Body margins in print**: `margin-top` applies only on page 1, `margin-bottom` only on the last page; left/right apply every page. First in-flow child's `margin-top` collapses through root.
