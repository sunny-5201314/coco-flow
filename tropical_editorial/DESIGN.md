---
name: Tropical Editorial
colors:
  surface: '#f9f9f6'
  surface-dim: '#dadad7'
  surface-bright: '#f9f9f6'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f4f1'
  surface-container: '#eeeeeb'
  surface-container-high: '#e8e8e5'
  surface-container-highest: '#e2e3e0'
  on-surface: '#1a1c1b'
  on-surface-variant: '#414945'
  inverse-surface: '#2f312f'
  inverse-on-surface: '#f1f1ee'
  outline: '#717975'
  outline-variant: '#c0c8c3'
  surface-tint: '#3b6758'
  primary: '#00241a'
  on-primary: '#ffffff'
  primary-container: '#0b3b2e'
  on-primary-container: '#78a694'
  inverse-primary: '#a2d0be'
  secondary: '#625e55'
  on-secondary: '#ffffff'
  secondary-container: '#e9e2d6'
  on-secondary-container: '#69645b'
  tertiary: '#2a1d00'
  on-tertiary: '#ffffff'
  tertiary-container: '#443100'
  on-tertiary-container: '#bd9740'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#bdedda'
  primary-fixed-dim: '#a2d0be'
  on-primary-fixed: '#002117'
  on-primary-fixed-variant: '#224e41'
  secondary-fixed: '#e9e2d6'
  secondary-fixed-dim: '#cdc6ba'
  on-secondary-fixed: '#1e1b14'
  on-secondary-fixed-variant: '#4a463e'
  tertiary-fixed: '#ffdf9e'
  tertiary-fixed-dim: '#ebc165'
  on-tertiary-fixed: '#261a00'
  on-tertiary-fixed-variant: '#5b4300'
  background: '#f9f9f6'
  on-background: '#1a1c1b'
  surface-variant: '#e2e3e0'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: DM Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.7'
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: DM Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 32px
  margin-desktop: 80px
  margin-mobile: 20px
  section-gap: 120px
---

## Brand & Style
The design system embodies "Nature-Tech"—a fusion of raw, organic luxury and high-precision engineering. It targets a sophisticated global audience that values sustainability as much as premium performance. The visual language is inspired by the tactile quality of a coconut shell, the fluidity of coconut water, and the structured elegance of high-end apothecary branding.

The style is primarily **Minimalist** with **Editorial** flair, utilizing **Glassmorphism** to represent the translucency of water and **High-Contrast** layouts to evoke Tesla-like storytelling. It balances the warmth of a tropical sun with the cool, calculated precision of a modern tech interface. Use generous whitespace to allow high-resolution product photography to breathe, creating an immersive, cinematic experience.

## Colors
The palette is rooted in the natural lifecycle of the coconut. 

- **Primary (Deep Coconut Green):** Used for typography, deep-tinted backgrounds, and primary brand moments.
- **Secondary (Coconut Cream):** The foundational canvas color. It provides a warmer, more premium feel than pure white, reminiscent of high-end paper or coconut milk.
- **Tertiary (Premium Gold):** Reserved exclusively for luxury emphasis, interactive states, and call-to-action elements.
- **Neutrals:** **Coconut White** is used for card surfaces and elevated layers to create a subtle "lift" against the Cream background.

Avoid using pure black; use the Deep Coconut Green for all high-contrast text to maintain a cohesive, organic atmosphere.

## Typography
Typography is the primary driver of the "Editorial" feel. 

- **Headlines:** Use **Playfair Display** with tight line-heights and negative letter-spacing for a cinematic, authoritative presence. Large display sizes should be used sparingly for impact.
- **Body:** **DM Sans** provides a clean, neutral contrast. Increase line-height to 1.6 or 1.7 to enhance readability and evoke a sense of spaciousness.
- **Labels:** Use uppercase for labels and small buttons with increased letter-spacing to provide a modern, technical counterpoint to the romanticism of the serif headlines.

## Layout & Spacing
This design system utilizes a **Fixed Grid** model for desktop to ensure editorial precision, transitioning to a fluid model for smaller breakpoints.

- **Grid:** 12-columns on desktop, 4-columns on mobile.
- **Margins:** Excessive margins (80px+) are encouraged on desktop to create a gallery-like feeling.
- **Section Gaps:** Use large vertical gaps (120px+) between major content blocks to force the user to focus on one story at a time.
- **Alignment:** Mix centered "hero" typography with asymmetrical product grids to create visual interest and a "Tesla-style" storytelling flow.

## Elevation & Depth
Depth is handled through **Tonal Layers** and **Subtle Glassmorphism** rather than traditional heavy shadows.

- **Surface Levels:** The base layer is **Coconut Cream**. Elevated cards use **Coconut White**.
- **Shadows:** When necessary, use extremely diffused, low-opacity shadows tinted with the primary green (e.g., `rgba(11, 59, 46, 0.04)`). 
- **Glassmorphism:** Use for floating navigation bars or overlaying content on image backgrounds. Apply a 20px backdrop blur with a semi-transparent **Coconut White** fill (80% opacity).
- **Outlines:** Use thin (1px) borders in **Warm Sand** or **Palm Leaf Green** at 20% opacity for interactive elements to maintain a precise, technical feel.

## Shapes
The shape language combines the organic nature of the product with the precision of the brand.

- **Containers:** Apply **0.5rem (8px)** corner radii to standard components like inputs and small buttons.
- **Feature Elements:** Use **1.5rem (24px)** or fully rounded corners for "Organic" elements like large image containers or decorative call-outs to mimic the curve of a palm leaf or coconut.
- **Grid Alignment:** Despite rounded corners, all elements must align strictly to the 8px baseline and column grid to maintain the "Tech" half of the brand identity.

## Components
- **Buttons:** Primary buttons use the **Premium Gold** background with **Deep Coconut Green** text. They should feel weighty and substantial. Secondary buttons use a ghost style with a **Deep Coconut Green** border.
- **Cards:** Product cards should be minimal—high-quality imagery on a **Coconut White** surface with a subtle hover transition that shifts the elevation or expands the image slightly.
- **Input Fields:** Use "Floating Label" fields with a single bottom-border in **Earth Brown** for a minimalist, Aesop-inspired aesthetic. On focus, the border transitions to **Premium Gold**.
- **Cinematic Heroes:** Full-bleed imagery with centered **Display-LG** typography. Use a slight darkening gradient at the bottom of the image to ensure text legibility.
- **Multi-step Forms:** Use a centered, narrow layout with a progress bar in **Palm Leaf Green**. Each step should fade in smoothly to maintain the fluid brand experience.
- **Chips:** Small, pill-shaped tags in **Warm Sand** with **Earth Brown** text, used for product attributes (e.g., "Organic," "Cold-Pressed").