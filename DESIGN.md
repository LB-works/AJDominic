---
name: Nocturnal Journal
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1b1b1b'
  on-surface-variant: '#4b463e'
  inverse-surface: '#313030'
  inverse-on-surface: '#f3f0ef'
  outline: '#7c766d'
  outline-variant: '#cec5bb'
  surface-tint: '#655d50'
  primary: '#655d50'
  on-primary: '#ffffff'
  primary-container: '#f5e9d8'
  on-primary-container: '#71685b'
  inverse-primary: '#d0c5b5'
  secondary: '#535e7b'
  on-secondary: '#ffffff'
  secondary-container: '#d1dcfe'
  on-secondary-container: '#56607d'
  tertiary: '#755a1a'
  on-tertiary: '#ffffff'
  tertiary-container: '#ffe8bd'
  on-tertiary-container: '#816525'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ede1d0'
  primary-fixed-dim: '#d0c5b5'
  on-primary-fixed: '#201b11'
  on-primary-fixed-variant: '#4d463a'
  secondary-fixed: '#d9e2ff'
  secondary-fixed-dim: '#bbc6e7'
  on-secondary-fixed: '#0f1b34'
  on-secondary-fixed-variant: '#3b4662'
  tertiary-fixed: '#ffdf9e'
  tertiary-fixed-dim: '#e6c277'
  on-tertiary-fixed: '#261a00'
  on-tertiary-fixed-variant: '#5b4302'
  background: '#fcf9f8'
  on-background: '#1b1b1b'
  surface-variant: '#e5e2e1'
typography:
  display-lg:
    fontFamily: Noto Serif
    fontSize: 64px
    fontWeight: '400'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-h1:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '400'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-h2:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.3'
  body-main:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0.03em
  body-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: 0.15em
  label-small:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.05em
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-edge: 48px
  section-gap: 120px
---

## Brand & Style
This design system captures the intersection of traditional Nigerian storytelling and cinematic modernism. The brand personality is poised, soulful, and intentionally quiet, prioritizing "poetic realism" over digital noise. 

The aesthetic style is a hybrid of **Tactile Minimalism** and **Nocturnal Cinematic**. It utilizes the physical warmth of aged paper to ground the digital experience, while employing deep, "midnight" shadows to create a sense of theater and depth. The user experience should feel like flipping through a high-end, limited-edition vinyl sleeve or a private archival journal. High-contrast typography and vast, asymmetrical whitespace provide the "breathing room" necessary for the emotional weight of AJDominic's music.

## Colors
The palette is rooted in high-contrast organic tones. 

- **The Canvas (#F5E9D8):** Not a flat color, but a textural foundation. It should be paired with a subtle, non-tiling grain overlay to simulate premium fiber paper.
- **The Ink (#1C1C1C):** Used for maximum legibility and authority. In large headings, it may be slightly softened to 90% opacity to blend with the paper texture.
- **The Shadows (#1F2A44):** This deep navy represents the "Nocturnal" element. It is used for immersive sections, footer blocks, or containers that require a mood shift from day to night.
- **The Glimmer (#C2A15A):** Reserved for micro-interactions, icons, and rare accents. It should feel like gold-leaf embossing on a journal cover.

## Typography
The typography relies on the tension between the classic, literary weight of **Noto Serif** and the invisible, functional clarity of **Inter**.

- **Editorial Serifs:** Headings should be treated like magazine titles. Use asymmetrical alignment (e.g., extreme left-aligned with large right margins) to create a cinematic feel.
- **Functional Sans:** Body text uses generous tracking (letter spacing) to enhance the sense of "air" within the layout. All-caps styling is reserved for labels and navigation to create a distinct hierarchy against the serif headers.

## Layout & Spacing
The layout follows a **Fixed Grid** with intentional "broken" elements. 

- **Asymmetry:** Use a 12-column grid but avoid filling it. Key content should often occupy columns 2-8 or 5-11, leaving intentional "dead space" for the paper texture to show through.
- **Immersion:** Section transitions should be wide and tall. The `section-gap` is purposefully large to force the user to slow down and absorb one "scene" at a time.
- **Layering:** Elements can overlap slightly—for example, a serif title may partially bleed over the edge of a photograph—to mimic the look of a physical scrapbook or mood board.

## Elevation & Depth
In this design system, depth is achieved through **Tonal Layering** and physical metaphors rather than digital shadows.

- **Paper Stacking:** Use subtle, 1px borders in a slightly darker version of the background color (#E8DCC8) to suggest stacked sheets of paper.
- **Nocturnal Depth:** Use the deep navy (#1F2A44) as a background for high-importance "Hero" cards. When objects sit on this navy background, they should not have shadows; instead, use a 10% opacity white inner-glow to suggest the edge of a physical object caught in low light.
- **Vignetting:** For large-scale imagery, apply a soft, dark radial gradient toward the edges to draw the eye to the center, reinforcing the cinematic theme.

## Shapes
The shape language is strictly **Sharp (0px)**. 

To maintain the vintage journal and cinematic aesthetic, avoid rounded corners. Every element—buttons, images, and containers—should have crisp, 90-degree angles to mimic cut paper and film frames. This rigidity provides a sophisticated contrast to the "soft" organic texture of the background and the elegant curves of the serif typography.

## Components
- **Buttons:** Primary buttons are solid Charcoal Black (#1C1C1C) with white All-Caps Inter text. Secondary buttons are transparent with a 1px Charcoal border. On hover, the background shifts to Deep Navy (#1F2A44).
- **Cards:** Cards should not have shadows. They are defined by a 1px border (#E8DCC8) or a slight color shift. For a "Cinematic" card, use a full-bleed image with a gold (#C2A15A) label in the corner.
- **Input Fields:** Minimalist underlines only. 1px Charcoal border at the bottom. The label sits in Body-Caps style above the line.
- **Audio Player:** A custom, thin-line progress bar in Gold (#C2A15A) against a Navy (#1F2A44) background. Controls should be iconic and thin-stroked.
- **Imagery:** All photography should have a slight film grain and a consistent "nocturnal" color grade (lifted blacks, cool shadows). Photos are always rectangular with sharp corners.
- **Chips/Tags:** Small, sharp-edged boxes with a light-gold background and Charcoal text, used sparingly for music genres or dates.