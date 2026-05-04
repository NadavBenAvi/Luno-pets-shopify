# Luno Pets — Shopify + Claude Code Setup Guide

---

## Prerequisites (confirm you have these)
- [ ] Shopify account active
- [ ] Claude Code installed (`claude --version` works in terminal)
- [ ] GitHub account + Git installed
- [ ] Node.js 18+ installed (`node --version`)

---

## STEP 1 — Install Shopify CLI

```bash
npm install -g @shopify/cli @shopify/theme
```

Verify:
```bash
shopify version
```

---

## STEP 2 — Fork Dawn Theme on GitHub

1. Go to: **https://github.com/Shopify/dawn**
2. Click **Fork** (top right)
3. Name it: `luno-pets-theme`
4. Click **Create Fork**

---

## STEP 3 — Clone to Your Machine

```bash
git clone https://github.com/YOUR_USERNAME/luno-pets-theme.git
cd luno-pets-theme
```

---

## STEP 4 — Add Your Project Files

Copy the two files you downloaded into the root of the cloned repo:

```bash
# Place these in /luno-pets-theme/
CLAUDE.md        ← drop here
PRD.md           ← drop here (optional but useful for Claude context)
```

---

## STEP 5 — Connect Shopify to GitHub

1. Go to your **Shopify Admin**
2. Navigate to: **Online Store → Themes**
3. Click **Add Theme → Connect from GitHub**
4. Authorize GitHub if prompted
5. Select your repo: `luno-pets-theme`
6. Select branch: `main`
7. Click **Connect**

Shopify will now auto-deploy whenever you push to `main`.

---

## STEP 6 — Authenticate Shopify CLI

```bash
shopify auth login --store=YOUR_STORE_NAME.myshopify.com
```

This opens a browser window — approve the connection.

---

## STEP 7 — Pull the Current Theme Locally

```bash
shopify theme pull --store=YOUR_STORE_NAME.myshopify.com
```

This syncs your local files with what's on Shopify.

---

## STEP 8 — Start Local Dev Server

```bash
shopify theme dev --store=YOUR_STORE_NAME.myshopify.com
```

You'll get a local preview URL. Keep this running while you build.

---

## STEP 9 — Open Claude Code

In a new terminal tab (keep the dev server running in the other one):

```bash
cd luno-pets-theme
claude
```

Claude Code will automatically read your `CLAUDE.md` file.

---

## STEP 10 — Your First Prompt to Claude Code

Copy and paste this as your first message in Claude Code:

```
Read the CLAUDE.md and PRD.md files in this project.

I'm building Luno Pets — a premium Hebrew-language Shopify store for senior dog products in Israel. The theme is a Dawn fork.

Start with the homepage. Build the following sections in order:

1. A full-width hero section (sections/hero-banner.liquid) with:
   - Full-width background image slot
   - Hebrew headline (large, centered or left-aligned)
   - Short subheadline
   - Single CTA button linking to /collections/all
   - Background color: var(--color-bg-primary)
   - Mobile: text overlay with semi-transparent dark background
   - Include full section schema with: heading, subheading, button_label, button_link, image settings
   - Include a preset called "Hero — Default"

2. A trust bar section (sections/trust-bar.liquid) with:
   - 4 icon + text pairs in a horizontal row
   - Default text: "משלוח חינם מ-399 ₪" | "עד 14 יום החזרה" | "מוצרים טבעיים" | "שירות לקוחות"
   - Background: var(--color-accent), white text
   - Mobile: 2x2 grid

Follow all rules in CLAUDE.md. Run shopify theme check after each section and fix all errors before moving on.
```

---

## STEP 11 — Iteration Prompts (use these after Step 10)

**Add featured products section:**
```
Build sections/featured-products.liquid — a 3-product grid section.
Use Dawn's standard product card snippet or create snippets/product-card-luno.liquid
Background: var(--color-bg-secondary)
Section heading (Hebrew, editable in schema)
Follow all CLAUDE.md rules.
```

**Add brand story section:**
```
Build sections/brand-story.liquid — split layout.
Left: image. Right: heading + 3 bullet points + CTA button.
Background: var(--color-bg-primary)
Fully editable via schema. Add a preset.
```

**Add reviews section:**
```
Build sections/reviews-grid.liquid — 3 review cards in a row.
Each card: star rating (1-5, editable), quote text, customer name.
Background: var(--color-bg-primary)
Mobile: stack to 1 column.
```

---

## STEP 12 — Push to GitHub & Go Live

After each working feature:

```bash
git add .
git commit -m "Add hero and trust bar sections"
git push origin main
```

Shopify auto-deploys from GitHub. Check your store preview.

To push a specific theme unpublished first (safer):
```bash
shopify theme push --unpublished --store=YOUR_STORE_NAME.myshopify.com
```

---

## Useful Commands Cheatsheet

| Command | What it does |
|---|---|
| `shopify theme dev` | Local preview server |
| `shopify theme push` | Push to live theme |
| `shopify theme push --unpublished` | Push as draft (safer) |
| `shopify theme pull` | Pull from Shopify to local |
| `shopify theme check` | Lint/validate your theme |
| `claude` | Open Claude Code in current dir |
| `git push origin main` | Push to GitHub (triggers auto-deploy) |

---

## Tips

- **Always keep `shopify theme dev` running** in one terminal and `claude` in another
- **One section at a time** — don't ask Claude Code to build everything at once
- **After each section**, check it on mobile too (use Chrome DevTools)
- **Commit often** — small commits make rollback easy
- **The PRD.md in your repo** gives Claude full context whenever you start a new session
