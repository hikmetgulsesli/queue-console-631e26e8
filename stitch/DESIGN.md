---
name: Nexus Queue
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#45464d'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#0058be'
  on-secondary: '#ffffff'
  secondary-container: '#2170e4'
  on-secondary-container: '#fefcff'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#0b1c30'
  on-tertiary-container: '#75859d'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#d8e2ff'
  secondary-fixed-dim: '#adc6ff'
  on-secondary-fixed: '#001a42'
  on-secondary-fixed-variant: '#004395'
  tertiary-fixed: '#d3e4fe'
  tertiary-fixed-dim: '#b7c8e1'
  on-tertiary-fixed: '#0b1c30'
  on-tertiary-fixed-variant: '#38485d'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
    fontFamily: IBM Plex Sans
    fontSize: 30px
    fontWeight: '600'
    lineHeight: 38px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: IBM Plex Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-md:
    fontFamily: IBM Plex Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: IBM Plex Sans
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
  data-mono:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
  label-caps:
    fontFamily: IBM Plex Sans
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  container-margin: 24px
  gutter: 16px
  cell-padding-x: 12px
  cell-padding-y: 8px
  stack-gap: 8px
---

## Brand & Style
The design system is engineered for high-stakes enterprise environments where data density and operational speed are paramount. The brand personality is authoritative, systematic, and ultra-reliable. It targets system administrators and operations managers who require a "heads-up display" for complex queue management. 

The design style is **Corporate / Modern** with a focus on **High-Density Utility**. It avoids decorative flourishes in favor of structural clarity, using subtle tonal layering and precise geometry to organize vast amounts of information without overwhelming the user. The emotional response is one of calm control and professional efficiency.

## Colors
The palette is anchored by a deep Navy Primary (`#0F172A`) to establish authority and professional grounding. An Action Blue (`#3B82F6`) is used sparingly for primary interactive elements and focus states. 

The background utilizes a cool Slate Grey scale to differentiate content zones. Status indicators are high-saturation but used strictly for functional signaling (e.g., queue health, error logs, or active processing states). The default mode is light to ensure maximum legibility for long-form data reading, utilizing high-contrast text against clean, off-white surfaces.

## Typography
This design system utilizes **IBM Plex Sans** for its exceptional legibility and "engineered" aesthetic, which bridges the gap between humanist and technical styles. It is the primary face for all interface labels and body copy.

For technical data points, IDs, and timestamps, **JetBrains Mono** is employed to ensure character distinction (e.g., 0 vs O) and consistent alignment in tabular views. Text density is kept high by using smaller base sizes (13px/14px) with generous line heights to prevent visual fatigue.

## Layout & Spacing
The layout follows a **Fixed-Fluid Hybrid Grid**. Side navigation and property panels are fixed-width to maintain consistent control positioning, while the central data work-area is fluid.

A strict **4px baseline grid** governs all spacing. For high-density data tables, vertical padding is minimized (`8px`) while horizontal padding (`12px`) is maintained to ensure scanability. Layouts should prioritize "above the fold" information, using compact headers and nested navigation to maximize the vertical space available for queue logs and metrics.

## Elevation & Depth
In this design system, depth is communicated through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows. This maintains a "flat" and efficient profile suitable for data-heavy dashboards.

- **Level 0 (Background):** Slate-50 (`#F8FAFC`) - The canvas.
- **Level 1 (Cards/Sections):** White (`#FFFFFF`) with a 1px border in Slate-200. Used for the main content areas.
- **Level 2 (Modals/Popovers):** White with a subtle, tight shadow (0 4px 6px -1px rgb(0 0 0 / 0.1)) and a Slate-300 border.
- **Interactive States:** Hover states use a subtle background shift (Slate-100) rather than a lift in elevation.

## Shapes
The shape language is **Soft** but precise. A uniform border radius of `4px` (Small) is applied to all interactive elements like buttons, input fields, and containers. This small radius retains a professional, structured look while subtly softening the "harshness" of a pure-grid interface. Larger components like main content cards may use `8px` to clearly define major layout sections. Status "pills" or chips are the only exception, using a fully rounded (pill-shaped) radius for quick visual identification.

## Components

### Buttons
- **Primary:** Solid Navy (`#0F172A`) with White text. Bold and authoritative.
- **Secondary:** White background with 1px Slate-300 border.
- **Ghost:** No border or background unless hovered. Used for table row actions to reduce visual noise.

### Data Tables
- **Header:** Slate-100 background, uppercase `label-caps` typography, 1px bottom border.
- **Rows:** Alternating "zebra" stripes are discouraged; use thin 1px Slate-100 dividers. Hover state highlighting is mandatory for row tracking.

### Input Fields & Controls
- **Inputs:** 1px Slate-300 borders, transitioning to Action Blue on focus. Labels are always top-aligned and persistent.
- **Checkboxes:** Square with a 2px radius. Use Action Blue for checked states.

### Status Indicators (Chips)
- **Compact Design:** Small font, high-contrast background with 10% opacity tint of the status color for the fill.
- **Icons:** Use 14px stroke icons only when they add immediate clarity (e.g., a "warning" triangle).

### Queue Cards
- Summary metrics (e.g., "Items in Queue") should use `display-lg` for the value and `label-caps` for the description, grouped in a Level 1 container.