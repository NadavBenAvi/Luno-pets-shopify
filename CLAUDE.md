# CLAUDE.md — Luno Pets Shopify Theme

## Project Overview
This is a Shopify store for **Luno Pets (לונו פטס)** — a premium Hebrew-language pet wellness brand targeting Israeli dog owners, focused on senior dog products.

The theme is a customized fork of **Shopify Dawn** (Online Store 2.0).

---

## Core Rules — Always Follow These

1. **Never edit `config/settings_data.json` directly** — use section schema instead
2. **Never use jQuery** — Dawn does not include it
3. **Always use `{% render %}` not `{% include %}`** — include is deprecated
4. **All user-facing text must be in Hebrew** unless it's a brand/product name
5. **Run `shopify theme check` after every set of changes** and fix all errors before continuing
6. **Never commit directly to main** — use feature branches
7. **Keep `.gitignore`** containing: `config/settings_data.json`, `node_modules/`, `.env`, `.DS_Store`

---

## Design System

### Colors (use CSS variables — never hardcode hex values in Liquid/CSS)
```css
--color-bg-primary: #FAF7F2;      /* warm cream — main background */
--color-bg-secondary: #F0EBE3;    /* warm sand — alternating sections */
--color-text-primary: #1C1C1A;    /* soft charcoal — all body text */
--color-accent: #C4956A;          /* warm caramel — CTAs, highlights */
--color-accent-dark: #8B7355;     /* muted brown — hover states */
--color-white: #FFFFFF;           /* cards, overlays */
```

### Typography
- Primary font: Plus Jakarta Sans (supports Hebrew via system fallback)
- Hebrew system fallback stack: `'Plus Jakarta Sans', 'Heebo', 'Assistant', sans-serif`
- Base body size: 16px, line-height: 1.7
- Headings: medium weight (500–600), generous letter-spacing
- **Never use font-weight 700+ for body text** — keep it elegant

### Spacing
- Section padding: 80px top/bottom on desktop, 48px on mobile
- Container max-width: 1280px
- Card gaps: 24px

---

## Homepage Section Order
1. Hero (full-width image + headline + CTA)
2. Trust Bar (4 icons strip — caramel background)
3. Featured Products (3 cards — sand background)
4. Brand Story (split layout — cream background)
5. Collection Products (3 cards — sand background)
6. Reviews (3 cards — cream background)
7. UGC Grid (6 photos — sand background)
8. Email Capture (caramel background)
9. Footer

**Sections alternate between `--color-bg-primary` and `--color-bg-secondary`**

---

## Component Rules

### Product Cards
- Image ratio: 1:1 (square crop)
- Hover: `transform: scale(1.02)` on image, `transition: 0.3s ease`
- Badge ("חדש", "מבצע"): top-left, small pill shape, rounded-full
- Quick Add button: appears on hover, caramel background, white text

### Buttons (Primary CTA)
```css
background: var(--color-accent);
color: white;
border-radius: 4px;
padding: 14px 28px;
border: none;
transition: background 0.2s ease;
```
Hover: `background: var(--color-accent-dark)`

### Section Headers
- Centered, Hebrew text
- Font size: 32px desktop, 24px mobile
- Margin-bottom: 40px before grid/content

---

## Mobile Rules
- Product grid: **2 columns on mobile** (not 1, not 3)
- Trust bar: horizontal scroll on mobile
- Hero: image crops to center, text overlays with semi-transparent bg
- All tap targets minimum 44px height

---

## Shopify Conventions
- Use `sections/` for all page sections with full schema
- Use `snippets/` for reusable components (card, badge, icon, etc.)
- Use `templates/` JSON templates (OS 2.0 — never .liquid templates)
- Every section must include a `presets` array so it can be added via Theme Editor
- Prefer narrow block types — one thing per block, not mega-blocks with 15 settings

---

## Git Conventions
- Branch prefix: `feature/`, `fix/`, `chore/`
- Commit message format: `Add hero section with mobile responsive layout`
- Never bundle unrelated changes in one commit
- Squash on merge to main

---

## Commands Reference
```bash
# Start local dev server
shopify theme dev --store=YOUR_STORE.myshopify.com

# Push theme (always push unpublished first)
shopify theme push --unpublished

# Run theme check
shopify theme check

# Pull latest from store
shopify theme pull
```

---

## Frontend Design Principles

- **Typography**: Use Plus Jakarta Sans or Heebo — characterful but readable in Hebrew. Pair a slightly heavier display weight for headings with a lighter weight for body.
- **Motion**: Subtle CSS-only animations only. `transform: scale(1.02)` on card hover, `transition: 0.3s ease` on buttons. No heavy JS animations. One staggered reveal on page load for hero text is fine.
- **Spatial Composition**: Generous negative space. Let sections breathe. Never stack elements too tightly — this brand is calm, not busy.
- **Backgrounds**: Warm cream and sand alternating — no gradients, no textures, no noise. Flat warm colors only.
- **Avoid generic AI aesthetics**: No purple gradients, no glassy morphism, no neon accents, no generic "startup" look. This is a premium pet brand — refined and warm.
- **Intentionality over intensity**: Every design decision should feel deliberate. Less is more. Sophistication comes from restraint.

---

## DO NOT
- Do not add jQuery or any heavy JS libraries
- Do not use inline `onclick` attributes — use `addEventListener`
- Do not hardcode Hebrew text in Liquid without a locales key
- Do not create files outside the standard Shopify directory structure
- Do not use `!important` in CSS unless absolutely unavoidable
- Do not make the design loud, busy, or high-contrast — this brand is calm and premium
