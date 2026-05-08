---
name: Swiss Engineering Precision
colors:
  surface: '#061423'
  surface-dim: '#061423'
  surface-bright: '#2d3a4a'
  surface-container-lowest: '#020f1e'
  surface-container-low: '#0f1c2c'
  surface-container: '#132030'
  surface-container-high: '#1e2b3b'
  surface-container-highest: '#283646'
  on-surface: '#d6e4f9'
  on-surface-variant: '#c3c6d7'
  inverse-surface: '#d6e4f9'
  inverse-on-surface: '#243141'
  outline: '#8d90a0'
  outline-variant: '#434655'
  surface-tint: '#b4c5ff'
  primary: '#b4c5ff'
  on-primary: '#002a78'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#0053db'
  secondary: '#96ceeb'
  on-secondary: '#003547'
  secondary-container: '#094f67'
  on-secondary-container: '#88c0dc'
  tertiary: '#81dc5a'
  on-tertiary: '#0f3900'
  tertiary-container: '#2b7e00'
  on-tertiary-container: '#ceffb2'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#bfe8ff'
  secondary-fixed-dim: '#96ceeb'
  on-secondary-fixed: '#001f2b'
  on-secondary-fixed-variant: '#044d65'
  tertiary-fixed: '#9cf973'
  tertiary-fixed-dim: '#81dc5a'
  on-tertiary-fixed: '#062100'
  on-tertiary-fixed-variant: '#195200'
  background: '#061423'
  on-background: '#d6e4f9'
  surface-variant: '#283646'
typography:
  headline-xl:
    fontFamily: metropolis
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: metropolis
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: metropolis
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.3'
  body-lg:
    fontFamily: inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: jetbrainsMono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.1em
  stats-lg:
    fontFamily: metropolis
    fontSize: 40px
    fontWeight: '900'
    lineHeight: '1.0'
spacing:
  base: 8px
  grid-gutter: 24px
  section-padding: 80px
  container-max: 1280px
  blueprint-increment: 40px
---

## Brand & Style

This design system embodies the "Swiss Corporate" aesthetic—defined by mathematical precision, rigorous alignment, and high-contrast clarity. It is designed for an industrial HVAC and piping leader, communicating reliability through structural integrity and engineering-grade details.

The visual style is **Modern Corporate** with **Technical Minimalism**. It utilizes subtle 1px grid lines (reminiscent of architectural drafting paper) and blueprint-inspired decorative elements to ground the UI in the physical world of industrial construction. The interface prioritizes legibility and functional hierarchy, evoking an emotional response of trust, expertise, and cold-room efficiency. Use a combination of deep navy backgrounds and crisp light-gray sections to delineate between "Operational" (dark) and "Informational" (light) spaces.

## Colors

The palette is anchored by a sophisticated **Deep Navy (#0d1b2a)** which serves as the primary canvas for the dark mode experience. The **Electric Blue (#2563eb)** acts as a high-visibility accent, reserved for primary calls to action and critical interactive states.

To maintain brand continuity with the source material, **#004B63** is utilized for secondary depth layers, while **#7ED957 (Success Green)** is used sparingly to indicate "System Go" status or eco-friendly HVAC solutions. Light gray **(#f1f5f9)** is the essential "Section Break" color, used for high-contrast documentation or content-heavy areas where black text is required for maximum legibility.

## Typography

Typography is treated as a structural component. **Metropolis** provides the geometric, bold foundation for headings, reflecting the sturdy nature of industrial piping. **Inter** is the workhorse for body content, selected for its neutral, utilitarian clarity and exceptional readability at all scales.

A third font, **JetBrains Mono**, is introduced for labels, technical specifications, and "metadata" (such as pipe diameters or temperature ranges). This monospaced font reinforces the engineering/blueprint aesthetic. Headlines should utilize tight letter-spacing and heavy weights to create "blocks" of text that align perfectly with the grid system.

## Layout & Spacing

The layout follows a **Rigid 12-Column Fixed Grid**. The system relies on an 8px base unit for all internal component spacing, while section headers and decorative elements align to a larger "Blueprint Increment" of 40px.

Visual structure is reinforced by **Subtle Grid Lines**: 1px borders in `#ffffff10` (on dark) or `#00000010` (on light) should occasionally extend beyond container boundaries to simulate a drafting board. Margins are generous to ensure a premium, organized feel, avoiding the cluttered look of many industrial websites.

## Elevation & Depth

Depth is conveyed through **Tonal Layering** rather than traditional shadows. This design system avoids soft, organic blurs in favor of "hard" structural stacking:

1.  **Base Level:** Deep Navy (#0d1b2a).
2.  **Raised Level:** Surface layers using #004B63 with 1px solid borders in the accent Electric Blue.
3.  **Technical Overlay:** Blueprint-style elements (crosshairs, coordinate markers) sit on the highest z-index but with low opacity (15-20%).

If a shadow must be used, it should be a "hard" 2px or 4px offset shadow with 100% opacity, creating a "Step-Up" effect common in technical diagrams.

## Shapes

To mirror the precision of industrial piping and Swiss design, the shape language is **Sharp (0px)**. All containers, buttons, and input fields must have perfectly square corners. 

The only exception to the "sharp" rule is for circular elements representing pipe cross-sections or gauge dials. The use of square shapes communicates a "no-nonsense," robust construction standard.

## Components

### Buttons
Primary buttons use the Electric Blue background with white bold caps text. Secondary buttons are "Ghost" style with a 1px white border. All buttons have 0px corner radius and a subtle hover effect that increases the border thickness to 2px, simulating a mechanical "lock-in."

### Input Fields
Fields feature a dark background with a bottom-only border (1px white). Upon focus, the bottom border turns Electric Blue and a technical "coordinate" label (e.g., [REF-01]) appears in JetBrains Mono above the field.

### Cards & Industrial Modules
Cards are defined by their borders rather than their background color. Use a 1px border on all sides. Decorative "L-shaped" corner brackets should be used on the four corners of featured cards to mimic blueprint callouts.

### Data Displays (Gauges & Specs)
Technical specifications should always be displayed in JetBrains Mono. Use progress bars that are segmented (stepped) rather than smooth, reinforcing a digital-mechanical interface.

### Section Dividers
Replace standard horizontal rules with a thin line that includes a "coordinate marker" (e.g., 47.3769° N) or a small technical icon to maintain the engineering narrative.