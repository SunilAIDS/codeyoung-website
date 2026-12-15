---
name: "CodeYoung Obsidian Glass"
description: "A dark-mode glassmorphism and photorealistic 3D studio aesthetic for CodeYoung, pairing deep navy surfaces with electric blue, cyan, and amber highlights."
---

## Overview

CodeYoung is a modern software engineering and product studio. Its visual language projects technical authority, precision, and architectural depth—inspired by Stripe, Linear, and Vercel. The interface pairs a deep navy canvas with frosted glass surfaces, crisp 1px luminous borders, and studio-lit photorealistic 3D renders featuring glass, chrome, and volumetric light. Every layout prioritizes generous negative space, clear typographic hierarchy, and restrained, high-contrast calls to action.

## Colors

The palette is anchored by a deep navy ground (`#0A0F1E`) with elevated slate-navy glass surfaces. Electric blue (`#2563EB`) drives brand structure and active states, cyan (`#22D3EE`) illuminates technical accents and secondary highlights, and amber (`#F59E0B`) is reserved for primary conversion CTAs ("Start Your Project").

```yaml
colors:
  deep-navy: "#0A0F1E"
  electric-blue: "#2563EB"
  on-electric-blue: "#FFFFFF"
  cyan-accent: "#22D3EE"
  on-cyan-accent: "#0A0F1E"
  amber-cta: "#F59E0B"
  on-amber-cta: "#0A0F1E"
  surface: "#0A0F1E"
  on-surface: "#F8FAFC"
  surface-container-low: "#101628"
  on-surface-container-low: "#F8FAFC"
  surface-container: "#161B2B"
  on-surface-container: "#F8FAFC"
  surface-container-high: "#1E2538"
  on-surface-container-high: "#F8FAFC"
  muted: "#94A3B8"
  outline: "#2B3040"
  outline-variant: "#414658"
  primary-20: "#002A78"
  primary-40: "#0053DB"
  primary-80: "#B4C5FF"
  secondary-20: "#00363E"
  secondary-80: "#2FD9F4"
  tertiary-20: "#472A00"
  tertiary-80: "#FFB95F"
  success: "#10B981"
  on-success: "#0A0F1E"
  error: "#DE3730"
  on-error: "#070707"
```

## Typography

Headings use **Plus Jakarta Sans** with tight letter-spacing and confident weight to anchor hero statements and section titles. Body copy, navigation, and UI labels use **Inter** at a 1.6 line-height ratio for effortless long-form scanning on dark surfaces. Code snippets use **JetBrains Mono**.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 72px
    letterSpacing: -1.5px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.8px
  headline-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.3px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.1px
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.4px
  code-md:
    fontFamily: "JetBrains Mono"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
```

## Layout & Spacing

Content sits inside a centered 1200px max-width 12-column grid with generous 120px vertical section rhythm on desktop, stepping down to 72px on tablet and 56px on mobile. All spacing values adhere strictly to an 8px scale (with a 4px half-step for compact inline alignment).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 56px
  section-md: 80px
  section-lg: 120px
  page-margin: 24px
```

## Elevation & Depth

Depth is achieved through layered glassmorphism and controlled studio lighting rather than heavy drop shadows. Primary cards sit on `surface-container` with backdrop blur (`backdrop-blur-xl`), a crisp 1px border (`outline` or `outline-variant`), and subtle radial ambient glows in electric blue or cyan behind focal 3D renders. Sticky navigation bars use translucent deep navy with backdrop blur and a subtle bottom hairline border.

## Shapes

Cards, media containers, and feature panels use generous 16px (`rounded-lg`) to 24px (`rounded-xl`) corner radii. Primary and secondary action buttons use full pill radii (`rounded-full`) for tactile contrast against structured grid cards.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions feel immediate and engineered. Hover states on glass cards and buttons transition border luminance, background opacity, and subtle 2px vertical lift within 150ms. Page-level reveals decelerate smoothly without bouncing. Honor `prefers-reduced-motion` on all transitions.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Confident, direct, and engineering-led. Avoid hype or empty buzzwords ("reimagine", "seamlessly", "elevate"). Speak in concrete outcomes, architecture, and measurable impact.
- **Capitalisation:** Title Case for major page headlines and navigation links; sentence case for body copy, form labels, and descriptions.
- **Button labels:** Action-oriented verb phrases ("Start Your Project", "View Our Work", "Read Case Study", "Apply Now").
- **Numbers:** Use `tabular-nums` for all metrics, years, percentages, and project stats (`250+`, `98%`, `2018–2026`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Breadcrumb** → `@components/breadcrumb.html` — `breadcrumb-standard`, `breadcrumb-with-icon`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
