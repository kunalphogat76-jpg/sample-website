---
name: Editorial Minimalist Portfolio
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#4c4546'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f1f1'
  outline: '#7e7576'
  outline-variant: '#cfc4c5'
  surface-tint: '#5e5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1b1b1b'
  on-primary-container: '#848484'
  inverse-primary: '#c6c6c6'
  secondary: '#755b00'
  on-secondary: '#ffffff'
  secondary-container: '#fed977'
  on-secondary-container: '#785d00'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1a1c1c'
  on-tertiary-container: '#838484'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#ffe08f'
  secondary-fixed-dim: '#e6c364'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#584400'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: ebGaramond
    fontSize: 72px
    fontWeight: '400'
    lineHeight: 80px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: ebGaramond
    fontSize: 48px
    fontWeight: '400'
    lineHeight: 52px
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: ebGaramond
    fontSize: 40px
    fontWeight: '400'
    lineHeight: 48px
  headline-lg-mobile:
    fontFamily: ebGaramond
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 40px
  headline-md:
    fontFamily: ebGaramond
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  body-lg:
    fontFamily: inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1em
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  divider-weight: 1px
---

## Brand & Style
The design system focuses on an editorial, high-fashion approach to professional portfolios. It prioritizes clarity, intellectual rigor, and an uncompromising commitment to minimalist principles. The aesthetic is "Gallery Modern"—evoking the feeling of a high-end art exhibition where the content is the singular focus.

The visual language rejects modern UI trends like rounded corners, shadows, and blurs in favor of a rigid, grid-based structure and sharp geometric precision. The emotional response should be one of sophisticated authority, quiet confidence, and timelessness.

## Colors
The palette is strictly limited to ensure high contrast and a premium feel.

- **Primary:** Black (#000000). Used for all primary text, heavy strokes, and core structural elements.
- **Secondary (Accent):** Champagne Gold (#C9A84C). Used sparingly for interactive cues, horizontal dividers, and emphasis. It provides a warm, luxury counterpoint to the starkness of the black and white.
- **Background:** White (#FFFFFF). The dominant surface color to maximize whitespace and "breathing room."
- **Functional Neutral:** Soft Gray (#F4F4F4). Used exclusively for subtle background shifts in hover states or secondary UI elements where pure white would lack sufficient definition.

## Typography
The typographic hierarchy relies on the tension between the classical elegance of **EB Garamond** and the utilitarian precision of **Inter**.

- **Headlines:** Use EB Garamond for all display and heading levels. Tighten letter-spacing slightly for larger sizes to maintain a dense, editorial look.
- **Body:** Use Inter for readability. The line height is intentionally generous to prevent dense blocks of text from feeling overwhelming.
- **Labels:** Use Inter in uppercase with increased letter-spacing for category labels, navigation items, and metadata. This creates a clear distinction between narrative content and interface signposts.

## Layout & Spacing
The layout follows a **Fixed Grid** system for desktop and a **Fluid** model for mobile.

- **Grid:** Use a 12-column grid on desktop. Large amounts of whitespace (columns left empty) are encouraged to frame the content.
- **Dividers:** Use thin, 1px horizontal lines in Champagne Gold (#C9A84C) to separate major sections. These lines should span the full width of the container.
- **Rhythm:** Vertical rhythm is built on multiples of 8px. Large sections should be separated by significant padding (minimum 128px on desktop) to enforce the minimalist aesthetic.
- **Alignment:** Consistent left-alignment for all text. Avoid centering elements unless they are standalone hero statements.

## Elevation & Depth
This design system is strictly **Flat**. Depth is communicated through color contrast and hierarchy rather than physical metaphors.

- **No Shadows:** Shadows are strictly prohibited.
- **Tonal Layers:** High-contrast layering is the primary method of separation. A Black surface may be used for a footer or header to create a stark "block" effect against the white background.
- **Outlines:** Use 1px black borders for interactive components or cards that require containment. Do not use blurs or frosted effects.

## Shapes
Every element in this design system utilizes **Sharp (0px)** corners. This includes buttons, image containers, input fields, and tags. The sharp geometry reinforces the architectural, professional nature of the portfolio.

## Components

### Buttons
Buttons are rectangular with 0px border radius. 
- **Primary:** Black background with White Inter text (uppercase). No border.
- **Secondary:** White background with Black Inter text and a 1px Black border.
- **Tertiary/Ghost:** Text only with a 1px Champagne Gold underline that expands on hover.

### Input Fields
Inputs consist of a 1px Black bottom-border only (minimalist style). The label sits above in `label-caps`. On focus, the bottom border changes to Champagne Gold.

### Cards
Cards are defined by a 1px Black border or a subtle Gray (#F4F4F4) background fill. No shadows. Content within cards should have generous internal padding (at least 32px).

### Section Dividers
A 1px horizontal rule in Champagne Gold (#C9A84C). These are used to break up long-form case studies or separate the navigation from the hero area.

### Chips/Tags
Small rectangular boxes with 1px Black borders. Text is `label-caps` in Inter. Background is always transparent or White.

### Lists
Lists should be clean with no bullets. Use the Champagne Gold 1px divider between list items to maintain the editorial structure.