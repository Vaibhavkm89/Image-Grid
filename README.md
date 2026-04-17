# Responsive Image Grid Layout

A modern, responsive masonry-style image gallery built with HTML and CSS Grid. The project implements a fully customized geometric grid that seamlessly adapts to different screen sizes, providing a refined user experience without relying on JavaScript or external CSS frameworks.

## Preview

![Grid Animation](./preview.webp)

## Features

- **CSS Grid Architecture**: Utilizes advanced CSS Grid capabilities (`grid-template-columns`, `grid-auto-rows`, and item spanning) to create an asymmetrical yet mathematically structured masonry layout.
- **Fluid Responsiveness**: 
  - **Desktop:** 4-column variant with custom row/column spans.
  - **Tablet:** 2-column stacked transformation adapting to mid-sized screens.
  - **Mobile:** 1-column single stack for maximum vertical readability.
- **Micro-Animations**: Features performant hardware-accelerated transitions (scaling and brightness manipulation) upon user interaction.
- **Semantic HTML**: Built on fundamental semantic tags (`<main>`, `<header>`, `<figure>`) emphasizing accessibility and structure.

## Installation

1. Clone or download the repository.
2. Open `index.html` in your preferred web browser. No compilation or external resources are required.

## Technical Implementation

The complexity of the grid is built on native CSS span capabilities, mapping individual child items to precise row and column footprints.

```html
<!-- Example of Semantic Grid Output -->
<figure class="grid-item item-1">
    <img src="asset.jpg" alt="Descriptive alt text">
</figure>
```

```css
/* Precise Component Location Mapping */
.item-1 {
    grid-column: span 2;
    grid-row: span 2;
}
```

## Structure

- `index.html` — Document structure and layout framework.
- `styles.css` — Styling variables, grid logic, and responsive breakpoints.

## Best Practices Demonstrated

- Strict separation of concerns (HTML syntax / CSS presentation).
- Explicit `object-fit: cover` utilization for stable image aspect ratios without distortion.
- Subdued fallback background colors on image wrappers, functioning as skeleton states for improved visual hierarchy during initial network load.
