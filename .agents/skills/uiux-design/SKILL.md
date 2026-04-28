---
name: uiux-design
description: "Use this skill any time a website UI/UX task is involved — redesigning pages, auditing usability, building landing pages, creating mockups, styling components, or evaluating visual design. Trigger on: 'redesign', 'UI', 'UX', 'layout', 'mockup', 'wireframe', 'homepage', 'landing page', 'hero section', 'navigation', 'footer', 'responsive', 'mobile-first', 'design system', 'color palette', 'typography', 'spacing', 'visual hierarchy', 'conversion', 'CTA', 'above the fold', 'user flow', 'accessibility', 'WCAG', 'dark mode', 'light mode', 'theme', or any reference to website visual quality, page structure, or front-end styling."
---

# UI/UX Design Skill

## Quick Reference

| Task | Guide |
|------|-------|
| Full website redesign | Read [redesign-workflow.md](redesign-workflow.md) |
| Design system & tokens | Read [design-system.md](design-system.md) |
| UX audit / evaluation | Read [audit-checklist.md](audit-checklist.md) |
| Page layout patterns | Read [page-templates.md](page-templates.md) |

---

## Core Design Philosophy

Every design decision must serve three masters:

1. **Conversion** — Guide users toward action (purchase, signup, contact)
2. **Clarity** — Information hierarchy so obvious it feels effortless
3. **Craft** — Premium feel that builds trust and brand equity

### The Premium Standard

- **Never ship generic**. Default Bootstrap/template look is a failure state.
- **Dark modes feel expensive**. Use them for hero sections and key landing areas.
- **Whitespace is a luxury signal**. Cramped layouts feel cheap.
- **Motion creates life**. Subtle animations (0.2–0.4s ease) on scroll, hover, and load.
- **Typography is 90% of design**. Get the font pairing and scale right before anything else.

---

## Redesign Workflow (Summary)

Full details in [redesign-workflow.md](redesign-workflow.md).

```
1. DISCOVER  → Screenshot existing site, extract brand, identify goals
2. AUDIT     → Score usability heuristics, find pain points
3. PLAN      → Information architecture, content hierarchy, wireframes
4. DESIGN    → High-fi mockups with generate_image, define design tokens
5. BUILD     → HTML/CSS/JS implementation, responsive breakpoints
6. QA        → Browser screenshots → inspect → fix → re-verify loop
```

---

## Brand Extraction

Before redesigning, **always capture the existing brand**:

1. **Screenshot every page** of the current site using browser subagent
2. **Extract colors** — use browser dev tools or screenshot analysis to pull:
   - Primary, secondary, and accent colors (hex values)
   - Background colors (light/dark)
   - Text colors and link colors
3. **Extract typography** — identify:
   - Font families (headings vs body)
   - Font sizes and weights used
   - Line heights and letter spacing
4. **Capture assets** — download logo, icons, images, and any brand imagery
5. **Document tone** — formal vs casual, minimal vs decorative, tech vs organic

### Brand Assessment Questions

Before starting design work, get answers to:
- What is the business goal of the redesign? (more leads, better UX, modernize?)
- Who is the target audience? (age, tech-savviness, industry)
- Are there competitor sites to reference or surpass?
- Are there brand guidelines to follow or are we free to evolve?
- What pages are highest priority?

---

## Design Implementation Rules

### CSS Architecture

```
/* Token layer — design system variables */
:root { ... }

/* Reset layer — normalize browser defaults */
*, *::before, *::after { ... }

/* Base layer — typography, body, links */
body, h1-h6, a, p { ... }

/* Component layer — buttons, cards, nav, hero */
.btn, .card, .nav, .hero { ... }

/* Layout layer — grid, flexbox, containers */
.container, .grid, .flex { ... }

/* Utility layer — one-off overrides */
.text-center, .mt-2, .hidden { ... }
```

### Responsive Breakpoints

| Breakpoint | Target | CSS |
|-----------|--------|-----|
| Default | Mobile (320px+) | Base styles — no media query |
| `sm` | Large phone (480px+) | `@media (min-width: 480px)` |
| `md` | Tablet (768px+) | `@media (min-width: 768px)` |
| `lg` | Desktop (1024px+) | `@media (min-width: 1024px)` |
| `xl` | Wide (1280px+) | `@media (min-width: 1280px)` |

**Mobile-first always.** Write base styles for mobile, layer up with `min-width` queries.

### Performance Targets

- First Contentful Paint: < 1.5s
- Largest Contentful Paint: < 2.5s
- Cumulative Layout Shift: < 0.1
- Total page weight: < 2MB (images compressed, lazy-loaded)

---

## Visual QA Process

**Assume there are problems. Your job is to find them.**

### Browser QA Steps

1. **Capture screenshots** at 3 breakpoints: 375px (mobile), 768px (tablet), 1440px (desktop)
2. **Use browser subagent** to inspect each page:

```
Look at this page screenshot and find ALL visual issues:

- Overlapping or clipped text
- Inconsistent spacing between sections
- Images not properly sized or cropped
- Buttons too small for touch (< 44px)
- Text contrast below WCAG AA (4.5:1 for body, 3:1 for large text)
- Broken alignment between columns or grid items
- Orphaned headings (heading at bottom of visible area, content below fold)
- Missing hover/focus states on interactive elements
- Layout breaks at specific widths
- Font sizes too small on mobile (< 16px body)

Report ALL issues, even minor ones.
```

3. **Fix and re-verify** — one fix often creates another problem
4. **Repeat** until a full pass reveals no new issues

### Cross-Browser Checklist

- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Mobile Safari (iOS)
- [ ] Chrome Android

---

## Common Mistakes to Avoid

| ❌ Don't | ✅ Do |
|----------|-------|
| Use generic colors (pure red, blue, green) | Use curated HSL palettes with purpose |
| Default browser fonts | Google Fonts — Inter, Outfit, Plus Jakarta Sans |
| Same-size everything | Clear size hierarchy (3:1 ratio heading to body) |
| Center-align body text | Left-align body, center only headings/CTAs |
| Skip mobile testing | Design mobile-first, test at every breakpoint |
| Use placeholder images | Generate real images with `generate_image` tool |
| Thin 1px borders everywhere | Use shadows, background tints, or whitespace to separate |
| Overuse animations | Subtle transitions (0.2–0.4s) on meaningful interactions only |
| Ignore loading states | Design skeleton screens, spinners, empty states |
| Fixed pixel widths | Fluid widths with max-width constraints |
| Low contrast text for "subtle" effect | Minimum 4.5:1 contrast ratio, even for secondary text |
| Walls of text | Break into chunks — max 3 lines per paragraph in cards |
