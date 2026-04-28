# Design System Guide

A complete reference for creating design tokens and component patterns. Use this to build a consistent, scalable visual language for any website.

---

## Color System

### The 60-30-10 Rule

| Role | Weight | Usage |
|------|--------|-------|
| **Dominant** | 60% | Backgrounds, large surfaces |
| **Secondary** | 30% | Cards, containers, supporting areas |
| **Accent** | 10% | CTAs, links, highlights, interactive elements |

### Color Palette Structure

Every design needs these color groups defined as CSS custom properties:

```css
:root {
  /* Primary brand color — the signature color */
  --color-primary-50:  #f0f4ff;   /* tint — backgrounds */
  --color-primary-100: #dbe4ff;   /* tint — hover bg */
  --color-primary-200: #bac8ff;   /* tint — borders */
  --color-primary-500: #4c6ef5;   /* base — buttons, links */
  --color-primary-600: #3b5bdb;   /* shade — hover state */
  --color-primary-700: #364fc7;   /* shade — active state */
  --color-primary-900: #1b2a6b;   /* shade — text on light bg */

  /* Secondary color — complementary or analogous */
  --color-secondary-50:  #f3f0ff;
  --color-secondary-500: #7950f2;
  --color-secondary-700: #6741d9;

  /* Accent color — high contrast pop */
  --color-accent-400: #ffd43b;
  --color-accent-500: #fab005;
  --color-accent-600: #f59f00;

  /* Neutrals — the backbone */
  --color-neutral-0:   #ffffff;
  --color-neutral-50:  #f8f9fa;
  --color-neutral-100: #f1f3f5;
  --color-neutral-200: #e9ecef;
  --color-neutral-300: #dee2e6;
  --color-neutral-400: #ced4da;
  --color-neutral-500: #adb5bd;
  --color-neutral-600: #868e96;
  --color-neutral-700: #495057;
  --color-neutral-800: #343a40;
  --color-neutral-900: #212529;

  /* Semantic colors */
  --color-success: #40c057;
  --color-warning: #fd7e14;
  --color-error:   #fa5252;
  --color-info:    #339af0;
}
```

### Dark Mode Strategy

```css
[data-theme="dark"] {
  --bg-primary:    var(--color-neutral-900);
  --bg-secondary:  var(--color-neutral-800);
  --bg-surface:    var(--color-neutral-700);
  --text-primary:  var(--color-neutral-50);
  --text-secondary: var(--color-neutral-400);
  --text-muted:    var(--color-neutral-500);
  --border-color:  var(--color-neutral-600);
}

[data-theme="light"] {
  --bg-primary:    var(--color-neutral-0);
  --bg-secondary:  var(--color-neutral-50);
  --bg-surface:    var(--color-neutral-100);
  --text-primary:  var(--color-neutral-900);
  --text-secondary: var(--color-neutral-700);
  --text-muted:    var(--color-neutral-500);
  --border-color:  var(--color-neutral-200);
}
```

### Curated Palette Ideas

| Theme | Primary | Secondary | Accent | Best For |
|-------|---------|-----------|--------|----------|
| **Midnight Premium** | `#0f172a` (slate 900) | `#1e293b` (slate 800) | `#38bdf8` (sky 400) | SaaS, tech, fintech |
| **Ocean Calm** | `#065f68` (teal 800) | `#e0f2fe` (sky 100) | `#f97316` (orange) | Health, wellness, eco |
| **Warm Minimal** | `#78716c` (stone 500) | `#fafaf9` (stone 50) | `#ea580c` (orange 600) | Portfolio, agency, luxury |
| **Forest Trust** | `#14532d` (green 900) | `#f0fdf4` (green 50) | `#eab308` (yellow 500) | Finance, legal, enviro |
| **Berry Bold** | `#581c87` (purple 900) | `#faf5ff` (purple 50) | `#ec4899` (pink 500) | Creative, fashion, events |
| **Coral Energy** | `#f43f5e` (rose 500) | `#fff1f2` (rose 50) | `#0ea5e9` (sky 500) | Food, fitness, startup |
| **Charcoal Craft** | `#1c1917` (stone 950) | `#f5f5f4` (stone 100) | `#d97706` (amber 600) | Print, craft, manufacturing |

---

## Typography

### Recommended Font Pairings (Google Fonts)

| Heading Font | Body Font | Vibe |
|-------------|-----------|------|
| **Inter** | Inter | Clean, versatile, professional |
| **Plus Jakarta Sans** | Inter | Modern, friendly, SaaS |
| **Outfit** | DM Sans | Bold, contemporary, startup |
| **Playfair Display** | Source Sans 3 | Elegant, editorial, luxury |
| **Space Grotesk** | Work Sans | Techy, geometric, modern |
| **Sora** | Nunito Sans | Rounded, approachable, soft |
| **Bricolage Grotesque** | Inter | Distinctive, editorial, agency |
| **Cabinet Grotesk** | Satoshi | Premium, minimal, design-forward |

