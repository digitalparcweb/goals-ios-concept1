# Goals.com Design System (v2, warm paper)

Source of truth: the live homepage (`Goals_website_v2/index.html`). This replaces the earlier Brookfield-based study. If the homepage and this doc disagree, the homepage wins and this doc should be updated.

---

## 1. Principles

1. **Warm and calm, never dark.** Cream paper surfaces, near-black ink, one green accent. The only dark surface is the product's own sidebar inside the dashboard demo.
2. **Show the product, then the people.** Mock UI on mint panels for features, real photos for industries and customers.
3. **One message per section.** Outcome-led headline, one supporting paragraph, one visual.
4. **Plain language.** Sentence case, short sentences, verbs on buttons, no jargon, no exclamation marks. Avoid em dashes and the word "CRM" as a headline.
5. **Motion explains, never decorates.** Gentle pulses and one-at-a-time reveals. Everything respects `prefers-reduced-motion`.

---

## 2. Color

| Token | Hex | Use |
|---|---|---|
| Paper | `#fbf9f4` | Primary page background |
| Paper 2 | `#f6f2e8` | Alternating section background, footer |
| Band | `#f1ede2` | Capability bar |
| Ink | `#241d14` | Headlines, body on light, borders at low alpha |
| Ink 66% | `rgba(36,29,20,.66)` | Paragraphs under headlines |
| Ink 55% | `rgba(36,29,20,.55)` | Captions, inactive labels |
| Green | `#1d9e75` | Primary accent, buttons, links, charts |
| Green dark | `#17896a` | Hover |
| Green text | `#0e6b4f` | Text on mint |
| Mint 1 | `#e3f3ec` | Chips, hover fills, active rows |
| Mint 2 | `#bfe0d0` | Chart bars, visual panels (with gradient) |
| Border | `#e8e5dc` | Card borders |
| Border strong | `#e4dfd1` | Inactive steps, input borders |
| Divider | `#ece7da` | Rows inside cards |
| Warning red | `#c0392b` on `#fde8e8` | At-risk pills |
| Warning amber | `#b7791f` on `#fff1d9` | Behind pills |

Rules:
- Section backgrounds **alternate** Paper and Paper 2 down the page. The green quote band is the one deliberate exception.
- **White text only on solid green or the dashboard sidebar.** Never dark text on green, and never green text on mint below `#0e6b4f`.
- Product dashboard demo uses the live platform palette: sidebar `#111827`, page `#f4f6f9`, accent `#1d9e75`, Insights `#059669`.

## 3. Typography

| Role | Font | Weight | Notes |
|---|---|---|---|
| Headlines (h1, h2, h3, big numerals in quotes) | **Newsreader** | 500 | Tight tracking (-.02em), balanced wrapping |
| Body, buttons, stats, UI | **Inter** | 400 to 700 | Stats and prices use Inter 600/700, because Newsreader's `$` has a double stroke |
| Small uppercase labels | **Manrope** | 600 | Letter-spacing about .1em. No monospace anywhere (slashed zeros) |

Scale (home):
- Hero h1: `clamp(40px,5.6vw,78px)`, line-height 1.03
- Section h2: `clamp(32px,4vw,52px)`, line-height 1.08
- Card h3: 25 to 34px serif
- Lead paragraph: 17px / 1.6, ink 66%
- Body in cards: 14 to 16px / 1.6
- Labels: 11 to 12px uppercase Manrope

Never use slashed-zero fonts. Never use italics for emphasis in headlines; use green color on the key phrase instead.

## 4. Layout and spacing

- Content width: 1100 to 1240px, centered.
- Section padding: 104px top and bottom desktop, 68px under 768px.
- Header block: centered, max 680 to 780px, 44 to 52px below.
- Grid gaps: 18 to 24px for cards, 56px between a list and its visual.
- Breakpoints: 1100 (nav collapses), 900 (two column to one), 768 (section padding), 520 (single column chips).

## 5. Shape, borders, shadow

- Radius: 28px big feature cards, 24px pricing cards, 18 to 20px small cards, 14px chips/options, 12px buttons, 999px pills.
- Border: 1px `#e8e5dc`. Featured cards use 2px green.
- Shadows (always green-tinted, never black):
  - Resting card: `0 24px 70px rgba(14,71,59,.12)`
  - Hover lift: `0 14px 32px rgba(14,71,59,.10)` with `translateY(-4px)`
  - Floating window on mint: `0 24px 60px rgba(14,71,59,.25)`
  - Modal: `0 40px 100px rgba(14,40,31,.35)`
