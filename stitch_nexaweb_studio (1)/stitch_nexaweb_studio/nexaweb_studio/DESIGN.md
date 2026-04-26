---
name: NexaWeb Studio
colors:
  surface: '#111415'
  surface-dim: '#111415'
  surface-bright: '#373a3b'
  surface-container-lowest: '#0c0f10'
  surface-container-low: '#191c1d'
  surface-container: '#1d2021'
  surface-container-high: '#282a2b'
  surface-container-highest: '#323536'
  on-surface: '#e1e3e4'
  on-surface-variant: '#baccb0'
  inverse-surface: '#e1e3e4'
  inverse-on-surface: '#2e3132'
  outline: '#85967c'
  outline-variant: '#3c4b35'
  surface-tint: '#2ae500'
  primary: '#efffe3'
  on-primary: '#053900'
  primary-container: '#39ff14'
  on-primary-container: '#107100'
  inverse-primary: '#106e00'
  secondary: '#c6c6c6'
  on-secondary: '#303030'
  secondary-container: '#474747'
  on-secondary-container: '#b5b5b5'
  tertiary: '#fdf9f9'
  on-tertiary: '#313030'
  tertiary-container: '#e0dddc'
  on-tertiary-container: '#626161'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#79ff5b'
  primary-fixed-dim: '#2ae500'
  on-primary-fixed: '#022100'
  on-primary-fixed-variant: '#095300'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c6'
  on-secondary-fixed: '#1b1b1b'
  on-secondary-fixed-variant: '#474747'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474746'
  background: '#111415'
  on-background: '#e1e3e4'
  surface-variant: '#323536'
typography:
  display-xl:
    fontFamily: Space Grotesk
    fontSize: 72px
    fontWeight: '700'
    lineHeight: 80px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin: 32px
  unit-xs: 4px
  unit-sm: 8px
  unit-md: 16px
  unit-lg: 32px
  unit-xl: 64px
---

## Brand & Style
This design system is engineered for a high-performance web development agency that bridges the gap between technical precision and creative disruption. The brand personality is authoritative yet innovative, aiming to evoke a sense of "the future of the web." 

The design style is a sophisticated blend of **Minimalism** and **Glassmorphism**. It utilizes a deep monochromatic base to allow vibrant neon accents to command attention, driving user conversion through high-contrast visual cues. The aesthetic is clean and futuristic, favoring structured layouts over organic chaos.

## Colors
The palette is centered on a "Midnight Neon" theme. The primary color (#39FF14) is used exclusively for calls-to-action, highlights, and active states to maintain high conversion utility. 

- **Primary:** Neon Green (#39FF14) for high-impact elements.
- **Background:** Pure Black (#000000) for deep contrast and energy efficiency on OLED displays.
- **Surface:** Dark Gray (#1A1A1A) for card backgrounds and elevated containers.
- **Text:** White (#FFFFFF) and Light Gray (#9CA3AF) for hierarchical readability.
- **Accents:** Linear gradients transitioning from #39FF14 to a darker emerald (#00A300) are used for subtle depth.

## Typography
The typography strategy pairs **Space Grotesk** for headings and labels with **Inter** for body copy. Space Grotesk provides a technical, geometric edge that reinforces the futuristic aesthetic, while Inter ensures maximum readability for long-form case studies and service descriptions. Use high-weight headings (600+) for section titles to create a strong visual anchor against the dark background.

## Layout & Spacing
This design system utilizes a **Fixed Grid** model for desktop (12 columns) and a fluid model for mobile (4 columns). The rhythm is based on an 8px base unit to ensure mathematical harmony. 

Large vertical gaps (unit-xl) are encouraged between sections to maintain a minimal, premium feel. Content should be grouped within clear containers, but the use of "white space" (black space) is critical for directing the eye toward the Neon Green conversion points.

## Elevation & Depth
Depth is achieved through **Glassmorphism** and **Glows** rather than traditional shadows. 

1.  **Background Blurs:** Surfaces should use a 10-20% opacity white or primary color fill with a `backdrop-filter: blur(12px)`.
2.  **Glowing Borders:** Elevated cards use a 1px semi-transparent border. Active states or featured cards use a "neon glow" — a 1px border of #39FF14 with a matching `box-shadow: 0 0 15px rgba(57, 255, 20, 0.3)`.
3.  **Tonal Layers:** Deep surfaces use #000000, while elevated cards use #1A1A1A.

## Shapes
The design system employs a **Soft** shape language. This prevents the UI from feeling too aggressive while maintaining a professional, engineered look. Standard elements like input fields and small cards use a 0.25rem radius, while larger containers and hero sections use 0.75rem. Buttons are strictly rectangular with subtle 4px corner smoothing to maintain a high-tech vibe.

## Components
- **Buttons:** Primary buttons feature a solid #39FF14 background with black text. Secondary buttons are "Ghost" style with a neon border and a hover state that triggers a subtle outer glow.
- **Glass Cards:** Used for portfolio items and testimonials. These feature a 12px background blur, a 1px #FFFFFF10 border, and a 5% white fill.
- **Input Fields:** Dark #1A1A1A backgrounds with a 1px border. On focus, the border transitions to #39FF14 with a soft glow.
- **Chips/Badges:** Small, pill-shaped elements with a #39FF14 tint (10% opacity) and #39FF14 text, used for tech stacks (e.g., "React", "Next.js").
- **Portfolio Grid:** A clean masonry or strict grid layout with hover-triggered glass overlays that reveal project details.
- **Animations:** Transitions should be snappy (200-300ms) with `cubic-bezier(0.4, 0, 0.2, 1)`. Use "fade-in-up" effects for section entry to reinforce the smooth, futuristic feel.