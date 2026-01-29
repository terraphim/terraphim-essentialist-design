# Neumorphic Depth System

Detailed patterns for implementing neumorphic UI with modern CSS.

## Table of Contents
- [Physics Principles](#physics-principles)
- [Raised State](#raised-state)
- [Pressed State](#pressed-state)
- [Interactive Button](#interactive-button)
- [Circular Elements](#circular-elements)
- [CSS Layers](#css-layers)

---

## Physics Principles

Neumorphism encodes interactivity through light physics:
- **Raised elements** can be pressed (interactive)
- **Pressed elements** are active or accepting input (inset)
- Light source is always **top-left**
- Shadows create depth perception without artificial drop shadows

```css
/* Depth variable controls elevation */
.element {
  --depth: 3; /* 1-5 scale */
}
```

---

## Raised State

Interactive elements that appear elevated above the surface.

```css
.raised {
  --depth: 3;
  position: relative;
  background: var(--silver-100);
  border-radius: var(--radius-md);

  /* Shadow (bottom-right): depth indicator */
  box-shadow:
    var(--shadow-source)
    calc(0.33rem * var(--depth))
    calc(0.33rem * var(--depth))
    0.6rem;
}

/* Light edge requires pseudo-element for proper layering */
.raised::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  pointer-events: none;
  box-shadow:
    var(--light-source)
    calc(-0.33rem * var(--depth))
    calc(-0.33rem * var(--depth))
    0.6rem;
}
```

---

## Pressed State

Active or inset elements that appear pushed into the surface.

```css
.pressed {
  --depth: 2;
  position: relative;
  background: var(--silver-100);
  border-radius: var(--radius-md);

  /* Inset shadow creates "pushed in" effect */
  box-shadow:
    inset var(--shadow-source)
    calc(0.25rem * var(--depth))
    calc(0.25rem * var(--depth))
    0.6rem;
}

.pressed::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  pointer-events: none;
  box-shadow:
    inset var(--light-source)
    calc(-0.25rem * var(--depth))
    calc(-0.25rem * var(--depth))
    0.6rem;
}
```

---

## Interactive Button

Complete button pattern with hover and active states.

```css
.btn-neumorphic {
  --depth: 3;

  /* Reset */
  appearance: none;
  border: none;
  background: none;
  font: inherit;
  cursor: pointer;

  /* Base styling */
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  padding: var(--space-3) var(--space-6);
  background: var(--silver-100);
  border-radius: var(--radius-sm);
  color: var(--ink-900);
  font-weight: 500;

  /* Raised state */
  box-shadow:
    var(--shadow-source)
    calc(0.33rem * var(--depth))
    calc(0.33rem * var(--depth))
    0.6rem;

  /* Physical transition */
  transition:
    box-shadow var(--duration-quick) var(--duration-quick) ease-in,
    transform var(--duration-instant) ease-out;
}

.btn-neumorphic::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  pointer-events: none;
  box-shadow:
    var(--light-source)
    calc(-0.33rem * var(--depth))
    calc(-0.33rem * var(--depth))
    0.6rem;
  transition: box-shadow var(--duration-quick) var(--duration-quick) ease-in;
}

/* Hover: slight lift */
.btn-neumorphic:hover {
  --depth: 4;
}

/* Active: press down */
.btn-neumorphic:active {
  --depth: 2;
  transform: translateY(2px);

  /* Switch to inset shadows */
  box-shadow:
    inset var(--shadow-source)
    calc(0.25rem * var(--depth))
    calc(0.25rem * var(--depth))
    0.6rem;
}

.btn-neumorphic:active::before {
  box-shadow:
    inset var(--light-source)
    calc(-0.25rem * var(--depth))
    calc(-0.25rem * var(--depth))
    0.6rem;
}

/* Focus: accessibility ring */
.btn-neumorphic:focus-visible {
  outline: 2px solid var(--signal-focus);
  outline-offset: 2px;
}
```

---

## Circular Elements

Spherical neumorphic elements with radial gradients.

```css
/* Raised sphere */
.sphere {
  --depth: 3;
  border-radius: 50%;
  background: radial-gradient(
    circle at 40% 40%,
    var(--light-source),
    transparent,
    var(--shadow-source)
  );
  box-shadow:
    var(--shadow-source)
    calc(0.33rem * var(--depth))
    calc(0.33rem * var(--depth))
    0.6rem;
}

/* Inset sphere */
.sphere-inset {
  border-radius: 50%;
  background: radial-gradient(
    circle at 75% 75%,
    var(--light-source),
    transparent,
    var(--shadow-source)
  );
}

/* Interactive sphere button */
.sphere-btn {
  cursor: pointer;
  border-radius: 50%;
  background: radial-gradient(
    circle at 50% 50%,
    var(--light-source) 15%,
    transparent 30%,
    var(--shadow-source)
  );
  background-position: -4rem -4rem;
  background-size: 200% 200%;
  box-shadow:
    var(--shadow-source) 0.33rem 0.33rem 0.6rem;
  transition:
    background var(--duration-standard) ease-in-out,
    box-shadow var(--duration-quick) var(--duration-quick) ease-in-out;
}

.sphere-btn:hover {
  background-position: -2rem -2rem;
  box-shadow: var(--shadow-source) 0 0 0;
}
```

---

## CSS Layers

Use `@layer` for proper cascade control in modern browsers.

```css
@layer neumorphic {
  /* Base raised utility */
  [data-raised] {
    --depth: var(--raised-depth, 3);
    position: relative;
    box-shadow:
      var(--shadow-source)
      calc(0.33rem * var(--depth))
      calc(0.33rem * var(--depth))
      0.6rem;
  }

  [data-raised]::before {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: inherit;
    pointer-events: none;
    box-shadow:
      var(--light-source)
      calc(-0.33rem * var(--depth))
      calc(-0.33rem * var(--depth))
      0.6rem;
  }

  /* Base pressed utility */
  [data-pressed] {
    --depth: var(--pressed-depth, 2);
    position: relative;
    box-shadow:
      inset var(--shadow-source)
      calc(0.25rem * var(--depth))
      calc(0.25rem * var(--depth))
      0.6rem;
  }

  [data-pressed]::before {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: inherit;
    pointer-events: none;
    box-shadow:
      inset var(--light-source)
      calc(-0.25rem * var(--depth))
      calc(-0.25rem * var(--depth))
      0.6rem;
  }
}
```

Usage with data attributes:

```html
<div data-raised style="--raised-depth: 4">Elevated card</div>
<input data-pressed type="text" placeholder="Inset input">
```

---

## Elevation Scale

| Level | `--depth` | Shadow Offset | Use Case |
|-------|-----------|---------------|----------|
| 0 | inset | n/a | Pressed, inputs |
| 1 | 1 | 0.33rem | Disabled |
| 2 | 2 | 0.66rem | Default cards |
| 3 | 3 | 1rem | Interactive |
| 4 | 4 | 1.33rem | Hover |
| 5 | 5 | 1.66rem | Primary actions |

---

## Anti-Patterns

Avoid these neumorphic mistakes:

```yaml
violations:
  - Neumorphic text (illegible, breaks accessibility)
  - Neumorphic on dark backgrounds (light physics break)
  - Mixing neumorphic with drop shadows (conflicting systems)
  - Neumorphic on elements < 24px (too small for depth perception)
  - --depth > 5 (unrealistic, cartoon-like)
  - Inset + raised on same element simultaneously
```
