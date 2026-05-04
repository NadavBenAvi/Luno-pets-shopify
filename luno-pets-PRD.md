# Luno Pets — Product Requirements Document (PRD)
## Shopify Store Build via Claude Code + Dawn Theme

---

## 1. Project Overview

**Brand:** Luno Pets (לונו פטס)
**Target Market:** Israel — Hebrew-speaking dog owners, specifically owners of senior/older dogs
**Platform:** Shopify (Dawn theme fork, customized via Claude Code)
**Store Language:** Hebrew UI
**Positioning:** Premium, calming, natural wellness products for senior dogs

---

## 2. Design System

### Color Palette
| Token | Hex | Usage |
|---|---|---|
| `--color-bg-primary` | `#FAF7F2` | Main page background (warm cream) |
| `--color-bg-secondary` | `#F0EBE3` | Alternating section background (warm sand) |
| `--color-text-primary` | `#1C1C1A` | All body text (soft charcoal) |
| `--color-accent` | `#C4956A` | CTA buttons, highlights (warm caramel) |
| `--color-accent-dark` | `#8B7355` | Hover states, secondary accent (muted brown) |
| `--color-white` | `#FFFFFF` | Cards, overlays |

### Typography
- **Primary font:** Inter or Plus Jakarta Sans (clean, modern)
- **Hebrew support:** Required — use a font that supports Hebrew characters well
- **Heading style:** Medium weight, generous letter-spacing, not bold/aggressive
- **Body:** 16px base, relaxed line-height (1.7)

### Design Principles
- **No bright or screaming colors anywhere** — desaturated and sophisticated throughout
- **Warm neutrals only** — every section feels calm and trustworthy
- **Premium but approachable** — like a boutique, not a marketplace
- **Generous whitespace** — sections breathe, never cluttered

---

## 3. Page Structure & Sections

### Homepage Layout (scroll rhythm — Furrytail-inspired)

**Section 1 — Hero**
- Full-width image: senior dog, warm lifestyle photography
- Large headline (Hebrew): e.g., "כי הם מגיעים את הטוב ביותר"
- Subheadline: brand promise in 1 line
- Single CTA button → Shop Now
- Background: `--color-bg-primary`

**Section 2 — Trust Bar**
- 4 icons + short labels (horizontal strip)
- Examples: ✓ משלוח חינם מ-399 ₪ | ✓ עד 14 יום החזרה | ✓ מוצרים טבעיים | ✓ שירות לקוחות אנושי
- Background: `--color-accent` (caramel strip, white text)

**Section 3 — Featured Products (3 cards)**
- Section title: "המוצרים שלנו"
- 3 product cards in a row
- Clean card design: image → product name → price → quick add button
- Background: `--color-bg-secondary`

**Section 4 — Brand Story / Why Luno**
- Split layout: left = strong lifestyle image, right = text
- Headline + 3–4 short bullet points about the brand's mission
- CTA: "קראו עלינו"
- Background: `--color-bg-primary`

**Section 5 — Product Collection (3 more cards)**
- Section title: "הקולקציה שלנו"
- Same card style as Section 3
- Background: `--color-bg-secondary`

**Section 6 — Social Proof / Reviews**
- 3 review cards in a row (star rating + quote + customer name)
- Real UGC aesthetic — keep it simple and human
- Background: `--color-bg-primary`

**Section 7 — UGC Instagram Grid**
- 6-image grid: "הכלבים שלכם עם המוצרים שלנו"
- Square images, tight grid, no captions
- Background: `--color-bg-secondary`

**Section 8 — Email Capture**
- Simple centered section: headline + email input + CTA button
- Offer: "10% הנחה על הרכישה הראשונה"
- Background: `--color-accent` (caramel, white text)

**Footer**
- Logo + short brand tagline
- Links: אודות | משלוחים והחזרות | צור קשר | תנאי שימוש
- WhatsApp icon link
- Social: Instagram icon
- Copyright line

---

## 4. Component Specs

### Product Cards
- Image ratio: 1:1 square
- Hover: slight scale (1.02) on image
- "NEW" / "SALE" badge: top-left, small, rounded
- Price: bold, charcoal
- Quick Add button: appears on hover, caramel background

### CTA Buttons
- Primary: `background: #C4956A`, white text, border-radius: 4px, no shadow
- Hover: `background: #8B7355`
- All-caps or sentence case — NOT all-caps (too aggressive)
- Padding: 14px 28px

### Navigation (Header)
- Sticky on scroll
- Logo left, nav center, cart + search right
- Clean single-line nav, no mega-menus yet
- Mobile: hamburger menu

---

## 5. Mobile Requirements
- All sections must be fully responsive
- Hero image crops gracefully on mobile
- Product grid: 2 columns on mobile (not 1, not 3)
- Trust bar: scrollable horizontally on mobile
- Font sizes scale down proportionally

---

## 6. Pages Required (Phase 1)

| Page | Notes |
|---|---|
| Homepage | Full design as above |
| Collection page | Grid layout, filter by category |
| Product page | Images + description + add to cart + reviews |
| About page | Brand story, team photo if available |
| Contact page | Simple form + WhatsApp link |
| Shipping & Returns | Simple policy page |

---

## 7. Conversion Features (Phase 1)
- Sticky Add to Cart on product page (mobile)
- Free shipping threshold displayed in cart
- Trust badges on product page (natural, returns, shipping)
- Review section on product page
- Upsell / "You might also like" on product page

---

## 8. Out of Scope (Phase 1)
- Subscriptions
- Loyalty program
- Blog / content section
- Quiz / product finder
- Multi-language (Hebrew only for now)
