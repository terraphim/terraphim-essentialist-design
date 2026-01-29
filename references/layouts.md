# Layout Patterns

Modern CSS layouts using Grid, Flexbox, and Container Queries.

## Table of Contents
- [Expanding Gallery Grid](#expanding-gallery-grid)
- [Single-Purpose Utilities](#single-purpose-utilities)
- [Container Queries](#container-queries)
- [Responsive Patterns](#responsive-patterns)

---

## Expanding Gallery Grid

A responsive grid where items expand on hover, redistributing space fluidly.

### CSS Implementation

```css
.gallery-grid {
  /* Default: 9 equal columns */
  --grid-cols: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;

  display: grid;
  grid-template-columns: var(--grid-cols);
  gap: var(--space-2);
  transition: grid-template-columns var(--duration-deliberate) var(--ease-out-expo);
}

/* Expansion states using :has() */
.gallery-grid:has(.gallery-item:nth-child(1):hover) {
  --grid-cols: 6fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;
}
.gallery-grid:has(.gallery-item:nth-child(2):hover) {
  --grid-cols: 1fr 1fr 1fr 6fr 1fr 1fr 1fr 1fr 1fr;
}
.gallery-grid:has(.gallery-item:nth-child(3):hover) {
  --grid-cols: 1fr 1fr 1fr 1fr 1fr 6fr 1fr 1fr 1fr;
}
.gallery-grid:has(.gallery-item:nth-child(4):hover) {
  --grid-cols: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 6fr 1fr;
}
```

### Gallery Items with Notched Corners

```css
.gallery-item {
  position: relative;
  overflow: hidden;
  border: 4px solid var(--silver-50);
  background-size: 450px 100%;
  background-position: center;
  transition: all var(--duration-deliberate) var(--ease-out-expo);

  /* Notched corner effect */
  border-radius: 0 0 0 30% / 0 0 0 50%;

  /* Overlapping placement */
  grid-row: 1;
}

.gallery-item:first-child {
  border-radius: 0 0 0 0 / 0 0 0 200px;
}

/* Remove notch on hover */
.gallery-item:hover,
.gallery-item:hover + .gallery-item {
  border-radius: 0;
}

/* Column spans for overlap */
.gallery-item:nth-child(1) { grid-column: 1 / span 3; }
.gallery-item:nth-child(2) { grid-column: 3 / span 3; }
.gallery-item:nth-child(3) { grid-column: 5 / span 3; }
.gallery-item:nth-child(4) { grid-column: 7 / span 3; }
```

### Counter Labels

```css
.gallery-grid {
  counter-reset: gallery-counter;
}

.gallery-item::after {
  content: counter(gallery-counter) ".";
  counter-increment: gallery-counter;

  position: absolute;
  inset-block-start: var(--space-2);
  inset-inline-start: var(--space-4);
  font-size: var(--text-2xl);
  scale: 0;
  transition: scale var(--duration-quick) var(--ease-out-expo);
}

.gallery-item:hover::after {
  scale: 1;
}
```

### HTML Structure

```html
<div class="gallery-grid">
  <div class="gallery-item" style="--bg-img: url(image1.jpg)"></div>
  <div class="gallery-item" style="--bg-img: url(image2.jpg)"></div>
  <div class="gallery-item" style="--bg-img: url(image3.jpg)"></div>
  <div class="gallery-item" style="--bg-img: url(image4.jpg)"></div>
</div>
```

---

## Single-Purpose Utilities

Composable layout primitives. Each does one thing well.

### Stack (Vertical Rhythm)

```css
.stack {
  display: flex;
  flex-direction: column;
  gap: var(--stack-gap, var(--space-4));
}

.stack[data-gap="tight"] { --stack-gap: var(--space-2); }
.stack[data-gap="loose"] { --stack-gap: var(--space-8); }

/* Recursive stack: nested stacks inherit gap */
.stack-recursive > * + * {
  margin-block-start: var(--stack-gap, var(--space-4));
}
```

### Cluster (Horizontal Wrapping)

```css
.cluster {
  display: flex;
  flex-wrap: wrap;
  gap: var(--cluster-gap, var(--space-4));
  align-items: center;
}

/* Justify variants */
.cluster[data-justify="between"] { justify-content: space-between; }
.cluster[data-justify="center"] { justify-content: center; }
.cluster[data-justify="end"] { justify-content: flex-end; }
```

### Sidebar Layout

```css
.with-sidebar {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-6);
}

.with-sidebar > :first-child {
  flex-basis: 280px;
  flex-grow: 1;
}

.with-sidebar > :last-child {
  flex-basis: 0;
  flex-grow: 999;
  min-inline-size: 60%;
}
```

### Center (Constrained Content)

```css
.center {
  box-sizing: content-box;
  max-inline-size: var(--max-content-width);
  margin-inline: auto;
  padding-inline: var(--container-padding);
}

/* Wide variant for dashboards */
.center[data-wide] {
  max-inline-size: var(--max-wide-content);
}
```

### Cover (Full Height with Centered Content)

```css
.cover {
  display: flex;
  flex-direction: column;
  min-block-size: 100vh;
  padding: var(--space-4);
}

.cover > * {
  margin-block: var(--space-4);
}

.cover > :first-child:not(.cover-centered) {
  margin-block-start: 0;
}

.cover > :last-child:not(.cover-centered) {
  margin-block-end: 0;
}

.cover > .cover-centered {
  margin-block: auto;
}
```

### Grid Auto-Fit

```css
.auto-grid {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(min(100%, var(--auto-grid-min, 250px)), 1fr)
  );
  gap: var(--space-4);
}
```

---

## Container Queries

Component-level responsive design.

### Setup

```css
/* Define containment context */
.card-container {
  container-type: inline-size;
  container-name: card;
}
```

### Responsive Card

```css
.card {
  display: grid;
  gap: var(--space-4);
}

/* Small container: stack vertically */
@container card (max-width: 300px) {
  .card {
    grid-template-columns: 1fr;
  }

  .card-image {
    aspect-ratio: 16 / 9;
  }
}

/* Medium container: side by side */
@container card (min-width: 301px) and (max-width: 500px) {
  .card {
    grid-template-columns: 1fr 2fr;
  }

  .card-image {
    aspect-ratio: 1;
  }
}

/* Large container: featured layout */
@container card (min-width: 501px) {
  .card {
    grid-template-columns: 1fr 1fr;
    grid-template-rows: auto 1fr;
  }

  .card-image {
    grid-row: 1 / -1;
  }
}
```

---

## Responsive Patterns

### Fluid Typography Container

```css
.prose {
  max-inline-size: var(--max-content-width);
  margin-inline: auto;
  padding-inline: var(--container-padding);

  /* Fluid line height */
  line-height: clamp(1.5, 1.4 + 0.5vw, 1.75);
}

.prose > * + * {
  margin-block-start: var(--space-4);
}

.prose > h2 + * {
  margin-block-start: var(--space-2);
}
```

### Responsive Grid Breakpoints

```css
.responsive-grid {
  display: grid;
  gap: var(--space-4);

  /* Mobile: 1 column */
  grid-template-columns: 1fr;
}

@media (min-width: 40em) {
  .responsive-grid {
    /* Tablet: 2 columns */
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 64em) {
  .responsive-grid {
    /* Desktop: 3 columns */
    grid-template-columns: repeat(3, 1fr);
  }
}
```

### Intrinsic Sizing

```css
/* Let content determine width, with constraints */
.intrinsic {
  width: fit-content;
  min-width: min-content;
  max-width: max-content;
}

/* Full bleed within constrained parent */
.full-bleed {
  width: 100vw;
  margin-inline-start: 50%;
  transform: translateX(-50%);
}
```

---

## HTML Examples

### Complete Gallery

```html
<section class="center" data-wide>
  <div class="gallery-grid">
    <div class="gallery-item"
         style="background-image: var(--bg-img);
                --bg-img: url('/images/arch-1.jpg')">
    </div>
    <div class="gallery-item"
         style="background-image: var(--bg-img);
                --bg-img: url('/images/arch-2.jpg')">
    </div>
    <div class="gallery-item"
         style="background-image: var(--bg-img);
                --bg-img: url('/images/arch-3.jpg')">
    </div>
    <div class="gallery-item"
         style="background-image: var(--bg-img);
                --bg-img: url('/images/arch-4.jpg')">
    </div>
  </div>
</section>
```

### Sidebar with Cards

```html
<div class="with-sidebar">
  <aside class="stack" data-gap="tight">
    <nav>...</nav>
  </aside>
  <main class="stack">
    <div class="auto-grid">
      <article class="card">...</article>
      <article class="card">...</article>
      <article class="card">...</article>
    </div>
  </main>
</div>
```
