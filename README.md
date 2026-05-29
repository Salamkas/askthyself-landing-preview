# Handoff: Ask Thyself — Mobile-First Landing Page

## Overview
A preorder landing page for **Ask Thyself**, a four-part series of physical journals paired
with an AI companion app. The page introduces the brand, frames why the series launches with
the *Wealth* volume, walks through how the product works, states a data-ethics promise, and
drives to a single primary action: **Begin** (links to `/app`).

The defining requirement of this design is that **mobile is the default, deliberate layout —
not a shrunk desktop.** Desktop is the enhancement, layered on at `≥769px`.

## About the Design Files
The file in this bundle (`Ask Thyself v2.html`) is a **design reference created in HTML** — a
prototype showing intended look and behavior, **not production code to copy directly.** The task
is to **recreate this design in the target codebase's existing environment** (React, Vue, Svelte,
Astro, etc.) using its established patterns, component primitives, and styling system. If no
environment exists yet, choose the most appropriate framework for a marketing/landing site
(e.g. Next.js or Astro) and implement there.

The HTML uses a CSS trick to render the four journal "covers" by cropping regions out of one
large photograph (`images/hero-salon.png`) via `background-position` / `background-size`. In a
real build you may instead export four standalone cover images and use plain `<img>` tags — see
**Assets** below for the exact crop rectangles.

## Fidelity
**High-fidelity (hifi).** Final colors, typography, spacing, copy, and interactions are all
specified. Recreate the UI faithfully using the codebase's libraries. The exact copy in the
prototype is approved marketing copy — preserve it unless told otherwise.

---

## Responsive Strategy
- **Mobile-first.** Base CSS = mobile. A single breakpoint at **`min-width: 769px`** introduces
  the desktop composition. Mobile breakpoint is therefore **`≤768px`**.
- Mobile and desktop are genuinely different layouts for the hero (see below), not the same
  layout reflowed. Two utility classes gate this: `.only-mobile` and `.only-desktop`.
- **Tap targets are ≥44×44px everywhere** (buttons use `min-height:48px`; tappable cover cards
  reserve ≥44px). Honor this in the rebuild.

---

## Screens / Views
This is a single scrolling page. Sections in document order:

### 1. Nav (fixed)
- **Purpose:** Persistent wayfinding + desktop CTA.
- **Behavior:** Hidden over the hero; **slides down into view once the hero is scrolled past**
  (hero bottom `< 72px`). Translucent greige background with `backdrop-filter: blur(12px)`.
- **Layout:** Space-between row. Left: wordmark (28–30px navy logo mark + "ASK THYSELF" in IBM
  Plex Sans, `letter-spacing:0.2em`, uppercase, 11px). Right: text links (`The series`,
  `How it works`, `Preorder`) **desktop only**, plus a solid **Begin** pill **desktop only**
  (`.nav-begin` is `display:none` on mobile — the sticky bottom bar covers mobile).

### 2. Hero
- **Purpose:** Set the scene, state the headline, drive to Begin.
- **Headline (unchanged copy):** "The first journal that asks the *right* question." (`right` is italic.)
- **Eyebrow:** `FIRST DROP · PREORDER OPEN · SALES JUNE 1`.
- **Subhead:** "A physical journal and an AI companion that listens to your context. The journal
  is the same for everyone; the questions are only for you."

- **MOBILE layout:**
  - A **contained banner** (`height:74vh; min-height:520px; max-height:680px`), not full-viewport.
  - The salon photo is a **tighter crop zoomed toward the four journals** so the covers stay
    readable: `background-size:235%; background-position:53% 64%`.
  - Top-anchored overlay over a top-down dark scrim: small navy logo (54px) → **single-line**
    eyebrow (font 9.5px, `letter-spacing:0.16em`, `white-space:nowrap` so it never wraps) →
    headline overlaid in **Cormorant Garamond 500, 30px, line-height 1.07**, sized to fit two
    lines on a 390px screen.
  - **Below the image, on solid greige:** the subhead paragraph (16px, **line-height 1.65**),
    a full-width solid **Begin** button, then the cover strip (next item).

- **MOBILE cover strip** (`The four volumes`):
  - Horizontal scroll strip, edge-bleed, `scroll-snap-type:x mandatory`, hidden scrollbar.
  - Four cover cards in order **Wealth · Self · Love · Health** (the left→right physical order
    in the photo). Each card = cropped cover image + label.
  - **Tap a card to reveal its description** (accordion; opening one closes the others). The
    `.jcard-meta` block reserves ≥44px height so the tap target is honored even when collapsed.
  - `aria-expanded` is toggled on the card button.
  - Card copy:
    - **About Wealth** — tag `Now` (live, oxblood) — "Not about money. About balance, freedom, and the feelings underneath."
    - **About Self** — tag `Next` — "The one conversation you never quite finish. We help you keep it going."
    - **About Love** — tag `Next` — "The questions you'd ask if you were brave enough to sit still with them."
    - **About Health** — tag `Next` — "Not a diet. Not a streak. A standing conversation with the body you live in."

