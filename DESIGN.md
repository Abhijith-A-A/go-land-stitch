---
name: "GO.Land — Warm Mountain Lodge"
description: "A cozy, tactile, and kinetic mountain-lodge design system for GO.Land in the Golan Heights, blending warm timber, dark basalt, golden hearth light, and playful interactive motion."
---

## Overview

GO.Land is the first family entertainment center in the Golan Heights (Delek Mall, Katzrin) — housing 10 bowling lanes, a 6-player multiplayer VR arena, a themed laser tag arena, and a Glatt kosher meat kitchen and bar. The visual language feels like stepping into a warm mountain lodge on a winter evening in the Golan: timber beams, basalt stone walls, golden light, the sound of pins falling, and friends laughing. It is cozy, outdoorsy, rustic, and welcoming — never slick, cold, or corporate. Every surface feels handmade and alive, with fluid spring interactions, live ambient motion, and tactile hover states tailored first for mobile users.

## Colors

The palette pairs warm cedar-amber (`primary`) and olive-grove green (`secondary`) with sun-warmed parchment surfaces (`surface`) and deep basalt neutrals (`inverse-surface`). VR and Laser Tag accents (`vr-cyan` and `laser-violet`) appear strictly as framed highlights inside the warm lodge design, never dominating an entire screen.

```yaml
colors:
  gold-warm: "#DF9F3E"
  basalt-deep: "#1F1B18"
  vr-cyan-glow: "#00BCD5"
  laser-violet-glow: "#B76DFF"
  primary: "#884603"
  on-primary: "#FFFFFF"
  primary-container: "#A65E1E"
  on-primary-container: "#FFF3ED"
  secondary: "#52643B"
  on-secondary: "#FFFFFF"
  secondary-container: "#D2E7B3"
  on-secondary-container: "#57683F"
  tertiary: "#6A5349"
  on-tertiary: "#FFFFFF"
  tertiary-container: "#846B60"
  on-tertiary-container: "#FFF3EF"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#93000A"
  background: "#FFF8F5"
  on-background: "#201A15"
  surface: "#FFF8F5"
  surface-dim: "#E4D8CF"
  surface-bright: "#FFF8F5"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#FEF1E8"
  surface-container: "#F9EBE2"
  surface-container-high: "#F3E6DD"
  surface-container-highest: "#EDE0D7"
  on-surface: "#201A15"
  surface-variant: "#F6DECF"
  on-surface-variant: "#534439"
  outline: "#867367"
  outline-variant: "#D9C2B4"
  inverse-surface: "#362F29"
  inverse-on-surface: "#FBEEE5"
  inverse-primary: "#FFB781"
  shadow: "#000000"
  scrim: "#000000"
  gold: "#835500"
  on-gold: "#FFFFFF"
  gold-container: "#FFDDB4"
  on-gold-container: "#291800"
  vr-cyan: "#006877"
  on-vr-cyan: "#FFFFFF"
  vr-cyan-container: "#A2EEFF"
  on-vr-cyan-container: "#001F25"
  laser-violet: "#842BD2"
  on-laser-violet: "#FFFFFF"
  laser-violet-container: "#F0DBFF"
  on-laser-violet-container: "#2C0051"
```

## Typography

Headings use **Comfortaa**, a bold, chunky, rounded display typeface echoing the friendly curves of the GO.Land mark. Body copy, navigation, and bilingual UI text use **Rubik** — warm, open, and natively crafted for both English (LTR) and Hebrew (RTL). Prices, live lane counters, and opening hours use **Space Mono** with `tabular-nums` for crisp alignment.

```yaml
typography:
  display-lg:
    fontFamily: "Comfortaa"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 50px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Comfortaa"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Comfortaa"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Comfortaa"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Comfortaa"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Rubik"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Rubik"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Rubik"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Rubik"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Rubik"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Rubik"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Space Mono"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first fluid single-column layout (`390px` base) with generous breathing room, expanding cleanly into a `max-width: 1200px` multi-column grid on tablet and desktop. An 8px base rhythm (with 4px half-steps) governs all padding, card gaps, and section spacing. All layouts must mirror cleanly when `dir="rtl"` is active for Hebrew.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 16px
```

## Elevation & Depth

Hierarchy is built with warm tonal surface layers (`surface` → `surface-container-low` → `surface-container` → `surface-container-high`) and subtle basalt-tinted ambient shadows (`0 8px 24px -6px rgba(32, 26, 21, 0.12)`). Interactive cards lift smoothly on hover/tap without harsh borders or heavy drop shadows.

## Shapes

Generous, organic corners inspired by river-worn Golan basalt and rounded wooden signage. Photo frames use soft rounded corners with subtle warm vignettes; pills and badges use full capsules.

```yaml
rounded:
  sm: 8px
  DEFAULT: 14px
  md: 18px
  lg: 24px
  xl: 32px
  full: 9999px
```

## Motion & Micro-interaction

Motion is lively, springy, and tactile — giving the site a warm, living heartbeat. Interactive buttons and activity cards respond with a crisp spring pop on hover/tap, section dividers and olive-leaf accents gently breathe, and live status indicators (such as lane availability and countdowns) animate smoothly using `transform` and `opacity` only. Always honor `prefers-reduced-motion: reduce`.

```yaml
motion:
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.56, 0.64, 1)
  surface-enter:
    duration: 360ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  surface-exit:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.4, 0, 1, 1)
  ambient-float:
    duration: 3200ms
    delay: 0ms
    timingFunction: ease-in-out
```

## Voice & Content Strategy

- **Tone of voice:** Warm, plain, neighborly, and lightly playful — locals building for their own community ("come over, bring everyone"), never corporate or ad-agency slick.
- **Brand rules:** Always write **GO.Land** in Latin letters (capital G, capital O, period, capital L, lowercase "and"), even inside Hebrew text. Tagline: **Where Golanis Get Together**.
- **Button & action labels:** Direct, action-oriented verbs (`Book a Party`, `Plan an Event`, `See Prices & Hours`, `Join the List`).
- **Numbers & currency:** Israeli Shekel (`₪`) with `tabular-nums`, clear peak/off-peak labels, and `No surprises at the door` transparency.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
