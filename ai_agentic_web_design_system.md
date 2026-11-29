---
name: "AI Agentic Web"
description: "Cinematic dark-first design system for AI Agentic Web — intelligent websites and Gemini-powered business assistants."
---

## Overview

AI Agentic Web combines the precision of an AI technology platform with the restraint of a quiet-luxury digital studio. The interface uses a deep midnight foundation, layered charcoal and graphite surfaces, soft white typography, and disciplined electric-blue and violet accents to keep focus on architectural imagery, clear product explanations, and the interactive AI assistant.

## Colors

The palette is strictly dark-first, anchored in a deep midnight foundation (`#0F131C`) with stepped graphite and glass surfaces (`#161B26`, `#1C2333`), crisp white and silver typography (`#F8FAFC`, `#C2C6D6`), electric blue primary accents (`#3B82F6`), and subtle violet highlights (`#8B5CF6`).

```yaml
colors:
  electric-blue: "#3B82F6"
  violet-highlight: "#8B5CF6"
  success: "#22C55E"
  warning: "#F59E0B"
  primary: "#3B82F6"
  on-primary: "#071326"
  primary-container: "#1D4ED8"
  on-primary-container: "#F8FAFC"
  secondary: "#8B5CF6"
  on-secondary: "#0F0720"
  secondary-container: "#5B21B6"
  on-secondary-container: "#F5F3FF"
  error: "#FFB4AB"
  on-error: "#690005"
  error-container: "#93000A"
  on-error-container: "#FFDAD6"
  background: "#0F131C"
  on-background: "#F8FAFC"
  surface: "#0F131C"
  surface-dim: "#0A0E16"
  surface-bright: "#262F42"
  surface-container-lowest: "#0A0E16"
  surface-container-low: "#161B26"
  surface-container: "#161B26"
  surface-container-high: "#1C2333"
  surface-container-highest: "#262F42"
  on-surface: "#F8FAFC"
  surface-variant: "#1C2333"
  on-surface-variant: "#C2C6D6"
  outline: "#8C909F"
  outline-variant: "#2E3648"
```

## Typography

Geometric **Alatsi** headlines give editorial presence and architectural clarity, paired with **Instrument Sans** for crisp, readable UI and body copy, and **Source Code Pro** for structured tool payloads, status codes, and technical metadata.

```yaml
typography:
  display-lg:
    fontFamily: "Alatsi"
    fontSize: 56px
    fontWeight: 400
    lineHeight: 64px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Alatsi"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 38px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Alatsi"
    fontSize: 44px
    fontWeight: 400
    lineHeight: 52px
    letterSpacing: -0.25px
  display-md-mobile:
    fontFamily: "Alatsi"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Alatsi"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 44px
    letterSpacing: -0.2px
  headline-lg-mobile:
    fontFamily: "Alatsi"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 32px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Alatsi"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop uses a centered 12-column grid capped at `1280px` with `24px` gutters and generous `64px–96px` vertical section rhythm. Mobile (`360px–390px`) collapses multi-column grids to a single column with `16px` horizontal page margins and `48px` section spacing.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Depth is conveyed through stepped dark tonal surfaces (`surface` -> `surface-container-low` -> `surface-container` -> `surface-container-high`) and `1px` ghost borders (`outline-variant` at subtle opacity). Translucent glassmorphism (`backdrop-blur-md`) is reserved strictly for the sticky navigation bar on scroll and the floating AI assistant panel.

## Shapes

Architectural, composed radii: `8px` for buttons and form inputs, `12px` for cards and interactive panels, `16px` for showcase containers and modals, and `9999px` for status pills and the floating AI orb.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is fluid, GPU-composited (`transform` and `opacity` only), and respects `prefers-reduced-motion`. Interactive feedback resolves in `150ms`, panel entrances decelerate over `280ms`, and the floating AI orb uses a calm ambient float without distracting from reading.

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
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Clear, direct, honest, and practical. Explain what the platform does in plain human language without invented statistics, fake testimonials, or unverified claims.
- **Demonstration honesty:** All sample businesses, sample bookings, sample conversations, and sample dashboards are explicitly labelled as demonstrations.
- **Action labels:** Use specific verb-object phrases ("Explore Demos", "Experience the AI Agent", "Start a Conversation", "Request Demo Booking").

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