### Type Scale (1.25 ratio — Major Third)

```css
:root {
  /* Font families */
  --font-heading: 'Plus Jakarta Sans', sans-serif;
  --font-body:    'Inter', sans-serif;
  --font-mono:    'JetBrains Mono', monospace;

  /* Type scale */
  --text-xs:    0.75rem;    /* 12px — captions, labels */
  --text-sm:    0.875rem;   /* 14px — small text, meta */
  --text-base:  1rem;       /* 16px — body text */
  --text-lg:    1.125rem;   /* 18px — lead paragraphs */
  --text-xl:    1.25rem;    /* 20px — card titles */
  --text-2xl:   1.5rem;     /* 24px — section subtitles */
  --text-3xl:   1.875rem;   /* 30px — section titles */
  --text-4xl:   2.25rem;    /* 36px — page headings */
  --text-5xl:   3rem;       /* 48px — hero headings */
  --text-6xl:   3.75rem;    /* 60px — display headings */
  --text-7xl:   4.5rem;     /* 72px — oversized display */

  /* Font weights */
  --font-light:     300;
  --font-regular:   400;
  --font-medium:    500;
  --font-semibold:  600;
  --font-bold:      700;
  --font-extrabold: 800;

  /* Line heights */
  --leading-tight:  1.15;   /* headings */
  --leading-snug:   1.3;    /* subheadings */
  --leading-normal: 1.6;    /* body text */
  --leading-relaxed: 1.8;   /* long-form reading */

  /* Letter spacing */
  --tracking-tight:  -0.02em;  /* large headings */
  --tracking-normal:  0;       /* body */
  --tracking-wide:    0.05em;  /* labels, buttons */
  --tracking-wider:   0.1em;   /* all-caps text */
}
```

### Typography Rules

1. **Max 2 font families** — one for headings, one for body
2. **16px minimum body text** — never go smaller on mobile
3. **Headings: bold/extrabold + tight tracking** — creates visual weight
4. **Body: regular weight + relaxed leading** — maximizes readability
5. **Line length: 45–75 characters** — use `max-width` on text containers
6. **All-caps sparingly** — only for labels, nav items, small badges

---

## Spacing System

### 4px Base Grid

```css
:root {
  --space-0:   0;
  --space-1:   0.25rem;   /*  4px */
  --space-2:   0.5rem;    /*  8px */
  --space-3:   0.75rem;   /* 12px */
  --space-4:   1rem;      /* 16px */
  --space-5:   1.25rem;   /* 20px */
  --space-6:   1.5rem;    /* 24px */
  --space-8:   2rem;      /* 32px */
  --space-10:  2.5rem;    /* 40px */
  --space-12:  3rem;      /* 48px */
  --space-16:  4rem;      /* 64px */
  --space-20:  5rem;      /* 80px */
  --space-24:  6rem;      /* 96px */
  --space-32:  8rem;      /* 128px */
}
```

### Spacing Guidelines

| Context | Spacing |
|---------|---------|
| Between sections | `--space-16` to `--space-24` (64–96px) |
| Between content blocks | `--space-8` to `--space-12` (32–48px) |
| Between heading and body | `--space-4` to `--space-6` (16–24px) |
| Between list items | `--space-3` to `--space-4` (12–16px) |
| Inside cards / containers | `--space-6` to `--space-8` (24–32px) |
| Button padding | `--space-3` x `--space-6` (12px 24px) |
| Input padding | `--space-3` x `--space-4` (12px 16px) |
| Page horizontal padding | `--space-4` mobile, `--space-8` desktop |

---

## Shadows & Elevation

```css
:root {
  --shadow-xs:  0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-sm:  0 1px 3px rgba(0, 0, 0, 0.1), 0 1px 2px rgba(0, 0, 0, 0.06);
  --shadow-md:  0 4px 6px rgba(0, 0, 0, 0.1), 0 2px 4px rgba(0, 0, 0, 0.06);
  --shadow-lg:  0 10px 15px rgba(0, 0, 0, 0.1), 0 4px 6px rgba(0, 0, 0, 0.05);
  --shadow-xl:  0 20px 25px rgba(0, 0, 0, 0.1), 0 8px 10px rgba(0, 0, 0, 0.04);
  --shadow-2xl: 0 25px 50px rgba(0, 0, 0, 0.25);

  /* Colored shadows for brand elements */
  --shadow-primary: 0 4px 14px rgba(76, 110, 245, 0.4);
  --shadow-glow:    0 0 20px rgba(76, 110, 245, 0.15);
}
```