- Dashboard hero floats on shadows and a blurred green glow, with no solid backdrop.

## 6. Components

**Buttons**: primary solid green with white text; secondary white with 1.5px green border and `#0e6b4f` text; tertiary plain text. Header holds four: Platform Login, Watch the overview, Start a free trial (secondary), Book a Demo (primary).

**Pill tabs** (industries, roles): white pill, 1px border, active = solid green with white text.

**Stepper + split card** (Pipeline): numbered circles on a line, active circle green and pulsing, card below with mint visual left and serif number, title and text right. Auto-advances every 4.5s, pauses on hover.

**Vertical list + visual** (Goals): numbered titles, active one expands with a progress line, mint panel on the right swaps visual.

**Industry cards**: photo left (clean), three frosted-glass stat chips along the bottom edge, text right with a white chart card (funnel, location dots, columns, donut, or line). Each industry has its own chart type.

**Mock window**: white card, 16px radius, on mint gradient. Content is simplified UI, never a screenshot.

**Quote band**: solid green gradient, white serif quote, three stats beneath. One real customer quote only.

**Capability bar**: static row of six items with thin green Feather icons on the Band color.

**Pricing**: three cards (monthly, annual featured, custom software with "$0 setup fee"). Prices in Inter 700, 60px.

**Quiz modal ("Get my custom plan")**: five questions, single choice except questions 3 and 4 (multi-select), then contact details. Teams of 200+ users get a "strong fit" result.

**Nudge modal** in the dashboard demo: centered, blurred backdrop, appears after three module switches or on selected modules.

## 7. Iconography

Use the platform's own set: Feather style, `viewBox 0 0 24 24`, stroke 1.8, round caps and joins, `currentColor`. Two exceptions are filled: Contests (bolt) and Ask Ace (two sparkles). The sidebar logo is the exact "g" from the live app (white, `viewBox 0 0 41 29`). Do not use emoji or the ✦ glyph as decoration.

## 8. Imagery

- People photos: real, warm, candid, office or field settings. Subject in the upper left; the stat chips cover the lower edge.
- Customer portraits only with the person's approval.
- No stock-looking handshakes, no illustrated avatars on the live site (illustrations are only a load fallback).

## 9. Motion

- Reveal: fade and 8 to 14px rise, 0.4 to 0.7s, staggered by 0.06 to 0.08s.
- Pulse: green ring `0 0 0 12px` fading out, 2 to 3s loop, used on the primary hero button, the active step, and the Ace avatar.
- Hero headline: first phrase rotates every 2.7s with a teal highlighter sweep behind it.
- Demo cursor: glides to sidebar items and taps; disappears on first real interaction.
- Auto-advancing components pause on hover and stop on click.

## 10. Voice

- Headlines state the outcome ("Know exactly where your revenue stands. Every day.").
- Sentence case everywhere. No exclamation marks.
- Prefer concrete nouns (reps, quota, deals) over abstractions.
- Say what is true: pricing is per user, custom builds have no setup fee and need roughly 200 to 300 users a year.

## 11. Page architecture (homepage)

Hero with demo, capability bar, Industries, Goals, Pipeline, Ace AI, Loved by reps and leaders, Quote band, Pricing, Closing call to action, simple footer. Everything else lives in `archive/all-pages.html` and is linked from the footer.

---

## 12. Known drift to clean up (not yet fixed)

These are inconsistencies found while writing this doc. They are small and worth fixing in one pass.

1. **Section h2 sizes:** a handful of sections still carry their own `clamp()` values (for example `30px,3.4vw,46px` and `28px,3.2vw,42px`) in addition to the shared 32 to 52px rule.
2. **Border radii:** about a dozen values are in use (8, 9, 10, 12, 14, 16 and more). Collapse to 12 / 14 / 18 / 24 / 28 / pill.
3. **Ink alpha:** 55, 60, 65, 66, 68 and 70 percent are all used for secondary text. Collapse to 66% (body) and 55% (caption).
4. **Leftover dark shadows:** some older rules still use `rgba(0,0,0,.4 to .55)` and should be green-tinted.
5. **Dead CSS:** old hero v2, the ticker, `gd-mini` and unused navbar mega-menu rules remain in the file.
6. **Archive pages:** `archive/all-pages.html` still uses the old header, fonts and dark sections.

*Old Brookfield-based study retired. Last updated Dec 2026.*
