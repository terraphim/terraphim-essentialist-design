# Motion Choreography

Purposeful animation patterns using modern CSS and Web Animations API.

## Table of Contents
- [Core Principles](#core-principles)
- [Staggered Reveals](#staggered-reveals)
- [Hover Physics](#hover-physics)
- [View Transitions](#view-transitions)
- [Scroll Animations](#scroll-animations)
- [Reduced Motion](#reduced-motion)

---

## Core Principles

> "If motion does not teach, it distracts."

Animation serves exactly three purposes:
1. **State change** - User knows something happened
2. **Hierarchy** - Motion sequence shows relationships
3. **Feedback** - Confirms user action received

**Forbidden uses:**
- Animation for visual interest
- Looping decorative motion
- Transition for its own sake

---

## Staggered Reveals

Elements in a group reveal sequentially to show hierarchy.

### CSS-only (using animation-delay)

```css
.stagger-reveal > * {
  opacity: 0;
  transform: translateY(0.5rem);
  animation: reveal-up var(--duration-standard) var(--ease-out-expo) forwards;
}

/* Stagger using nth-child */
.stagger-reveal > *:nth-child(1) { animation-delay: 0ms; }
.stagger-reveal > *:nth-child(2) { animation-delay: 50ms; }
.stagger-reveal > *:nth-child(3) { animation-delay: 100ms; }
.stagger-reveal > *:nth-child(4) { animation-delay: 150ms; }
.stagger-reveal > *:nth-child(5) { animation-delay: 200ms; }
.stagger-reveal > *:nth-child(6) { animation-delay: 250ms; }

@keyframes reveal-up {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

### Modern CSS (using custom property calculation)

```css
.stagger-reveal > * {
  --stagger-index: 0;
  --stagger-delay: 50ms;

  opacity: 0;
  transform: translateY(0.5rem);
  animation:
    reveal-up
    var(--duration-standard)
    var(--ease-out-expo)
    calc(var(--stagger-index) * var(--stagger-delay))
    forwards;
}

/* Set index in HTML: style="--stagger-index: 0" */
```

### Web Animations API (JavaScript)

```javascript
function staggerReveal(container, options = {}) {
  const {
    delay = 50,
    duration = 250,
    distance = 8
  } = options;

  const children = container.children;

  Array.from(children).forEach((child, index) => {
    child.animate([
      { opacity: 0, transform: `translateY(${distance}px)` },
      { opacity: 1, transform: 'translateY(0)' }
    ], {
      duration,
      delay: index * delay,
      easing: 'cubic-bezier(0.16, 1, 0.3, 1)',
      fill: 'forwards'
    });
  });
}

// Usage
staggerReveal(document.querySelector('.card-list'), { delay: 75 });
```

---

## Hover Physics

Hover interactions follow physical metaphors: lift, grow, or glow.

### Lift Pattern

```css
.card-lift {
  transition:
    transform var(--duration-quick) var(--ease-subtle),
    box-shadow var(--duration-quick) var(--ease-subtle);
}

.card-lift:hover {
  transform: translateY(-2px);
  --depth: 4; /* Increase neumorphic elevation */
}

/* GPU acceleration hint */
.card-lift {
  will-change: transform;
}
```

### Scale Pattern (use sparingly)

```css
.card-scale {
  transition: transform var(--duration-quick) var(--ease-spring);
}

.card-scale:hover {
  transform: scale(1.02);
}
```

### Label Reveal Pattern

```css
.card-reveal {
  position: relative;
  overflow: hidden;
}

.card-reveal::after {
  content: attr(data-label);
  position: absolute;
  inset-block-end: 0;
  inset-inline: 0;
  padding: var(--space-2);
  background: var(--ink-900);
  color: var(--white);
  transform: translateY(100%);
  transition: transform var(--duration-standard) var(--ease-out-expo);
}

.card-reveal:hover::after {
  transform: translateY(0);
}
```

---

## View Transitions

Modern page transitions using the View Transitions API.

```css
/* Define transition names for morphing elements */
.page-title {
  view-transition-name: page-title;
}

.hero-image {
  view-transition-name: hero-image;
}

/* Customize transition animations */
::view-transition-old(page-title),
::view-transition-new(page-title) {
  animation-duration: var(--duration-deliberate);
  animation-timing-function: var(--ease-out-expo);
}

/* Reduce motion fallback */
@media (prefers-reduced-motion: reduce) {
  ::view-transition-old(*),
  ::view-transition-new(*) {
    animation: none;
  }
}
```

### JavaScript trigger

```javascript
async function navigateTo(url) {
  if (!document.startViewTransition) {
    // Fallback for browsers without support
    window.location.href = url;
    return;
  }

  document.startViewTransition(async () => {
    const response = await fetch(url);
    const html = await response.text();
    document.body.innerHTML = new DOMParser()
      .parseFromString(html, 'text/html')
      .body.innerHTML;
  });
}
```

---

## Scroll Animations

Use `animation-timeline: scroll()` for performant scroll-driven animations.

### Fade in on scroll

```css
@keyframes fade-in {
  from { opacity: 0; transform: translateY(2rem); }
  to { opacity: 1; transform: translateY(0); }
}

.scroll-reveal {
  animation: fade-in linear both;
  animation-timeline: view();
  animation-range: entry 0% entry 100%;
}
```

### Progress indicator

```css
.progress-bar {
  transform-origin: left;
  animation: grow-x linear;
  animation-timeline: scroll();
}

@keyframes grow-x {
  from { transform: scaleX(0); }
  to { transform: scaleX(1); }
}
```

### Intersection Observer fallback

```javascript
function observeScrollReveal() {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('revealed');
          observer.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.1 }
  );

  document.querySelectorAll('.scroll-reveal').forEach(el => {
    observer.observe(el);
  });
}

// CSS companion
.scroll-reveal {
  opacity: 0;
  transform: translateY(2rem);
  transition:
    opacity var(--duration-deliberate) var(--ease-out-expo),
    transform var(--duration-deliberate) var(--ease-out-expo);
}

.scroll-reveal.revealed {
  opacity: 1;
  transform: translateY(0);
}
```

---

## Reduced Motion

Always respect user preferences. Essential motion only.

### CSS approach

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

### JavaScript detection

```javascript
const prefersReducedMotion = window.matchMedia(
  '(prefers-reduced-motion: reduce)'
).matches;

function animate(element, keyframes, options) {
  if (prefersReducedMotion) {
    // Apply final state immediately
    const finalFrame = keyframes[keyframes.length - 1];
    Object.assign(element.style, finalFrame);
    return;
  }

  element.animate(keyframes, options);
}
```

### Component pattern

```css
.animated-component {
  /* Default: instant state change */
  transition-duration: 0ms;
}

@media (prefers-reduced-motion: no-preference) {
  .animated-component {
    /* Motion enabled: add transitions */
    transition-duration: var(--duration-standard);
    transition-timing-function: var(--ease-out-expo);
  }
}
```

---

## Anti-Patterns

```yaml
motion_violations:
  - duration > 600ms without explicit justification
  - more than 3 elements animating simultaneously
  - animation without user trigger
  - animation that repeats indefinitely
  - animation that delays content visibility > 400ms
  - parallax or scroll-jacking effects
  - loading spinners visible for < 200ms (use skeleton instead)
  - transform + layout properties in same transition (causes reflow)
```

---

## Performance Checklist

```yaml
performance:
  - [ ] Animations use only transform and opacity
  - [ ] will-change applied judiciously (not blanket)
  - [ ] No layout shift during animation
  - [ ] GPU-accelerated (transform: translateZ(0) if needed)
  - [ ] prefers-reduced-motion respected
  - [ ] Animations complete, never interrupt on state change
```