- **DESKTOP layout:**
  - Full-viewport hero (`height:100vh; min-height:760px`), salon photo `background-size:cover`,
    `background-position:center 62%` — the four covers stay arranged **as in the photograph**
    (no separate strip on desktop).
  - Left-anchored scrim. Logo (84px) + eyebrow top-left.
  - Headline + subhead + **Begin** (cream-fill pill) overlaid **lower-left** (`.hero-overlay`,
    `max-width:760px`). Headline `clamp(46px,5vw,76px)`, line-height 0.99.

### 3. What this is
- Two-part statement. Big serif line: "A physical journal and an *AI companion* that listens to
  your context." + supporting sans line: "The journal is the same for everyone. The questions are
  only for you — drawn from the life you're actually living."
- **Hairline rule** beneath the section (full-width 1px `--line`).
- Desktop: 2-col grid (`1.2fr 1fr`), bottom-aligned. Mobile: stacked.

### 4. Why Wealth first
- Background `--bg-2`, hairline top & bottom.
- Kicker: "Chapter One of Four" (oxblood). Heading: "Why we start with *Wealth*." (serif)
- Two paragraphs: (a) it's a four-part series launching one finished chapter at a time;
  (b) Wealth isn't about money — it's about balance, freedom, and the feelings underneath.
- Desktop: 2-col (`1fr 1fr`), heading left / copy right.

### 5. The four-series ecosystem (`#ecosystem`)
- Heading: "Four volumes. *One* continuing conversation." + intro line.
- Four items, order **Wealth (I) · Health (II) · Self (III) · Love (IV)**. Each: cover image,
  roman numeral (serif italic), title (uppercase sans), status pill, one-line description.
- **Only Wealth is buyable** → status pill "Ships first" (filled oxblood). The other three →
  "Coming next" (outline, muted).
- Mobile: vertical list, each row = `96px` cover + text (2-col grid). Desktop: 4-up row, cover
  stacked above text.

### 6. How it works (`#how`)
- Background `--bg-2`, hairlines. Heading: "A beautiful object that becomes *yours*."
- Three numbered steps (serif italic numerals `i. ii. iii.`), each with an uppercase title +
  description:
  1. **Buy the journal** — cloth-bound, smyth-sewn, uncoated stock; stands alone, no subscription.
  2. **Onboard the app with your context** — short onboarding teaches it your work, people, the year you're in.
  3. **Open the journal — it reflects you back** — each day the app reflects your own questions
     back, written for your life.
- Desktop: 2-col (`1fr 1.15fr`), heading left / steps right.

### 7. Our promise on your data (`#promise`)
- Big serif statement: "Your reflections are *yours*. That isn't a setting — it's the premise."
- Bullet list (dash markers): never sold; never used for advertising; never shared with third
  parties; your words never train anyone else's AI.
- Desktop: 2-col (`1.1fr 1fr`).

### 8. Preorder (`#preorder`)
- Background `--bg-2`. Kicker "First Drop · Pricing Locked". Heading "Reserve *Wealth* now."
- Meta: only Wealth ships first; the bundle ships as each title releases; preorder closes June 1, 2026.
- **Two pricing tiers:**
  - **Single journal — €32.** "About Wealth — the first volume." Free shipping over €60.
    Ghost (outline) Begin button labelled "Begin — €32".
  - **Four-pack bundle — €99** (featured, dark `--ink` card). All four volumes; Wealth ships
    first, the rest as each releases at the locked price; free shipping worldwide. Cream-fill
    Begin button "Begin — €99".
  - Both tiers carry the note: "**Refundable until June 30.** Your words never train anyone else's AI."
- **Final CTA block:** serif italic line "Begin with the first question." + solid **Begin** button.
- Desktop: header is 2-col; tiers are 2-col; final CTA centered.

### 9. Footer (quiet)
- Wordmark (navy logo + "ASK THYSELF").
- Columns: *The series* (links), *Reach us* (email, Instagram, Substack), *Brand colour*.
- **Brand colour chip:** a 34px rounded swatch filled with **Pantone 4975 C** (`#3A211A`),
  labelled "Pantone 4975 C / The house oxblood".
- Base row: "© Ask Thyself 2026" · "Privacy · Terms · Refunds".
- Desktop: wordmark left, columns right in a row.

### Sticky mobile Begin bar (mobile only)
- Fixed to viewport bottom. **Appears only after the hero is scrolled past** (same trigger as
  nav). Translucent greige with `backdrop-filter: blur(16px)`, 1px top hairline, respects
  `env(safe-area-inset-bottom)`. Contains a single full-width solid **Begin** button → `/app`.
