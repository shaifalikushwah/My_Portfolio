---
name: Data Synthesis Modern
colors:
  surface: '#0c1324'
  surface-dim: '#0c1324'
  surface-bright: '#33394c'
  surface-container-lowest: '#070d1f'
  surface-container-low: '#151b2d'
  surface-container: '#191f31'
  surface-container-high: '#23293c'
  surface-container-highest: '#2e3447'
  on-surface: '#dce1fb'
  on-surface-variant: '#bbc9cd'
  inverse-surface: '#dce1fb'
  inverse-on-surface: '#2a3043'
  outline: '#859397'
  outline-variant: '#3c494c'
  surface-tint: '#2fd9f4'
  primary: '#8aebff'
  on-primary: '#00363e'
  primary-container: '#22d3ee'
  on-primary-container: '#005763'
  inverse-primary: '#006877'
  secondary: '#adc6ff'
  on-secondary: '#002e6a'
  secondary-container: '#0566d9'
  on-secondary-container: '#e6ecff'
  tertiary: '#ecd3ff'
  on-tertiary: '#490080'
  tertiary-container: '#d9b0ff'
  on-tertiary-container: '#7300c5'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#a2eeff'
  primary-fixed-dim: '#2fd9f4'
  on-primary-fixed: '#001f25'
  on-primary-fixed-variant: '#004e5a'
  secondary-fixed: '#d8e2ff'
  secondary-fixed-dim: '#adc6ff'
  on-secondary-fixed: '#001a42'
  on-secondary-fixed-variant: '#004395'
  tertiary-fixed: '#f0dbff'
  tertiary-fixed-dim: '#ddb8ff'
  on-tertiary-fixed: '#2c0051'
  on-tertiary-fixed-variant: '#6800b4'
  background: '#0c1324'
  on-background: '#dce1fb'
  surface-variant: '#2e3447'
  surface-deep: '#0f172a'
  surface-mid: '#1e293b'
  text-primary: '#ffffff'
  text-secondary: '#bfdbfe'
  text-muted: '#93c5fd'
  border-glow: rgba(59, 130, 246, 0.2)
typography:
  display-hero:
    fontFamily: Hanken Grotesk
    fontSize: 60px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-hero-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 36px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.05em
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  container-max: 1152px
  gutter: 32px
  section-gap-lg: 120px
  section-gap-md: 80px
  element-gap: 24px
  inner-padding: 32px
---

## Brand & Style

The design system is engineered for a Data Science Engineer & Analyst, prioritizing a narrative of technical mastery, precision, and futuristic innovation. The brand personality is "Modern Professional Tech"—an intersection of academic rigor and high-performance engineering.

The visual style is a sophisticated blend of **Glassmorphism** and **Corporate Modernism**. It leverages deep-space backgrounds and translucent surfaces to create a sense of infinite depth, echoing the vastness of data. The emotional response should be one of trust in the user's analytical depth, sparked by vibrant "data-energy" accents (cyan and teal) that highlight key insights and calls to action. The aesthetic maintains professionalism through clean lines and generous whitespace, ensuring the complex technical content remains the focal point.

## Colors

This design system utilizes a "Deep Space" palette. The core background is a rich, near-black slate (`#020617`), which provides a high-contrast foundation for vibrant neon accents. 

- **Primary (Cyan)**: Reserved for interactive highlights, data points, and brand iconography.
- **Secondary (Blue)**: Used for structural accents, gradients, and supporting visual hierarchy.
- **Tertiary (Purple)**: A specialized accent used sparingly in gradients to add "tech-luxe" depth.
- **Surface Strategy**: UI surfaces use a layered slate hierarchy. Content cards sit on `surface-deep` backgrounds with subtle `border-glow` outlines to simulate etched glass. 
- **Typography**: Pure white is used exclusively for primary headings, while secondary blue-grays handle body text to reduce visual fatigue in dark mode.

## Typography

The typography strategy balances modern clean-room aesthetics with technical precision. 

- **Headlines**: Hanken Grotesk provides a sharp, contemporary feel that communicates professional modernism. Tight letter-spacing on display sizes ensures a high-fidelity, "designed" look.
- **Body**: Inter is selected for its exceptional legibility on digital screens, particularly in dark mode environments. It handles dense technical descriptions with ease.
- **Technical Metadata**: JetBrains Mono is used for labels, skill tags, and small data-driven details. This monospaced font explicitly signals the user's background in engineering and code.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy on desktop to maintain "editorial tech" control, transitioning to a fluid model on smaller devices.

- **Grid System**: A 12-column grid with wide 32px gutters creates a spacious, breathable layout. 
- **Sectioning**: Substantial vertical spacing (`section-gap-lg`) is used between major portfolio areas (Hero, Projects, Experience) to emphasize the "Modern Professional" desire for clarity and focus.
- **Responsive Behavior**: 
  - **Desktop (1024px+)**: Content is centered within the 1152px container. 
  - **Tablet (768px - 1023px)**: Margins shrink to 40px; multi-column grids (like projects) reflow from 3 to 2 columns.
  - **Mobile (< 768px)**: Single column stack. Padding reduces to 20px. Display typography scales down significantly to maintain readability.

## Elevation & Depth

This design system avoids traditional drop shadows, which can appear muddy in dark themes. Instead, depth is achieved through **Tonal Layering** and **Luminous Depth**:

- **Layer 0 (Background)**: The base `#020617` slate.
- **Layer 1 (Cards/Containers)**: Semi-transparent surfaces using `#0f172a` at 60% opacity with a `backdrop-blur` of 12px. This creates a "frosted glass" effect over background gradients.
- **Outlines**: Surfaces are defined by 1px "ghost borders"—low-opacity cyan or blue outlines (`border-glow`).
- **Glows**: Interactive elements use "luminous shadows." Instead of black shadows, use a diffused blur of the accent color (e.g., `0px 0px 20px rgba(34, 211, 238, 0.3)`) to simulate light emission from the component.

## Shapes

The shape language is "Softly Technical." 

- **Standard Radius**: Most containers and cards use a 0.5rem (8px) radius. This provides a professional balance—not as harsh as sharp 90-degree angles, but more structured than fully rounded "consumer" apps.
- **Large Radius**: Elements like the profile photo container and decorative background blurs use 1.5rem (24px) to create a softer visual focal point.
- **Interactive Pills**: Small tags, such as technology skills or status indicators, use pill shapes (rounded-full) to differentiate them from structural layout blocks.

## Components

### Buttons
- **Primary**: A vibrant gradient from `cyan-500` to `blue-600`. On hover, the button scales slightly (105%) and gains a cyan outer glow.
- **Secondary (Ghost)**: Transparent background with a 2px `cyan-400` border. Text in white.

### Cards (Project/Experience)
- **Style**: Semi-transparent slate background with `backdrop-blur-md`.
- **Interaction**: Upon hover, the 1px border opacity increases, and a subtle gradient "aura" appears behind the card to lift it from the background.

### Input Fields
- **Style**: Darker slate background with a 1px `blue-500/20` border. 
- **Focus State**: The border transitions to solid `cyan-400` with a subtle inner glow.

### Chips / Skill Tags
- **Style**: Small, pill-shaped containers.
- **Typography**: Uses `label-mono` to emphasize technicality.
- **Color**: Low-opacity blue background with high-opacity blue text.

### Navigation
- **Style**: Sticky top bar. Transitions from transparent to a blurred slate background once the user scrolls 50px.
- **Links**: White text that shifts to `cyan-400` on hover with a small animated underline.