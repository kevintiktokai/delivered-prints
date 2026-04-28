# Redesign Workflow

A structured, repeatable process for taking any existing website from its current state to a premium redesign.

---

## Phase 1: Discovery

**Goal:** Understand what exists and what needs to change.

### 1.1 Capture the Current State

```
Use browser subagent to:
1. Navigate to each page of the existing site
2. Capture full-page screenshots at 1440px width
3. Capture mobile screenshots at 375px width
4. Save all screenshots to the project directory
```

### 1.2 Extract the Brand

| Element | How to Extract |
|---------|---------------|
| **Logo** | Right-click → Save, or screenshot + crop |
| **Colors** | Browser DevTools → Computed Styles → note all hex values |
| **Fonts** | DevTools → Computed → `font-family`, or use [WhatFont](https://chrome.google.com/webstore/detail/whatfont) |
| **Imagery style** | Note photo treatment: full-bleed, rounded, overlays, filters |
| **Tone/voice** | Read headlines and CTAs — formal, playful, technical, warm? |

### 1.3 Define Redesign Goals

Before any design work, answer:

1. **What's broken?** (slow, ugly, confusing, low conversion, outdated)
2. **What's the #1 business outcome?** (more leads, more sales, trust, hires)
3. **Who visits this site?** (demographics, device preferences, tech literacy)
4. **What competitors do well?** (screenshot 2–3 competitor sites for reference)
5. **What must stay?** (logo, brand colors, specific content, domain)

---

## Phase 2: Audit

**Goal:** Score the existing design objectively.

Use the full [audit-checklist.md](audit-checklist.md) to evaluate:

1. Run through all 10 UX heuristics — score each 1–5
2. Check visual hierarchy on every page
3. Test accessibility (contrast, alt text, keyboard nav)
4. Measure performance (LCP, CLS, page weight)
5. Test responsive behavior at 375px, 768px, 1440px

**Deliverable:** A scored audit report with prioritized list of issues.

---

## Phase 3: Information Architecture

**Goal:** Restructure content for clarity and conversion.

### 3.1 Content Inventory

List every piece of content on the current site:
- Pages and their purpose
- Headlines, body copy, CTAs per section
- Images, videos, downloads
- Forms and interactive elements

### 3.2 Navigation Design

```
Primary Nav (5-7 items max):
├── Home
├── Services / Products
├── About
├── Portfolio / Case Studies  (if applicable)
├── Pricing                   (if applicable)
├── Contact
└── CTA Button               (always visible, contrasting color)

Footer Nav:
├── Sitemap links
├── Legal (Privacy, Terms)
├── Social media links
└── Contact info / newsletter signup
```

### 3.3 Content Hierarchy per Page

For each page, define:
1. **H1** — One per page, the primary message
2. **Hero** — What the visitor sees before scrolling
3. **Supporting sections** — Evidence, features, social proof
4. **CTA** — Clear next step, repeated strategically

---

## Phase 4: Design

**Goal:** Create the visual system and page designs.

### 4.1 Design Tokens

Use [design-system.md](design-system.md) to define:
- Color palette (primary, secondary, accent, neutrals, semantic)
- Typography scale (font families, sizes, weights, line heights)
- Spacing scale (4px base grid)
- Border radius, shadows, and elevation
- Component styles (buttons, cards, inputs, etc.)

### 4.2 Mockup Generation

Use `generate_image` to create high-fidelity mockups:

```
Prompt structure:
"Modern, premium website [page type] design for [business type].
[specific layout description].
Color palette: [hex codes].
Typography: [font names].
Style: [design keywords — minimal, bold, glassmorphism, etc.].
No device frames."
```

Generate mockups for:
1. Homepage (desktop + mobile)
2. Key interior pages
3. Component details (nav, footer, cards) if needed

### 4.3 Design Review Loop

1. Generate mockup image
2. Show to user via `notify_user`
3. Collect feedback
4. Iterate: regenerate or refine with adjusted prompts
5. Lock in approved direction before moving to code

---

## Phase 5: Build

**Goal:** Turn approved designs into production code.

### 5.1 File Structure

```
project/
├── index.html              # Homepage
├── css/
│   ├── tokens.css          # Design system variables
│   ├── reset.css           # CSS reset / normalize
│   ├── base.css            # Typography, body, links
│   ├── components.css      # Buttons, cards, nav, etc.
│   ├── layout.css          # Grid, flex, containers
│   └── utilities.css       # Helper classes
├── js/
│   ├── main.js             # Core interactions
│   ├── animations.js       # Scroll/hover/load animations
│   └── navigation.js       # Mobile menu, dropdowns
├── assets/
│   ├── images/             # Optimized images
│   ├── icons/              # SVG icons
│   └── fonts/              # Local font files (if needed)
└── pages/                  # Additional HTML pages
```

### 5.2 Build Order

1. **`tokens.css`** — All CSS custom properties
2. **`reset.css`** — Box-sizing, margin reset, smooth scroll
3. **`base.css`** — Body font, heading scale, link styles
4. **`index.html`** — Structure with semantic HTML
5. **`components.css`** — Buttons, cards, nav as you build sections
6. **`layout.css`** — Container widths, grid systems
7. **`main.js`** — Mobile nav toggle, scroll effects
8. **Polish** — Animations, hover states, focus styles

### 5.3 Implementation Checklist

- [ ] Semantic HTML5 elements (`header`, `nav`, `main`, `section`, `footer`)
- [ ] SEO meta tags (`title`, `description`, `og:*`, favicon)
- [ ] Responsive images (`srcset`, `loading="lazy"`, proper `alt` text)
- [ ] Mobile nav (hamburger menu with smooth toggle)
- [ ] Scroll animations (intersection observer, not scroll event)
- [ ] Focus styles on all interactive elements
- [ ] Unique IDs on all interactive elements (for testing)
- [ ] Dark/light mode toggle (if applicable)
- [ ] Form validation (if forms exist)
- [ ] 404 page

---

## Phase 6: QA

**Goal:** Ship zero defects.

### 6.1 Visual Review

Use browser subagent to capture screenshots at:
- 375px (iPhone SE)
- 768px (iPad)
- 1440px (Desktop)

For each screenshot, check:
- [ ] No overlapping elements
- [ ] Consistent spacing between sections
- [ ] All text readable (contrast + size)
- [ ] Images properly sized, not stretched
- [ ] Touch targets ≥ 44px on mobile
- [ ] No horizontal scroll on any breakpoint

### 6.2 Functional Review

- [ ] All links work (no 404s)
- [ ] Navigation works on mobile (open/close)
- [ ] Forms submit correctly
- [ ] Animations don't cause jank
- [ ] Page loads in < 3s on throttled connection
- [ ] Dark/light mode toggle works (if applicable)

### 6.3 Fix-and-Verify Loop

```
1. Capture screenshots → review
2. List ALL issues found (if zero, look harder)
3. Fix issues in code
4. Re-capture affected areas
5. Verify fixes didn't create new problems
6. Repeat until clean pass
```

**Do not declare success until at least one full fix-and-verify cycle completes.**