- `display:none` at `≥769px` (desktop uses nav + hero Begin instead).

---

## Interactions & Behavior
- **Scroll reveal (all sections):** elements with `data-reveal` start at
  `opacity:0; translateY(26px)` and animate to resting state over **600ms** with
  `cubic-bezier(0.16,1,0.3,1)` (ease-out), triggered when **30% in view**
  (`IntersectionObserver`, `threshold: 0.3`, unobserve after firing). Optional stagger via
  `data-delay="1..4"` (+90ms per step).
- **Nav + sticky CTA reveal:** toggled by scroll — visible once `hero.getBoundingClientRect().bottom < 72`.
  Nav slides from `translateY(-110%)`; sticky bar from `translateY(120%)`, 520–600ms ease-out.
- **Cover cards (mobile):** click toggles `.is-open` (accordion, single-open), animating
  `max-height` + `opacity` of the description; `aria-expanded` reflects state.
- **Buttons:** on hover the trailing arrow nudges `translateX(4px)`; solid buttons shift fill
  from `--ink` to `--pantone` oxblood; on-dark buttons invert to outline.
- **All "Begin" CTAs link to `/app`.**
- `scroll-behavior:smooth` for in-page anchor links.
- **`prefers-reduced-motion`:** disables transitions/animations and forces revealed state.

## State Management
Minimal — this is a marketing page. The only client state:
- `navVisible` / `stickyVisible` — derived from scroll position (hero passed).
- `openCoverIndex` — which mobile cover card is expanded (single-open accordion; `null` = none).
No data fetching. CTA navigation to `/app` is a normal link/route.

## Design Tokens
**Colors**
| Token | Value | Use |
|---|---|---|
| `--bg` | `#F5F2ED` | page background (greige) |
| `--bg-2` | `#EDE8DF` | alternating section background |
| `--ink` | `#1A1A1A` | primary text, dark/featured cards |
| `--ink-2` | `#4A463F` | secondary text |
| `--ink-3` | `#8A857B` | muted text, labels |
| `--cream` | `#FAF8F4` | text/buttons on dark |
| `--navy` | `#3C4568` | brand logo navy |
| `--pantone` | `#3A211A` | **Pantone 4975 C** — brand accent / oxblood, hover fills, "live" pills, footer chip |
| `--line` | `rgba(26,26,26,0.14)` | hairlines, borders |
| `--line-soft` | `rgba(26,26,26,0.08)` | softer dividers |

**Typography**
- **Headings / display / prices:** `"Cormorant Garamond"` (serif), weights 400/500/600 + italic.
  Same as the Wealth app — keeps brand unified across landing and app.
- **Eyebrows / UI labels / body / buttons:** `"IBM Plex Sans"`, weights 300/400/500/600.
  (Google Fonts; both loaded in `<head>`.)
- Body base: 16px / line-height 1.65 (mobile), 18px (desktop).
- Eyebrows/labels: uppercase, `letter-spacing` 0.16–0.22em.

**Motion**
- `--ease`: `cubic-bezier(0.22,0.61,0.36,1)`; `--ease-out`: `cubic-bezier(0.16,1,0.3,1)`.
- Reveal 600ms; nav/sticky 520–600ms; button hovers ~400ms.

**Other**
- Pill radius `999px`; card radius `0` (square cards), swatch radius `3px`.
- Featured tier shadow none; cover shadow `0 18px 40px -18px rgba(20,16,12,0.5)`.
- Breakpoint: `769px`. Content max-width on desktop: `1600px`, side padding `clamp(40px,5.4vw,96px)`.

## Assets
All in `images/` (copied into this bundle):
- `logo-dark.png` — navy "Ask Thyself" bust mark (use on light backgrounds: nav, footer).
- `logo-light.png` — light version of the mark (use on the dark hero photo).
- `hero-salon.png` — the master photograph (2048×1152): four journals on a marble table in a
  panelled salon. Used full-bleed in the hero **and** as the source for the four cover crops.

**Cover crop rectangles** (source pixels in `hero-salon.png`, `x, y, width, height`) — export
these as four standalone images for a production build, or replicate the CSS background crop:
| Volume | x | y | w | h |
|---|---|---|---|---|
| Wealth (red) | 533 | 556 | 276 | 398 |
| Self (green) | 820 | 550 | 278 | 404 |
| Love (tan) | 1106 | 556 | 276 | 398 |
| Health (blue) | 1390 | 550 | 300 | 404 |

> Note: the photographs are the brand's own product/lifestyle imagery. Reuse the same assets (or
> their higher-resolution originals) in the build.

## Files
- `Ask Thyself v2.html` — the complete hifi prototype (HTML + inline CSS + inline JS). All
  section structure, tokens, responsive rules, reveal logic, and the cover-card accordion live here.
- `images/` — the three source assets listed above.
