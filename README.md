# Tailwind CSS Stylesheet Documentation

## Overview

This stylesheet is built on **Tailwind CSS v3.4.3** and includes custom CSS variables, utility classes, and responsive design configurations.

---

## CSS Custom Properties (Variables)

The stylesheet defines the following custom CSS variables in the `:root` selector:

| Variable | Value | Description |
|----------|-------|-------------|
| `--lightblue-main` | `#f1f5f9` | Primary light blue background color |
| `--coldgrey` | `#93aac2` | Cold grey accent color |
| `--coldgreytext` | `#a0b4c9` | Grey text color |
| `--medgrey` | `#e5eaf0` | Medium grey for borders/backgrounds |

### Usage Example

```css
.my-element {
    background-color: var(--lightblue-main);
    color: var(--coldgreytext);
    border-color: var(--medgrey);
}
```

---

## Global Reset Styles

The stylesheet includes a comprehensive CSS reset:

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

a, a:visited {
    text-decoration: none;
    color: inherit;
}

ol, ul {
    list-style-type: none;
}
```

---

## Swiper Pagination

Custom styles for Swiper.js pagination component:

```css
.swiper-pagination {
    display: var(--pagination-display) !important;
    text-align: left !important;
    max-width: calc(100% - 20px) !important;
    left: 20px !important;
    bottom: 19px !important;
    user-select: none;
}
```

### Responsive Behavior (404px+)

```css
@media screen and (min-width: 404px) {
    .swiper-pagination {
        max-width: 24rem !important;
        left: 50% !important;
        bottom: 29px !important;
        transform: translateX(-50%) !important;
    }
}
```

---

## Tailwind Utility Classes

### Positioning

| Class | CSS Property |
|-------|--------------|
| `.fixed` | `position: fixed` |
| `.absolute` | `position: absolute` |
| `.relative` | `position: relative` |
| `.inset-0` | `inset: 0` |

### Visibility & Pointer Events

| Class | CSS Property |
|-------|--------------|
| `.visible` | `visibility: visible` |
| `.pointer-events-none` | `pointer-events: none` |
| `.pointer-events-auto` | `pointer-events: auto` |

### Hover States

| Class | Effect |
|-------|--------|
| `.hover\:bg-lightblue:hover` | Light blue background on hover |
| `.hover\:bg-medgrey:hover` | Medium grey background on hover |
| `.hover\:text-black:hover` | Black text on hover |
| `.hover\:border-medgrey:hover` | Medium grey border on hover |

### Group Hover Effects

```css
.group:hover .group-hover\:scale-105 {
    --tw-scale-x: 1.05;
    --tw-scale-y: 1.05;
}

.group:hover .group-hover\:text-black {
    color: rgb(0 0 0);
}

.group:hover .group-hover\:translate-y-\[0\.4rem\] {
    --tw-translate-y: 0.4rem;
}
```

---

## Responsive Breakpoints

### Medium (md: 768px+)

```css
@media (min-width: 768px) {
    .md\:block { display: block; }
    .md\:w-\[460px\] { width: 460px; }
    .md\:w-auto { width: auto; }
    .md\:grid-cols-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
    .md\:flex-row { flex-direction: row; }
    .md\:items-center { align-items: center; }
}
```

### Large (lg: 1024px+)

```css
@media (min-width: 1024px) {
    .lg\:block { display: block; }
    .lg\:hidden { display: none; }
    .lg\:max-w-\[256px\] { max-width: 256px; }
    .lg\:grid-cols-5 { grid-template-columns: repeat(5, minmax(0, 1fr)); }
    .lg\:flex-col { flex-direction: column; }
    .lg\:gap-5 { gap: 1.25rem; }
}
```

### Extra Large (gridMax: 1280px+)

```css
@media (min-width: 1280px) {
    .gridMax\:gap-x-\[120px\] { column-gap: 120px; }
    .gridMax\:px-\[50px\] { padding-left: 50px; padding-right: 50px; }
}
```

---

## Custom Fonts

The stylesheet includes three custom font families:

### BeyondNoiseFive

```css
@font-face {
    font-family: __BeyondNoiseFive_1d0a8b;
    src: url(/_next/static/media/42912bea30682d93-s.p.woff2) format("woff2");
    font-display: swap;
}
```

### BeyondNoiseOne

```css
@font-face {
    font-family: __BeyondNoiseOne_3c257c;
    src: url(/_next/static/media/c2d38600cf492245-s.p.woff2) format("woff2");
    font-display: swap;
}
```

### AnoRegular

```css
@font-face {
    font-family: __AnoRegular_ab0cee;
    src: url(/_next/static/media/6dcb39f0984c1910-s.p.woff2) format("woff2");
    font-display: swap;
}
```

---

## Block Content Styling

Special styles for content blocks with automatic paragraph spacing:

```css
.block_content p:not(:last-child) {
    margin-bottom: 1.33em;
}

@media not all and (hover: none) {
    .block_content a:hover {
        color: var(--coldgrey);
    }
}
```

---

## File Structure

```
project/
├── styles.css      # Main stylesheet
├── index.html      # HTML demo page
└── README.md       # This documentation
```

---

## Browser Support

This stylesheet uses modern CSS features including:

- CSS Custom Properties (Variables)
- CSS Grid
- Flexbox
- CSS Transforms
- Media Queries
- `:where()` and `:is()` pseudo-classes

**Recommended browsers:** Chrome 90+, Firefox 88+, Safari 14+, Edge 90+

---

## License

Tailwind CSS is licensed under the **MIT License**.

```
MIT License | https://tailwindcss.com
```