---

## Border Radius

```css
:root {
  --radius-none: 0;
  --radius-sm:   0.25rem;   /*  4px — subtle rounding */
  --radius-md:   0.5rem;    /*  8px — buttons, inputs */
  --radius-lg:   0.75rem;   /* 12px — cards */
  --radius-xl:   1rem;      /* 16px — modals, panels */
  --radius-2xl:  1.5rem;    /* 24px — large containers */
  --radius-full: 9999px;    /* pills, avatars */
}
```

---

## Component Patterns

### Buttons

```css
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  padding: var(--space-3) var(--space-6);
  font-family: var(--font-body);
  font-size: var(--text-sm);
  font-weight: var(--font-semibold);
  letter-spacing: var(--tracking-wide);
  line-height: 1;
  border: none;
  border-radius: var(--radius-md);
  cursor: pointer;
  transition: all 0.2s ease;
  text-decoration: none;
}

.btn-primary {
  background: var(--color-primary-500);
  color: white;
  box-shadow: var(--shadow-primary);
}
.btn-primary:hover {
  background: var(--color-primary-600);
  transform: translateY(-1px);
  box-shadow: var(--shadow-lg);
}

.btn-secondary {
  background: transparent;
  color: var(--color-primary-500);
  border: 1.5px solid var(--color-primary-500);
}
.btn-secondary:hover {
  background: var(--color-primary-50);
}

.btn-ghost {
  background: transparent;
  color: var(--text-primary);
}
.btn-ghost:hover {
  background: var(--bg-secondary);
}
```

### Cards

```css
.card {
  background: var(--bg-primary);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  transition: all 0.3s ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
  border-color: var(--color-primary-200);
}

.card-image {
  width: 100%;
  aspect-ratio: 16/9;
  object-fit: cover;
  border-radius: var(--radius-md);
  margin-bottom: var(--space-4);
}

.card-title {
  font-size: var(--text-xl);
  font-weight: var(--font-semibold);
  margin-bottom: var(--space-2);
}

.card-body {
  font-size: var(--text-sm);
  color: var(--text-secondary);
  line-height: var(--leading-normal);
}
```

### Navigation

```css
.nav {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--space-4) var(--space-8);
  backdrop-filter: blur(12px);
  background: rgba(255, 255, 255, 0.8);
  border-bottom: 1px solid var(--border-color);
  transition: all 0.3s ease;
}

[data-theme="dark"] .nav {
  background: rgba(15, 23, 42, 0.85);
}

.nav-links {
  display: flex;
  gap: var(--space-8);
  list-style: none;
}

.nav-link {
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  color: var(--text-secondary);
  text-decoration: none;
  transition: color 0.2s;
  position: relative;
}

.nav-link:hover,
.nav-link.active {
  color: var(--color-primary-500);
}

/* Animated underline on hover */
.nav-link::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--color-primary-500);
  transition: width 0.3s ease;
}
.nav-link:hover::after,
.nav-link.active::after {
  width: 100%;
}
```

### Inputs

```css
.input {
  width: 100%;
  padding: var(--space-3) var(--space-4);
  font-family: var(--font-body);
  font-size: var(--text-base);
  color: var(--text-primary);
  background: var(--bg-primary);
  border: 1.5px solid var(--border-color);
  border-radius: var(--radius-md);
  transition: all 0.2s ease;
  outline: none;
}

.input:focus {
  border-color: var(--color-primary-500);
  box-shadow: 0 0 0 3px var(--color-primary-50);
}

.input::placeholder {
  color: var(--text-muted);
}
```

---

## Animation Tokens

```css
:root {
  /* Durations */
  --duration-fast:   150ms;
  --duration-base:   200ms;
  --duration-slow:   300ms;
  --duration-slower: 500ms;

  /* Easings */
  --ease-default: cubic-bezier(0.4, 0, 0.2, 1);
  --ease-in:      cubic-bezier(0.4, 0, 1, 1);
  --ease-out:     cubic-bezier(0, 0, 0.2, 1);
  --ease-spring:  cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

/* Scroll-triggered fade-in */
.fade-in {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity var(--duration-slow) var(--ease-out),
              transform var(--duration-slow) var(--ease-out);
}
.fade-in.visible {
  opacity: 1;
  transform: translateY(0);
}
```

### Animation Rules

1. **Max 0.5s duration** for UI transitions — longer feels sluggish
2. **Use `ease-out`** for entering elements (decelerate into view)
3. **Use `ease-in`** for exiting elements (accelerate out of view)
4. **Stagger children** by 50–100ms for lists and grids
5. **`prefers-reduced-motion`** — always provide a fallback:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```
