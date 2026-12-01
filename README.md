# Homework 10 — Responsive layout and simple CSS transitions

## Project Goal
To adapt a webpage so that it displays correctly on both narrow and wide screens.

## Technologies Used
* **HTML5** (`<meta name="viewport" content="width=device-width, initial-scale=1.0">`, embedded media `<iframe>`)
* **CSS3** (CSS custom properties `:root`, Flexbox, CSS Grid, relative units `%`, `rem`, `vw`, functions `clamp()`, `min()`, and `max()`, media queries `@media`, `transition`, states `:hover` / `:focus` / `:focus-visible`, and the `@media (prefers-reduced-motion: reduce)` rule)
* **BEM** — class organization based on the Block-Element-Modifier methodology.
* **GitHub Pages** — for publishing the finished webpage.

## Responsiveness Report
The interface's responsiveness was tested in a browser across widths ranging from `320px` to `1440px` (specifically at breakpoints `320px`, `768px`, and `1200px+`). The layout adapts using Media Queries; relative units and the functions `clamp()`, `min()`, and `max()` are employed; images are set with `max-width: 100%`; interactive elements feature `transition` effects; a `prefers-reduced-motion` rule is implemented; and there is no unwanted horizontal scrolling.

## Publication
* **GitHub Pages:**
https://github.com/dvoretskayaok-ari/home-work-10.git