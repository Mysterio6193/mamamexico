---
name: Mama Mexico Evolution
colors:
  surface: '#fff9e7'
  surface-dim: '#dfdac7'
  surface-bright: '#fff9e7'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f9f4e0'
  surface-container: '#f4eeda'
  surface-container-high: '#eee8d5'
  surface-container-highest: '#e8e2cf'
  on-surface: '#1e1c10'
  on-surface-variant: '#56423e'
  inverse-surface: '#333124'
  inverse-on-surface: '#f7f1dd'
  outline: '#89726d'
  outline-variant: '#ddc0ba'
  surface-tint: '#9f402d'
  primary: '#9f402d'
  on-primary: '#ffffff'
  primary-container: '#e2725b'
  on-primary-container: '#5a0d02'
  inverse-primary: '#ffb4a5'
  secondary: '#506600'
  on-secondary: '#ffffff'
  secondary-container: '#c1f100'
  on-secondary-container: '#546b00'
  tertiary: '#ba005b'
  on-tertiary: '#ffffff'
  tertiary-container: '#ff508f'
  on-tertiary-container: '#5c002a'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad3'
  primary-fixed-dim: '#ffb4a5'
  on-primary-fixed: '#3e0500'
  on-primary-fixed-variant: '#802918'
  secondary-fixed: '#c3f400'
  secondary-fixed-dim: '#abd600'
  on-secondary-fixed: '#161e00'
  on-secondary-fixed-variant: '#3c4d00'
  tertiary-fixed: '#ffd9e1'
  tertiary-fixed-dim: '#ffb1c4'
  on-tertiary-fixed: '#3f001a'
  on-tertiary-fixed-variant: '#8f0044'
  background: '#fff9e7'
  on-background: '#1e1c10'
  surface-variant: '#e8e2cf'
typography:
  display-xl:
    fontFamily: Epilogue
    fontSize: 80px
    fontWeight: '900'
    lineHeight: '1.0'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Epilogue
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
  headline-md:
    fontFamily: Epilogue
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '500'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-bold:
    fontFamily: Spline Sans
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  gutter: 24px
  margin-safe: 32px
  offset-sm: 4px
  offset-md: 8px
---

## Brand & Style

This design system captures a "Neo-Groovy" energy, blending 1970s psychedelic maximalism with modern digital precision. The brand personality is unapologetically loud, festive, and high-energy, designed to evoke the sensory explosion of a bustling Mexican cantina. It targets a culturally curious, Gen-Z and Millennial audience that values authenticity paired with an eccentric, "Instagrammable" aesthetic.

The visual style is **High-Contrast / Bold**, borrowing elements from **Brutalism**—specifically its use of heavy strokes and raw layouts—but softening the edges with organic, fluid movements. The interface should feel like a living, breathing poster: vibrating with color, full of movement, and intentionally breaking the "grid" to create a sense of handcrafted joy.

## Colors

The palette is a high-octane reimagining of traditional earth tones. **Terracotta** serves as the grounding force, used for primary actions and structural identity. **Electric Lime** and **Bright Pink** act as "vibrancy triggers," used to draw immediate attention to conversions and celebratory micro-interactions.

The background is a warm **Cream (#FFF9E5)** rather than a pure white, providing a vintage, paper-like quality that reduces eye strain against the high-saturation accents. We use a deep **Espresso (#2D1B14)** for typography and borders instead of true black to maintain the warmth of the 70s color story while ensuring AAA accessibility standards for readability.

## Typography

The typography strategy relies on the tension between the geometric, editorial weight of **Epilogue** and the friendly clarity of **Plus Jakarta Sans**. 

Display and Headline levels use **Epilogue** in its heaviest weights (800-900) to mimic the chunky, hand-set woodblock type of vintage festival posters. Tight kerning and leading are encouraged for large-scale type to create a "wall of text" impact. For long-form content and menus, **Plus Jakarta Sans** ensures high legibility with its open counters and optimistic character. **Spline Sans** is reserved for utility labels and navigation, providing a contemporary, rhythmic feel to the UI's functional elements.

## Layout & Spacing

This design system utilizes a **Fluid Grid** with a twist: the "Offset-Irregular" model. While the underlying structure follows a standard 12-column system, elements should frequently break the gutter or sit at slight 1-2 degree tilts to reinforce the eclectic vibe.

Spacing is generous to prevent the vibrant colors from becoming overwhelming. Use the `offset` variables to create "hard shadow" effects—stacking containers slightly off-center from their background strokes. Padding within components should be asymmetrical where possible (e.g., more padding on the bottom than the top) to enhance the "funky" hand-drawn feel.

## Elevation & Depth

Depth in this design system is achieved through **Bold Borders** and **Hard Offsets** rather than realistic shadows or blurs. We reject the concept of "ambient light." Instead, we use physical stacking metaphors:

1.  **Hard Shadows:** Every primary container or button has a solid, 100% opacity offset "shadow" in a contrasting color (e.g., a Terracotta button with a Deep Espresso offset).
2.  **Sticker Stacking:** Interactive elements should appear as if they are stickers slapped onto the surface. High-contrast outlines (2px to 4px) separate layers.
3.  **No Blurs:** Avoid Gaussian blurs or glassmorphism. Depth is binary—an object is either on the surface or raised via a solid, hard-edged block of color.

## Shapes

The shape language is defined by "Squircle-Maximalism." While the base `roundedness` is set to **2 (Rounded)**, this is a baseline for functional components. 

For decorative elements and hero containers, use **Irregular Blobs** and **Wavy Paths**. Rectangles should rarely have four identical corners; use CSS `border-radius` to create slight "pillows" (e.g., `60px 40px 50px 30px`). This irregularity is key to the "funky" 70s aesthetic, moving away from the clinical perfection of standard SaaS UI.

## Components

### Buttons
Primary buttons are "chunky." They feature a 2px solid Espresso border, a Terracotta fill, and an 8px Hard Offset in Pink. On hover, the button "pushes" into the offset, creating a tactile, mechanical feel.

### Chips & Tags
Chips use the **Electric Lime** background with **Spline Sans** bold text. They should resemble vintage price tags or vinyl stickers, often rotated at a slight angle (-2 to 2 degrees).

### Cards
Cards do not use shadows. They use a 3px solid border and a "floating header" style where the title sits in a separate color block at the top. The bottom-right corner of cards should have a larger radius than the top-left to create a weighted, organic look.

### Input Fields
Inputs are high-contrast: Cream background, 2px Espresso border, and a Bright Pink focus state that thickens the border to 4px. Placeholder text is styled in a medium-weight Plus Jakarta Sans to ensure it doesn't disappear against the vibrant UI.

### Additional Components: "The Ribbon"
A unique component for this design system is the **Ticker Ribbon**—a horizontal scrolling bar of text (using Epilogue) that moves across the screen, used for promotions or daily specials, mimicking 70s news tickers or concert marquees.