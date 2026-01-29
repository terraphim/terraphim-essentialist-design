# Design Tokens Reference

Complete token definitions for the Terraphim Essentialist Design System using CSS Custom Properties (CSS Variables) - the modern web standard.

## Table of Contents
- [Colors](#colors)
- [Spacing](#spacing)
- [Typography](#typography)
- [Timing](#timing)
- [Neumorphic](#neumorphic)

---

## Colors

### Core Palette

```css
:root {
  /* Ink - Primary text and UI */
  --ink-900: oklch(0% 0 0);           /* #0a0a0a equivalent */
  --ink-700: oklch(20% 0 0);          /* #2d2d2d equivalent */
  --ink-500: oklch(40% 0 0);          /* #5c5c5c equivalent */

  /* Silver - Surfaces and backgrounds */
  --silver-400: oklch(65% 0 0);       /* #9e9e9e equivalent */
  --silver-200: oklch(85% 0 0);       /* #d4d4d4 equivalent */
  --silver-100: oklch(92% 0 0);       /* #ebebeb equivalent */
  --silver-50: oklch(96% 0 0);        /* #f5f5f5 equivalent */
  --white: oklch(100% 0 0);           /* #ffffff */

  /* Fallbacks for browsers without oklch */
  --ink-900-fallback: #0a0a0a;
  --silver-50-fallback: #f5f5f5;
}
```

### Signal Colors (Use Sparingly)

```css
:root {
  /* Error - Destructive actions only */
  --signal-error: oklch(45% 0.2 25);    /* #b91c1c equivalent */

  /* Success - Confirmation only */
  --signal-success: oklch(40% 0.15 145); /* #166534 equivalent */

  /* Focus - Keyboard focus rings only */
  --signal-focus: oklch(45% 0.2 260);   /* #1d4ed8 equivalent */
}
```

### Usage Ratios

- 70% grayscale surfaces
- 25% ink text
- 5% or less functional signals

---

## Spacing

### 8-Point Grid (using rem for accessibility)

```css
:root {
  --space-unit: 0.5rem;  /* 8px at default font size */

  --space-0: 0;
  --space-1: 0.25rem;    /* 4px  - Tight spacing */
  --space-2: 0.5rem;     /* 8px  - Default minimum */
  --space-3: 0.75rem;    /* 12px - Related elements */
  --space-4: 1rem;       /* 16px - Standard gap */
  --space-6: 1.5rem;     /* 24px - Section spacing */
  --space-8: 2rem;       /* 32px - Major divisions */
  --space-12: 3rem;      /* 48px - Component isolation */
  --space-16: 4rem;      /* 64px - Page sections */
  --space-24: 6rem;      /* 96px - Hero spacing */
}
```

### Constraints

```css
:root {
  --max-content-width: 72ch;        /* Optimal reading length */
  --max-wide-content: 75rem;        /* 1200px - Dashboard layouts */
  --min-touch-target: 2.75rem;      /* 44px - Accessibility */

  /* Fluid container padding */
  --container-padding: clamp(1rem, 5vw, 3rem);
}
```

---

## Typography

### Font Stacks

```css
:root {
  /* Display: Headlines, hero text */
  --font-display: 'Alumni Sans Pinstripe', 'Bebas Neue', system-ui, sans-serif;

  /* Body: All other text */
  --font-body: 'Jura', 'Work Sans', system-ui, sans-serif;

  /* Mono: Code, technical content */
  --font-mono: 'JetBrains Mono', 'Fira Code', ui-monospace, monospace;
}
```

### Fluid Type Scale (clamp for responsiveness)

```css
:root {
  --text-xs: clamp(0.7rem, 0.65rem + 0.25vw, 0.75rem);
  --text-sm: clamp(0.8rem, 0.75rem + 0.25vw, 0.875rem);
  --text-base: clamp(0.95rem, 0.9rem + 0.25vw, 1rem);
  --text-lg: clamp(1.1rem, 1rem + 0.5vw, 1.25rem);
  --text-xl: clamp(1.25rem, 1.1rem + 0.75vw, 1.5rem);
  --text-2xl: clamp(1.5rem, 1.25rem + 1vw, 2rem);
  --text-3xl: clamp(1.75rem, 1.5rem + 1.5vw, 2.5rem);
  --text-4xl: clamp(2rem, 1.75rem + 2vw, 3rem);
}
```

### Line Heights

```css
:root {
  --leading-none: 1;
  --leading-tight: 1.25;
  --leading-normal: 1.5;
  --leading-relaxed: 1.75;
}
```

---

## Timing

### Duration Scale

```css
:root {
  --duration-instant: 100ms;
  --duration-quick: 150ms;
  --duration-standard: 250ms;
  --duration-deliberate: 400ms;
  --duration-dramatic: 600ms;
}
```

### Easing Functions

```css
:root {
  /* Entrances - decelerate into view */
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);

  /* Exits - accelerate out */
  --ease-in-expo: cubic-bezier(0.7, 0, 0.84, 0);

  /* Interactive - springy response */
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);

  /* Subtle - hover states */
  --ease-subtle: cubic-bezier(0.25, 0.1, 0.25, 1);
}
```

---

## Neumorphic

### Shadow Sources

```css
:root {
  --light-source: oklch(100% 0 0 / 0.5);
  --shadow-source: oklch(0% 0 0 / 0.5);

  /* Fallbacks */
  --light-source-fallback: rgba(255, 255, 255, 0.5);
  --shadow-source-fallback: rgba(0, 0, 0, 0.5);
}
```

### Border Radius

```css
:root {
  --radius-sm: 0.5rem;   /* 8px - Buttons, inputs */
  --radius-md: 0.75rem;  /* 12px - Cards, containers */
}
```

### Height Scale

| Level | `--depth` | Use Case |
|-------|-----------|----------|
| 0 | inset | Pressed, inputs |
| 1 | 1 | Disabled |
| 2 | 2 | Default cards |
| 3 | 3 | Interactive |
| 4 | 4 | Hover |
| 5 | 5 | Primary actions |

---

## Complete CSS Custom Properties Export

```css
:root {
  /* === TERRAPHIM ESSENTIALIST DESIGN TOKENS === */

  /* Colors - oklch for perceptual uniformity */
  --ink-900: oklch(0% 0 0);
  --ink-700: oklch(20% 0 0);
  --ink-500: oklch(40% 0 0);
  --silver-400: oklch(65% 0 0);
  --silver-200: oklch(85% 0 0);
  --silver-100: oklch(92% 0 0);
  --silver-50: oklch(96% 0 0);
  --white: oklch(100% 0 0);
  --signal-error: oklch(45% 0.2 25);
  --signal-success: oklch(40% 0.15 145);
  --signal-focus: oklch(45% 0.2 260);

  /* Spacing - rem for accessibility */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-6: 1.5rem;
  --space-8: 2rem;
  --space-12: 3rem;
  --space-16: 4rem;
  --space-24: 6rem;

  /* Typography */
  --font-display: 'Alumni Sans Pinstripe', system-ui, sans-serif;
  --font-body: 'Jura', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', ui-monospace, monospace;

  /* Timing */
  --duration-instant: 100ms;
  --duration-quick: 150ms;
  --duration-standard: 250ms;
  --duration-deliberate: 400ms;
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in-expo: cubic-bezier(0.7, 0, 0.84, 0);

  /* Neumorphic */
  --light-source: oklch(100% 0 0 / 0.5);
  --shadow-source: oklch(0% 0 0 / 0.5);
  --radius-sm: 0.5rem;
  --radius-md: 0.75rem;
}
```
