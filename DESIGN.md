---
name: Rosa Sedosa
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e4e2e1'
  on-surface: '#1b1c1c'
  on-surface-variant: '#4c4548'
  inverse-surface: '#303030'
  inverse-on-surface: '#f3f0f0'
  outline: '#7d7578'
  outline-variant: '#cec4c7'
  surface-tint: '#645c5f'
  primary: '#645c5f'
  on-primary: '#ffffff'
  primary-container: '#fdf2f5'
  on-primary-container: '#756e70'
  inverse-primary: '#cec4c7'
  secondary: '#5d5f5f'
  on-secondary: '#ffffff'
  secondary-container: '#dfe0e0'
  on-secondary-container: '#616363'
  tertiary: '#735c00'
  on-tertiary: '#ffffff'
  tertiary-container: '#fff4de'
  on-tertiary-container: '#886c00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#eae0e3'
  primary-fixed-dim: '#cec4c7'
  on-primary-fixed: '#1f1a1d'
  on-primary-fixed-variant: '#4b4548'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c7'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#ffe088'
  tertiary-fixed-dim: '#e9c349'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#574500'
  background: '#fcf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e1'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  caption:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  section-gap: 80px
---

## Brand & Style

The design system is built for a premium beauty salon experience in Mexico, blending contemporary minimalism with editorial elegance. The brand personality is welcoming, sophisticated, and serene—evoking the feeling of a high-end spa sanctuary. It prioritizes clarity and breathing room to reflect cleanliness and professional care.

The visual style is **Minimalist / Editorial**. It avoids visual clutter and heavy effects in favor of perfect alignment, generous whitespace, and a high-contrast typographic hierarchy. The aesthetic is "Flat-Plus," relying on subtle tonal shifts rather than shadows or blurs to define structure. 

**Core Principles:**
- **Limpio:** Absolute clarity in every view.
- **Cálido:** Using soft pink tones to avoid a clinical feeling.
- **Profesional:** Precise execution of alignment and fine lines.

## Colors

The palette is anchored in softness and luxury.
- **Primary (#FDF2F5):** A delicate petal pink used for large background areas and subtle section containers.
- **Secondary (#FFFFFF):** Pure white used for content cards, inputs, and to provide maximum whitespace.
- **Accent (#D4AF37):** A muted soft gold used sparingly for calls to action, active states, and premium highlights.
- **Neutral (#2D2D2D):** A soft charcoal-black for text to ensure high legibility without the harshness of pure black.

Avoid any use of yellow, purple, or neon. Gradients are prohibited; use solid color blocks to maintain the flat aesthetic.

## Typography

This design system uses a classic serif-and-sans-serif pairing to establish an editorial feel.
- **Playfair Display:** Used for headlines and display titles. It conveys the "Vogue" aesthetic—sophisticated and authoritative. Use it with slightly tighter letter-spacing for large titles.
- **Montserrat:** Used for all functional text, body copy, and navigation labels. It provides a clean, geometric counterpoint to the serif headers. 

**Formatting:**
- Use "Sentence case" for headings.
- Use "UPPERCASE" with increased letter spacing for labels and small buttons to add a touch of luxury.
- Tone of voice: "Hola, hermosa. ¿Lista para tu transformación?" (Warm, professional Mexican Spanish).

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** on desktop (12 columns) and a **Fluid Grid** on mobile (4 columns). 

**Spacing Rhythm:**
- Use a strict 8px base unit.
- **Whitespace:** Be aggressive with padding. Content should never feel cramped. Use `section-gap` (80px+) between major homepage blocks to emphasize the minimalist aesthetic.
- **Alignment:** Centralize primary content for a more balanced, high-end look, or use asymmetrical layouts for editorial sections.

## Elevation & Depth

This design system rejects shadows and blurs. Depth is achieved entirely through **Tonal Layers** and **Fine Outlines**.

- **Level 0 (Base):** Primary Pink (#FDF2F5).
- **Level 1 (Surface):** Pure White (#FFFFFF) cards or sections.
- **Definition:** Use 1px solid borders in a slightly darker version of the primary pink (#F4E1E6) or the gold accent to define boundaries. 
- **Interaction:** No "lifting" effects on hover. Instead, use color fills or border-color transitions to indicate interactivity.

## Shapes

The shape language is **Soft** but structured. 
- **Buttons and Inputs:** Use a 0.25rem (4px) corner radius. This provides a subtle softness without losing the professional, clean-cut minimalist edge.
- **Featured Imagery:** Keep images sharp-edged (0px radius) to maintain the editorial look, or use a very subtle 8px radius for a friendlier feel in user-generated content sections.
- **Iconography:** Use "Hairline" or "Light" strokes (1px or 1.5px weight). Icons should be open and airy.

## Components

**Buttons:**
- **Primary:** Solid Gold (#D4AF37) with White text. No shadow. 4px radius.
- **Secondary:** Transparent with 1px Gold border. Text in Charcoal (#2D2D2D).
- **Text:** All-caps Montserrat, 14px, bold.

**Input Fields:**
- White background, 1px border (#F4E1E6). On focus, border changes to Gold. Label sits above in Montserrat 12px.

**Cards:**
- White background, no shadow. Use a 1px border (#F4E1E6). Generous internal padding (minimum 32px).

**Chips/Tags:**
- Light Pink background (#FDF2F5), text in Gold. Use for service categories like "Manicura" or "Faciales."

**Lists:**
- Use thin 1px horizontal dividers between items. Avoid bullets; use generous indentation or fine-line icons for list markers.

**Special Component: The "Editorial Feature":**
- A full-width section with a high-resolution image on one side and a Playfair Display headline with a "Learn More" link on the other. High whitespace around text.