# BUILD_SPEC.md

## 1. Project Overview

**Company:** Creative Granite Works
**Industry:** Granite fabrication & memorial craftsmanship

### Core Offerings

- Tombstone design, engraving, and installation
- Photo engraving on granite (high emotional sensitivity)
- Kitchen countertops (residential & commercial)
- Window sills

---

## 2. Product Intent

This is not a startup website.

This is a **material-driven, emotionally grounded digital experience**.

The interface must communicate:

- permanence
- weight
- precision craftsmanship
- respect (especially for memorial work)

### Reference Feel

- architectural studios
- stone / material brands
- memorial design firms

### Avoid

- SaaS-like interfaces
- playful aesthetics
- overly animated UI
- template-generated layouts

---

## 3. Technical Stack (LOCKED)

- Next.js 15 (App Router)
- TypeScript (strict)
- Tailwind CSS v4 (`@theme` required)
- Motion (`motion/react`)
- Lenis (smooth scroll)
- shadcn/ui (primitives only)
- Aceternity UI + Magic UI (used sparingly)
- Lucide icons
- next/font

---

## 4. Non-Negotiable Constraints

### Forbidden

- Default Tailwind colors (e.g. `blue-500`, `zinc-900`)
- `transition-all`
- `shadow-md`
- Gradient text
- `rounded-full` everywhere
- Lorem ipsum
- Generic grid layouts
- Same font for headings and body

### Required

- Strong typographic hierarchy
- Asymmetrical layout composition
- Intentional spacing (not evenly distributed padding)
- Sections must feel designed, not stacked

---

## 5. Design System (LOCKED)

### 5.1 Color System (Tailwind v4 `@theme`)

```css
@theme {
  --color-bg: #f4f1ea; /* warm stone background */
  --color-surface: #e7e2d9; /* subtle elevation */
  --color-surface-2: #d6d0c4;

  --color-text-primary: #1c1c1a; /* deep charcoal */
  --color-text-secondary: #5f5b53;

  --color-accent: #8b6f47; /* aged bronze */
  --color-accent-muted: #6a5638;

  --color-border: #d2ccc1;
}
```

### Color Philosophy (UPDATED)

- Base UI is **light, warm, and stone-inspired** — never pure white
- Avoid pure white (`#ffffff`) and pure black (`#000000`)
- Use **tone variation**, not harsh contrast
- Accent color is **rare and intentional** (never dominant)
- Dark tones are used **selectively** (hero, footer, contrast sections)
- Surfaces should feel like **layers of material**, not flat UI blocks

---

### 5.2 Typography (STRICT)

#### Heading Font

- **Playfair Display** (`next/font/google`)
- High contrast, editorial, elegant
- Used to convey emotional weight

#### Body Font

- **Inter** (`next/font/google`)
- Neutral, readable, modern

### Rules

- Never use the same font for headings and body
- Headings are not bold by default
- Use **scale and spacing**, not color, for emphasis

---

### 5.3 Type Scale

- Display: 72–96px
- H1: 48–64px
- H2: 32–40px
- H3: 24–28px
- Body: 16–18px
- Small: 13–14px

### Line Height

- Headings: 1.1–1.2
- Body: 1.5–1.7

---

### 5.4 Spacing System

- Section padding: 96–140px (vertical)
- Internal spacing: 16 / 24 / 32 / 48 / 72

### Rules

- Large vertical separation between sections
- Tight grouping within components
- Avoid evenly spaced grids

---

### 5.5 Layout Principles

- Use asymmetry
- Break grid alignment intentionally
- Use negative space deliberately
- Avoid boxed-in layouts

---

### 5.6 Surfaces

- No heavy shadows
- Depth created using:
  - tonal layers
  - borders
  - subtle contrast

---

### 5.7 Motion System

Use `motion/react` with restraint.

#### Allowed

- opacity fades
- slight vertical movement (y: 10–30px)
- staggered reveals

#### Forbidden

- bouncy animations
- excessive scaling
- attention-grabbing motion

---

## 6. Site Architecture

### Pages

- `/` — Landing
- `/services`
- `/gallery`
- `/about`
- `/contact`

---

## 7. Landing Page Structure

1. Hero
2. Services Overview
3. Craftsmanship / Process
4. Featured Work
5. Brand Statement
6. Contact / CTA

---

## 8. Section Workflow (MANDATORY)

### Step 1 — Intent Definition

- Goal
- Primary visual element
- Three distinctive design decisions

### Step 2 — Implementation

- Production-level code
- No placeholders
- No generic UI

### Step 3 — Iteration

- Minimum 3 iterations
- Refine via screenshots

---

## 9. Content Direction

### Tone

- restrained
- precise
- respectful

### Avoid

- exaggerated claims
- buzzwords

### Preferred Style

- “Crafted to endure generations”
- “Stone shaped with intention”
- “Memory held in form”

---

## 10. Performance Requirements

- Fast initial render
- No animation blocking layout
- Optimized imagery (granite detail is critical)
- Minimal JavaScript where possible
