---
name: Sora Glass
colors:
  surface: "#0b1326"
  surface-dim: "#0b1326"
  surface-bright: "#31394d"
  surface-container-lowest: "#060e20"
  surface-container-low: "#131b2e"
  surface-container: "#171f33"
  surface-container-high: "#222a3d"
  surface-container-highest: "#2d3449"
  on-surface: "#dae2fd"
  on-surface-variant: "#c4c7c8"
  inverse-surface: "#dae2fd"
  inverse-on-surface: "#283044"
  outline: "#8e9192"
  outline-variant: "#444748"
  surface-tint: "#c6c6c7"
  primary: "#ffffff"
  on-primary: "#2f3131"
  primary-container: "#e2e2e2"
  on-primary-container: "#636565"
  inverse-primary: "#5d5f5f"
  secondary: "#adc9eb"
  on-secondary: "#14324e"
  secondary-container: "#304b68"
  on-secondary-container: "#9fbbdd"
  tertiary: "#ffffff"
  on-tertiary: "#620040"
  tertiary-container: "#ffd8e7"
  on-tertiary-container: "#ab3779"
  error: "#ffb4ab"
  on-error: "#690005"
  error-container: "#93000a"
  on-error-container: "#ffdad6"
  background: "#0b1326"
  on-background: "#dae2fd"
  surface-variant: "#2d3449"
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 84px
    fontWeight: 700
    lineHeight: 90px
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: 500
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
  label-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.02em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-padding: 24px
  card-gap: 16px
  section-margin: 40px
  glass-padding: 20px
components:
  glass-card-standard:
    backgroundColor: rgba(255, 255, 255, 0.1)
    textColor: "{colors.primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.glass-padding}"
  glass-card-elevated:
    backgroundColor: rgba(255, 255, 255, 0.2)
    textColor: "{colors.primary}"
    rounded: "{rounded.xl}"
    padding: "{spacing.glass-padding}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.xl}"
    height: 48px
    padding: 0 24px
  button-ghost:
    backgroundColor: rgba(255, 255, 255, 0.05)
    textColor: "{colors.primary}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.xl}"
  input-field:
    backgroundColor: rgba(255, 255, 255, 0.1)
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 20px
    height: 48px
  weather-display-large:
    textColor: "{colors.primary}"
    typography: "{typography.display-lg}"
  metric-label:
    textColor: "{colors.on-surface-variant}"
    typography: "{typography.label-sm}"
  list-item-interactive:
    backgroundColor: transparent
    rounded: "{rounded.md}"
    padding: 12px
  list-item-interactive-hover:
    backgroundColor: rgba(255, 255, 255, 0.1)
---

## Brand & Style

そらガラス is a weather companion whose design system follows the Atmospheric Glass language published by Google Labs: a high-fidelity glassmorphism aesthetic that evokes clarity, depth, and calm. The brand personality is ethereal yet functional. Complex weather data becomes a serene visual experience, presented as frosted crystalline lenses floating over a living sky.

The interface follows a vibrant-minimalist approach. The background provides the energy through a multi-colored gradient sky, while the interface elements act as frosted glass that focuses attention on the readings that matter.

## Colors

The color strategy prioritizes luminosity and contrast. Because the background is a vibrant, multi-colored composition, interface components use a monochromatic white palette with varying alpha channels to maintain legibility.

- **Primary Canvas:** A multi-stop gradient sky of Deep Blue (#1E3A8A), Vivid Purple (#7E22CE), and Soft Pink (#DB2777) over the base surface (#0b1326). The canvas shifts hue with the time of day: dawn warms the pink stop, night deepens the blue.
- **Surface Alpha:** Component backgrounds are never solid. They range from rgba(255, 255, 255, 0.1) for secondary depth to 0.2 for primary interaction areas.
- **Accents:** Semantic colors for conditions (Warning Yellow, Rain Blue) are applied with high saturation but low opacity fills, so the glass effect survives.
- **Text:** Strictly white (#FFFFFF) or high-tint silver (#E2E8F0) to keep WCAG AA contrast against the vibrant background.

## Typography

Inter carries the whole system for its neutral, geometric clarity against the organic blurred background. Three sizes serve the body of the page (headline-md 24px, body-md 16px, label-sm 13px); the display size (84px) is reserved for the current temperature and the page headline.

- **Hierarchy:** The temperature reading is the focal point of the first screen, set in display-lg with tabular numerals.
- **Legibility:** On frosted glass, font weight rises one tier (Medium instead of Regular) to counteract background blur.
- **Treatment:** Small labels may carry a subtle text shadow (0 2px 4px rgba(0, 0, 0, 0.15)) so they hold against lighter areas of the gradient.

## Layout & Spacing

Elements group into glass containers that float within the safe areas of the viewport.

- **Rhythm:** An 8px base grid governs all dimensions.
- **Grouping:** Related metrics (humidity, wind, UV index) sit in a grid with 16px gaps, arranged asymmetrically so the page never reads as identical card rows.
- **Negative Space:** Outer margins of 24px or more keep the vibrant background visible and reinforce the floating feel.

## Elevation & Depth

Depth comes from the physics of light and refraction, not from darkness.

- **The Glass Stack:** Level 1 is the dynamic gradient background with a slight grain texture. Level 2 (standard card) uses backdrop blur 20px at alpha 0.1. Level 3 (elevated) uses blur 40px at alpha 0.2.
- **Edge Definition:** Every glass surface has a 1px solid border at rgba(255, 255, 255, 0.2). A secondary inner shine on the top and left edges can simulate a light source.
- **Shadows:** Extremely soft, spread shadows (0 8px 32px rgba(0, 0, 0, 0.1)) separate layers without making the interface feel heavy.

## Shapes

The shape language is organic and approachable, complementing the fluid background.

- **Cards:** 1rem (16px) radius for standard metric cards.
- **Action Elements:** Buttons and the time-of-day switch use 1.5rem (24px) for a soft, tactile feel.
- **Icons:** Line-based with rounded caps at 2px stroke width, matching the container border weights.

## Components

### Glass Containers

Standard cards use 20px blur for general metrics; elevated cards use 40px blur and higher opacity to sit physically higher in the stack. Every glass element carries the 1px white border that simulates light refraction on its edges.

### Action Elements

The primary button is solid white for maximum contrast. Ghost buttons keep backdrop filters so they stay integrated with the atmospheric background. Time-of-day selection uses a connected segmented control, not a row of separate buttons.

### Inputs & Interaction

Interactive list items and inputs use subtle hover states and light blurs rather than solid color changes, preserving the crystalline transparency of the interface.

### Motion

Time-of-day changes cross-fade through a view transition so the sky itself appears to change. Sections reveal on scroll with a scroll-driven animation. Both stop entirely under prefers-reduced-motion.
