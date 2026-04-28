---
name: Akatsuki Shokudo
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
  on-surface-variant: '#574142'
  inverse-surface: '#303030'
  inverse-on-surface: '#f3f0f0'
  outline: '#8a7172'
  outline-variant: '#debfc0'
  surface-tint: '#a83445'
  primary: '#710520'
  on-primary: '#ffffff'
  primary-container: '#912235'
  on-primary-container: '#ffa6ac'
  inverse-primary: '#ffb2b7'
  secondary: '#685e3e'
  on-secondary: '#ffffff'
  secondary-container: '#f0e2ba'
  on-secondary-container: '#6e6444'
  tertiary: '#4c2f25'
  on-tertiary: '#ffffff'
  tertiary-container: '#65453b'
  on-tertiary-container: '#e0b4a6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdadb'
  primary-fixed-dim: '#ffb2b7'
  on-primary-fixed: '#40000d'
  on-primary-fixed-variant: '#881b2f'
  secondary-fixed: '#f0e2ba'
  secondary-fixed-dim: '#d4c69f'
  on-secondary-fixed: '#221b03'
  on-secondary-fixed-variant: '#4f4629'
  tertiary-fixed: '#ffdbcf'
  tertiary-fixed-dim: '#e9bdae'
  on-tertiary-fixed: '#2d150d'
  on-tertiary-fixed-variant: '#5e3f35'
  background: '#fcf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e1'
typography:
  headline-xl:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Newsreader
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Newsreader
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Work Sans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.2'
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
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  container-max: 1100px
  gutter: 20px
---

## Brand & Style

The design system is rooted in the "Showa Modern" aesthetic, evoking the nostalgic warmth of mid-century Japan. It aims to transport the user to a cozy, dimly lit neighborhood diner (Shokudo) where the air is thick with the aroma of home cooking and the patina of time is visible on every surface. The brand personality is welcoming, authentic, and deeply communal.

The visual style follows a **Tactile / Skeuomorphic** approach blended with **Retro** editorial layouts. UI elements should not feel like digital pixels, but rather like physical artifacts: weathered paper, hand-inked stamps, and polished wood. To achieve this, the interface utilizes high-resolution grain textures, scanline-inspired overlays, and traditional geometric patterns like *Asanoha* (hemp leaf) to provide rhythmic breaks in the layout.

## Colors

The color palette is inspired by traditional Japanese pigments and natural materials found in a 1950s diner. 

- **Deep Madder Red (#912235):** Used for primary actions, calligraphy accents, and "Hanko" (stamp) effects. It represents the "Red Moon" (Akatsuki).
- **Aged Paper Beige (#F5E6BE):** The foundation of the design system. This is the primary background color, used to mimic high-quality washi or aged newsprint.
- **Warm Wood Brown (#6D4C41):** Used for structural elements, borders, and containers, providing a sense of architectural stability.
- **Dark Charcoal (#2D2D2D):** The primary color for typography and iconography, mimicking Sumi ink.

Avoid pure blacks or whites. Every surface should have a slight tint of beige or brown to maintain the vintage atmosphere.

## Typography

This design system utilizes a hierarchy that balances traditional elegance with editorial readability.

- **Headlines:** `notoSerif` is the primary choice, standing in for classic Mincho styles. It should be used for section titles and restaurant names. For a truly authentic feel, vertical text orientation (Tatechuuyoko) should be applied to headlines where appropriate.
- **Body Text:** `newsreader` provides a literary, slightly distressed quality that feels like reading an old menu or a newspaper from the Showa era.
- **Labels & Captions:** `workSans` offers a functional contrast, used for price tags, timestamps, or small technical information to ensure clarity.

**Stylistic Note:** Important headings should occasionally be framed by decorative wood-block style borders or underlined with a rough, hand-drawn brush stroke.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** model to mimic the constraints of physical print. Content is centered within a 12-column grid with generous outer margins, creating a "framed" effect as if the website were a menu laid out on a table.

- **Margins:** Large outer margins (40px+) are encouraged to let the paper texture breathe.
- **Alignment:** While body text remains left-aligned for readability, headlines and decorative elements can use asymmetrical placement to evoke traditional Japanese composition.
- **Rhythm:** Spacing should be tight within components (e.g., a dish name and its price) but expansive between sections to emphasize a slow, intentional browsing experience.

## Elevation & Depth

Hierarchy is achieved through **Tonal Layers** and **Physical Metaphors** rather than modern drop shadows.

- **Layering:** Elements are stacked like sheets of paper. A secondary "page" might overlap a primary one with a very thin, dark brown border instead of a shadow.
- **Shadows:** When shadows are necessary, they must be "hard" with low blur and high opacity (e.g., 2px offset, 0px blur, 20% Charcoal), mimicking the way a piece of cardstock casts a shadow on a wooden surface.
- **Inner Depth:** Use subtle inner shadows on "input" areas or "map" containers to make them look recessed into a wooden frame.

## Shapes

The shape language is primarily **Sharp**, with very minor softening to suggest aged, "worn" edges.

- **Primary Containers:** Use 0px (Sharp) corners for a crisp, printed look.
- **Interaction Elements:** Buttons and tags use a `0.25rem` (Soft) radius to imply they have been handled or smoothed over time.
- **Decorative Elements:** Circular elements (like the "Red Moon" logo or hanko stamps) provide the only perfect curves in the system, acting as focal points against the rectangular grid.

## Components

### Menus
Menu items are arranged in vertical lists. The dish name is set in `headline-md`, with the price set in `label-md` and placed inside a small, red-bordered box. A thin, dotted horizontal line (leader) connects the item to the price.

### Cards & Information Sections
Cards utilize the **Aged Paper Beige** as their base, with a 1px solid **Wood Brown** border. To distinguish sections, apply a subtle *Seigaiha* (wave) or *Asanoha* pattern overlay at 5% opacity to the background of the card.

### Buttons
Buttons are styled as rectangular wooden blocks or high-contrast red stamps. 
- **Primary:** Deep Madder Red background with beige text, featuring a slight grainy texture.
- **Secondary:** Transparent background with a thick 2px Wood Brown border and charcoal text.

### Maps
Maps should avoid modern satellite styling. Use a custom monochromatic beige base with charcoal roads. Landmarks should be represented by hand-drawn brush icons. The map container must be framed in a "wooden" border (thick Wood Brown).

### Stamps (Hanko)
A unique component for this design system: status indicators (like "New," "Recommended," or "Sold Out") are rendered as circular or square red stamps with a distressed, ink-starved texture, placed at a slight 5-degree tilt.