# Page Templates

Reference layouts for common website page types. Each template defines the section order, content structure, and design patterns that convert.

---

## Homepage / Landing Page

The most critical page. Must communicate value in **under 5 seconds**.

### Section Order

```
1. Navigation (sticky)
2. Hero Section
3. Social Proof Bar (logos / trust badges)
4. Features / Services (3–4 cards)
5. How It Works (3 steps)
6. Testimonials / Case Studies
7. Pricing or CTA Section
8. FAQ (collapsible)
9. Final CTA (repeat of hero CTA)
10. Footer
```

### Hero Section Blueprint

The hero is the single most important section. Get this right.

```html
<section class="hero">
  <!-- Left column (60%) -->
  <div class="hero-content">
    <span class="hero-badge">🏷️ Free shipping on orders over €50</span>
    <h1 class="hero-title">
      Bold headline that states<br>
      <span class="text-gradient">the core value proposition</span>
    </h1>
    <p class="hero-subtitle">
      One or two sentences max. Explain what you do, who it's for,
      and why it matters. Keep it under 25 words.
    </p>
    <div class="hero-actions">
      <a href="#" class="btn btn-primary btn-lg">Primary CTA →</a>
      <a href="#" class="btn btn-secondary btn-lg">Secondary Action</a>
    </div>
    <div class="hero-proof">
      <div class="avatar-stack"><!-- 3-4 small avatars --></div>
      <span>Trusted by 2,000+ customers</span>
    </div>
  </div>

  <!-- Right column (40%) -->
  <div class="hero-visual">
    <!-- Hero image, illustration, or product shot -->
  </div>
</section>
```

### Hero Rules

| Rule | Why |
|------|-----|
| **One H1 only** | SEO + clarity |
| **Headline ≤ 10 words** | Scannable in 2 seconds |
| **Subtitle ≤ 25 words** | Supports headline, doesn't compete |
| **Max 2 CTAs** | Too many choices = no choice |
| **Primary CTA = contrasting color** | Must be the most visible element |
| **Include social proof** | Logos, avatars, "X customers" — builds trust above fold |
| **Hero image ≠ generic stock** | Use product shots, illustrations, or generated images |

---

## Features / Services Section

### 3-Column Card Grid

```html
<section class="features">
  <div class="section-header">
    <span class="section-label">What We Offer</span>
    <h2>Section Title Goes Here</h2>
    <p>Brief supporting text — one sentence max.</p>
  </div>

  <div class="features-grid">
    <!-- Repeat 3–6 cards -->
    <div class="feature-card">
      <div class="feature-icon"><!-- SVG icon in colored circle --></div>
      <h3>Feature Name</h3>
      <p>2–3 lines of description. Focus on benefits, not features.</p>
    </div>
  </div>
</section>
```

### Layout Variations

| Layout | Best For |
|--------|----------|
| **3-column cards** | Services overview, feature highlights |
| **2-column: image + text** | Detailed feature explanations (alternate sides) |
| **Icon + text rows** | Long feature lists, comparison points |
| **Large image + text overlay** | Visual products, portfolio pieces |
| **Bento grid** | Modern, varied content blocks (images + stats + text) |

---

## How It Works Section

### 3-Step Process

```html
<section class="how-it-works">
  <div class="section-header">
    <span class="section-label">How It Works</span>
    <h2>Get Started in 3 Simple Steps</h2>
  </div>

  <div class="steps">
    <div class="step">
      <div class="step-number">01</div>
      <h3>Step Title</h3>
      <p>Brief description of what happens in this step.</p>
    </div>
    <!-- Steps connected by lines or arrows -->
  </div>
</section>
```

### Design Tips

- Number steps prominently (large, bold numbers or circled digits)
- Connect steps visually (lines, arrows, or a progress track)
- Keep each step to one sentence
- Optional: include a small illustration per step

---

## Testimonials Section

### Card Layout

```html
<section class="testimonials">
  <div class="section-header">
    <h2>What Our Customers Say</h2>
  </div>

  <div class="testimonial-grid">
    <div class="testimonial-card">
      <div class="stars">★★★★★</div>
      <blockquote>
        "Quote from customer. Keep it to 2–3 sentences.
        Focus on outcomes and emotions."
      </blockquote>
      <div class="testimonial-author">
        <img src="avatar.jpg" alt="Name" class="avatar">
        <div>
          <strong>Customer Name</strong>
          <span>Role / Company</span>
        </div>
      </div>
    </div>
  </div>
</section>
```

### Social Proof Hierarchy (strongest → weakest)

1. **Video testimonials** — highest trust
2. **Photo + name + title + company** — verifiable
3. **Photo + name** — personal
4. **Text + name** — basic
5. **Star rating only** — generic

---

## Pricing Section

### 3-Tier Layout

