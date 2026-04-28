# UX Audit Checklist

A structured evaluation framework for scoring any website's usability, design quality, and accessibility. Use this before a redesign to identify problems, or after to validate improvements.

---

## How to Score

Rate each item **1–5**:

| Score | Meaning |
|-------|---------|
| 1 | Broken / completely fails |
| 2 | Poor — major issues |
| 3 | Adequate — works but not well |
| 4 | Good — minor issues only |
| 5 | Excellent — best practice |

**Target: 4+ on every item after redesign.**

---

## 1. Usability Heuristics (Nielsen's 10)

### 1.1 Visibility of System Status
- [ ] User always knows where they are (active nav state, breadcrumbs)
- [ ] Loading states are visible (spinners, skeletons, progress bars)
- [ ] Form submissions show confirmation or error feedback
- [ ] Score: __/5

### 1.2 Match Between System and Real World
- [ ] Language uses user's vocabulary, not jargon
- [ ] Icons are universally recognizable
- [ ] Information is in natural, logical order
- [ ] Score: __/5

### 1.3 User Control and Freedom
- [ ] Easy to undo actions (close modals, clear forms, go back)
- [ ] Clear exit points from flows (X buttons, cancel options)
- [ ] Browser back button works as expected
- [ ] Score: __/5

### 1.4 Consistency and Standards
- [ ] Same action looks the same everywhere (button styles, link styles)
- [ ] Layout patterns are consistent across pages
- [ ] Terminology is consistent (don't mix "Sign Up" and "Register")
- [ ] Score: __/5

### 1.5 Error Prevention
- [ ] Forms validate input before submission
- [ ] Destructive actions require confirmation
- [ ] Required fields are clearly marked
- [ ] Score: __/5

### 1.6 Recognition Rather Than Recall
- [ ] Navigation is always visible (not hidden behind toggles on desktop)
- [ ] Form labels are always visible (not placeholder-only)
- [ ] Recently viewed / related items are surfaced
- [ ] Score: __/5

### 1.7 Flexibility and Efficiency
- [ ] CTAs are easy to reach without excessive scrolling
- [ ] Contact info is accessible from every page
- [ ] Search is available (if site has > 20 pages of content)
- [ ] Score: __/5

### 1.8 Aesthetic and Minimalist Design
- [ ] No unnecessary elements — every element serves a purpose
- [ ] Generous whitespace — content breathes
- [ ] Visual hierarchy is clear (you know what to read first)
- [ ] Score: __/5

### 1.9 Help Users Recover from Errors
- [ ] Error messages explain what went wrong (not just "Error")
- [ ] Error messages suggest how to fix the problem
- [ ] 404 page helps users find what they need
- [ ] Score: __/5

### 1.10 Help and Documentation
- [ ] FAQ or help section exists (if needed)
- [ ] Contact method is easily findable
- [ ] Tooltips / contextual help for complex inputs
- [ ] Score: __/5

---

## 2. Visual Design Quality

### 2.1 Color
- [ ] Consistent color palette (max 3–4 colors + neutrals)
- [ ] Sufficient contrast for all text (4.5:1 body, 3:1 large)
- [ ] Color is not the only way to convey meaning (icons, labels too)
- [ ] Accent color draws attention to CTAs
- [ ] Score: __/5

### 2.2 Typography
- [ ] Max 2 font families
- [ ] Clear heading hierarchy (H1 > H2 > H3 visually distinct)
- [ ] Body text ≥ 16px on mobile
- [ ] Line length 45–75 characters
- [ ] Adequate line height (1.5+ for body)
- [ ] Score: __/5

### 2.3 Spacing
- [ ] Consistent spacing between sections
- [ ] Related elements grouped closely (Gestalt proximity)
- [ ] Adequate padding inside containers and cards
- [ ] No cramped areas where elements touch edges
- [ ] Score: __/5

### 2.4 Imagery
- [ ] Images are high quality and relevant
- [ ] Images have proper aspect ratios (not stretched/squished)
- [ ] All images have descriptive alt text
- [ ] Images are optimized (< 200KB each, lazy loaded)
- [ ] Score: __/5

### 2.5 Layout
- [ ] Grid system is consistent and aligned
- [ ] Sections have clear visual boundaries
- [ ] Above-the-fold content communicates value immediately
- [ ] Content flow is logical (top to bottom, left to right)
- [ ] Score: __/5

---

## 3. Responsive Design

### 3.1 Mobile (375px)
- [ ] All content is accessible without horizontal scroll
- [ ] Touch targets ≥ 44px × 44px
- [ ] Text is readable without zooming (≥ 16px)
- [ ] Navigation is usable (hamburger menu works smoothly)
- [ ] Images scale proportionally
- [ ] Score: __/5

### 3.2 Tablet (768px)
- [ ] Layout adapts (not just stretched mobile or squished desktop)
- [ ] Multi-column layouts use appropriate column count
- [ ] Navigation is appropriate for screen size
- [ ] Score: __/5

### 3.3 Desktop (1440px)
- [ ] Content doesn't stretch beyond comfortable reading width
- [ ] Adequate use of horizontal space (multi-column where appropriate)
- [ ] No wasted empty columns on sides
- [ ] Score: __/5

---

## 4. Performance

- [ ] First Contentful Paint < 1.5s
- [ ] Largest Contentful Paint < 2.5s
- [ ] Cumulative Layout Shift < 0.1
- [ ] Total page weight < 2MB
- [ ] Images lazy-loaded below the fold
- [ ] No render-blocking resources (or properly deferred)
- [ ] Score: __/5

---

## 5. Accessibility (WCAG 2.1 AA)

- [ ] All text meets contrast requirements (4.5:1 normal, 3:1 large)
- [ ] All images have alt text
- [ ] Page is navigable by keyboard (Tab, Enter, Escape)
- [ ] Focus indicators are visible on all interactive elements
- [ ] Form inputs have associated labels
- [ ] Page has proper heading hierarchy (H1 → H2 → H3)
- [ ] Skip-to-content link exists
- [ ] ARIA roles are used correctly (if used at all)
- [ ] Score: __/5

---

## 6. SEO Basics

- [ ] Unique `<title>` tag per page (50–60 characters)
- [ ] Meta description per page (120–155 characters)
- [ ] Single `<h1>` per page
- [ ] Semantic HTML structure
- [ ] Open Graph meta tags for social sharing
- [ ] Favicon set
- [ ] Sitemap exists (for larger sites)
- [ ] Score: __/5

---

## Scoring Summary Template

```
AUDIT REPORT: [Site Name]
Date: [Date]
Auditor: AI + [User Name]

USABILITY HEURISTICS
 1. Visibility of system status:    _/5
 2. Match with real world:          _/5
 3. User control & freedom:         _/5
 4. Consistency & standards:        _/5
 5. Error prevention:               _/5
 6. Recognition over recall:        _/5
 7. Flexibility & efficiency:       _/5
 8. Aesthetic & minimal design:     _/5
 9. Error recovery:                 _/5
10. Help & documentation:           _/5

VISUAL DESIGN
11. Color:                          _/5
12. Typography:                     _/5
13. Spacing:                        _/5
14. Imagery:                        _/5
15. Layout:                         _/5

RESPONSIVE
16. Mobile (375px):                 _/5
17. Tablet (768px):                 _/5
18. Desktop (1440px):               _/5

TECHNICAL
19. Performance:                    _/5
20. Accessibility:                  _/5
21. SEO:                            _/5

TOTAL:  _/105
GRADE:  [A/B/C/D/F]

TOP 5 PRIORITY ISSUES:
1.
2.
3.
4.
5.
```

### Grade Scale

| Score | Grade | Assessment |
|-------|-------|------------|
| 90–105 | A | Excellent — minor polish only |
| 75–89 | B | Good — targeted improvements needed |
| 60–74 | C | Adequate — significant redesign areas |
| 45–59 | D | Poor — major overhaul needed |
| < 45 | F | Failing — full redesign required |