```html
<section class="pricing">
  <div class="section-header">
    <h2>Simple, Transparent Pricing</h2>
    <p>No hidden fees. Cancel anytime.</p>
  </div>

  <div class="pricing-grid">
    <!-- Basic -->
    <div class="pricing-card">
      <h3>Starter</h3>
      <div class="price">
        <span class="currency">€</span>
        <span class="amount">19</span>
        <span class="period">/month</span>
      </div>
      <ul class="features-list">
        <li>✓ Feature one</li>
        <li>✓ Feature two</li>
        <li class="disabled">✗ Premium feature</li>
      </ul>
      <a href="#" class="btn btn-secondary">Get Started</a>
    </div>

    <!-- Popular (highlighted) -->
    <div class="pricing-card popular">
      <span class="badge">Most Popular</span>
      <!-- Same structure, highlighted styling -->
    </div>

    <!-- Enterprise -->
    <div class="pricing-card">
      <!-- Same structure -->
    </div>
  </div>
</section>
```

### Pricing Rules

- **Highlight the recommended plan** — border, shadow, scale, or badge
- **Anchor with the highest price** — put expensive on right so mid-tier feels reasonable
- **List features with checkmarks** — dim unavailable features, don't hide them
- **"Most Popular" badge** — social proof that nudges the decision

---

## FAQ Section

### Collapsible Accordion

```html
<section class="faq">
  <div class="section-header">
    <h2>Frequently Asked Questions</h2>
  </div>

  <div class="faq-list">
    <details class="faq-item">
      <summary>
        <span>Question goes here?</span>
        <span class="faq-icon">+</span>
      </summary>
      <div class="faq-answer">
        <p>Answer text. Keep it concise — 2-3 sentences.</p>
      </div>
    </details>
  </div>
</section>
```

### FAQ Tips

- 5–8 questions max (more = use a separate FAQ page)
- Answer the real objections (price, quality, shipping, support)
- Use `<details>` for native accordion behavior — no JS needed
- Bold the question, regular weight for answers

---

## Footer

### Full Footer Layout

```html
<footer class="footer">
  <div class="footer-main">
    <!-- Column 1: Brand -->
    <div class="footer-brand">
      <img src="logo.svg" alt="Brand" class="footer-logo">
      <p>Brief tagline or description. One sentence.</p>
      <div class="footer-social">
        <!-- Social media icon links -->
      </div>
    </div>

    <!-- Columns 2-4: Link groups -->
    <div class="footer-links">
      <h4>Company</h4>
      <ul>
        <li><a href="#">About</a></li>
        <li><a href="#">Careers</a></li>
        <li><a href="#">Blog</a></li>
      </ul>
    </div>

    <div class="footer-links">
      <h4>Support</h4>
      <ul>
        <li><a href="#">Help Center</a></li>
        <li><a href="#">Contact</a></li>
        <li><a href="#">FAQ</a></li>
      </ul>
    </div>

    <div class="footer-links">
      <h4>Legal</h4>
      <ul>
        <li><a href="#">Privacy Policy</a></li>
        <li><a href="#">Terms of Service</a></li>
        <li><a href="#">Cookie Policy</a></li>
      </ul>
    </div>
  </div>

  <!-- Footer bottom -->
  <div class="footer-bottom">
    <p>© 2026 Brand Name. All rights reserved.</p>
  </div>
</footer>
```

---

## Contact Page

```
1. Navigation
2. Hero: "Get in Touch" + subtitle
3. Two-column layout:
   - Left: Contact form (name, email, phone, message, submit)
   - Right: Contact info (address, phone, email, hours, map embed)
4. Optional: FAQ section (reduce support load)
5. Footer
```

### Contact Form Rules

- Label every input (no placeholder-only labels)
- Mark required fields with `*`
- Show validation errors inline, next to the field
- Confirm submission clearly (success message or redirect)
- Include non-form contact methods (phone, email) for those who prefer them

---

## About Page

```
1. Navigation
2. Hero: Company name + mission statement
3. Story section: How/why the company was founded
4. Team section: Photo + name + role grid (if applicable)
5. Values/principles: 3–4 core values with icons
6. CTA: "Join us" or "Work with us"
7. Footer
```

---

## Section Header Pattern

Every major section should follow this header pattern:

```html
<div class="section-header">
  <span class="section-label">Short Category Label</span>
  <h2>Main Section Title</h2>
  <p class="section-description">
    Supporting text — one or two sentences that provide context.
  </p>
</div>
```

```css
.section-header {
  text-align: center;
  max-width: 640px;
  margin: 0 auto var(--space-12);
}

.section-label {
  display: inline-block;
  font-size: var(--text-xs);
  font-weight: var(--font-semibold);
  letter-spacing: var(--tracking-wider);
  text-transform: uppercase;
  color: var(--color-primary-500);
  margin-bottom: var(--space-3);
}

.section-header h2 {
  font-size: var(--text-4xl);
  font-weight: var(--font-bold);
  letter-spacing: var(--tracking-tight);
  margin-bottom: var(--space-4);
}

.section-description {
  font-size: var(--text-lg);
  color: var(--text-secondary);
  line-height: var(--leading-relaxed);
}
```
