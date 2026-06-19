---
name: Apex Rugged Modern
colors:
  surface: '#f9f9ff'
  surface-dim: '#d9d9df'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f9'
  surface-container: '#ededf3'
  surface-container-high: '#e8e8ed'
  surface-container-highest: '#e2e2e8'
  on-surface: '#1a1c20'
  on-surface-variant: '#5e3f3b'
  inverse-surface: '#2f3035'
  inverse-on-surface: '#f0f0f6'
  outline: '#936e6a'
  outline-variant: '#e8bcb7'
  surface-tint: '#c00012'
  primary: '#af0010'
  on-primary: '#ffffff'
  primary-container: '#dd0017'
  on-primary-container: '#ffedeb'
  inverse-primary: '#ffb4ab'
  secondary: '#5a5e6d'
  on-secondary: '#ffffff'
  secondary-container: '#dcdff1'
  on-secondary-container: '#5e6271'
  tertiary: '#a32329'
  on-tertiary: '#ffffff'
  tertiary-container: '#c53c3f'
  on-tertiary-container: '#ffedec'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad6'
  primary-fixed-dim: '#ffb4ab'
  on-primary-fixed: '#410002'
  on-primary-fixed-variant: '#93000b'
  secondary-fixed: '#dfe2f4'
  secondary-fixed-dim: '#c3c6d7'
  on-secondary-fixed: '#171b28'
  on-secondary-fixed-variant: '#424655'
  tertiary-fixed: '#ffdad7'
  tertiary-fixed-dim: '#ffb3af'
  on-tertiary-fixed: '#410005'
  on-tertiary-fixed-variant: '#8e111d'
  background: '#f9f9ff'
  on-background: '#1a1c20'
  surface-variant: '#e2e2e8'
  off-white: '#F9F9F9'
  slate-gray: '#999999'
  true-black: '#000000'
typography:
  display-hero:
    fontFamily: Montserrat
    fontSize: 64px
    fontWeight: '800'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  headline-sm:
    fontFamily: Montserrat
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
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
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-caps:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
  button-text:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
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
  margin-mobile: 16px
  margin-desktop: 48px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
  section-gap: 80px
---

## Brand & Style

The design system for Dino Cars is built on the pillars of **Adventurous Reliability** and **German Engineering**. The personality is high-energy and rugged, yet maintains a premium, professional edge that separates it from generic toy brands. It targets active families and enthusiasts who value durability and performance.

The visual direction follows a **Corporate / Modern** aesthetic with a **Minimalist** foundation. We utilize heavy whitespace to frame large, high-quality product imagery, allowing the physical quality of the go-karts to speak for itself. The "rugged" feel is achieved not through grit or texture, but through precision—clean lines, high-contrast intersections, and a structured, technical grid that evokes the feeling of a performance automotive configurator.

Key brand attributes:
- **High-Energy:** Vibrant pops of red against a monolithic dark palette.
- **Rugged:** Bold, thick strokes in iconography and structural elements.
- **Professional:** Precise alignment, generous breathing room, and sophisticated typography.

## Colors

This design system uses a high-contrast palette to drive energy and focus. The **Primary Red** is reserved for critical calls to action and brand-defining moments, ensuring it retains its psychological impact.

- **Primary Red (#DD0017):** Used for "Add to Cart" buttons, price highlights, and active states.
- **Deep Charcoal (#333745):** The foundational color for headers, secondary buttons, and structured backgrounds.
- **Neutral / True Black (#0F1115):** Provides the "rugged" depth, used for footer backgrounds and primary typography.
- **Off-White (#F9F9F9):** The main canvas color, providing a modern, clean alternative to pure white that feels more industrial and premium.

Use **Slate Gray** for secondary metadata and borders to maintain a low-noise interface.

## Typography

The typographic hierarchy balances the bold, geometric nature of **Montserrat** with the functional precision of **Inter**.

- **Headlines:** Montserrat is used for all headings. Use Bold (700) or ExtraBold (800) for product titles and hero sections to convey strength and "German-engineered" authority.
- **Body Text:** Inter provides maximum readability for technical specifications, product descriptions, and reviews. Its neutral character prevents the UI from feeling over-designed.
- **Labels:** Use `label-caps` for category tags, SKU numbers, or small eyebrow headlines to add a technical, organized feel to the layout.

## Layout & Spacing

The layout utilizes a **12-column fixed grid** on desktop (max 1280px) and a **fluid 4-column grid** on mobile.

- **Rhythm:** We employ an 8px spacing system. Gaps between related elements (image to title) should be `stack-sm` or `stack-md`. Gaps between unrelated groups should be `stack-lg`.
- **White Space:** Generous vertical padding (`section-gap`) is required between homepage sections to emphasize the premium nature of the brand.
- **Mobile Reflow:** On mobile, product cards switch to a single-column or a tight 2-column grid depending on the image complexity. Margins reduce to 16px to maximize screen real estate for the "rugged" imagery.

## Elevation & Depth

This design system avoids heavy drop shadows in favor of **Tonal Layers** and **Low-Contrast Outlines** to maintain a modern, flat-but-engineered look.

1. **Surface 0 (Base):** Off-White (#F9F9F9).
2. **Surface 1 (Cards):** Pure White (#FFFFFF) with a very subtle 1px border (#EEEEEE).
3. **Floating States:** For sticky navigation or active dropdowns, use a "Soft Ambient" shadow: `0 8px 24px rgba(0,0,0,0.06)`.
4. **Depth through Contrast:** Use the Deep Charcoal color to create blocks of depth (e.g., a dark footer or a dark "specs" section on a product page) rather than using shadows to stack elements.

## Shapes

To reflect the rugged and mechanical nature of the products, we use a **Soft (0.25rem)** roundedness.

- **Standard Elements:** Buttons, input fields, and product cards use a 4px corner radius. This is enough to feel modern and safe without losing the "engineered" sharp-edge aesthetic.
- **Large Containers:** `rounded-lg` (8px) is reserved for large promotional banners or modals.
- **Exceptions:** Form check-boxes and radio buttons should maintain this 4px radius or remain sharp to feel more like industrial components rather than soft lifestyle apps.

## Components

### Buttons
- **Primary:** Solid Red (#DD0017) with white Montserrat SemiBold text. No gradients. High contrast is key.
- **Secondary:** Deep Charcoal (#333745) for "Compare" or "View Details."
- **Ghost:** Transparent background with 1.5px Charcoal or Red border for secondary actions like "Add to Wishlist."

### Product Cards
- Cards must feature high-resolution images on a light gray background.
- Price should be displayed in `headline-sm` using the Primary Red.
- Ratings should use a clean 5-star system in Primary Red, not yellow, to maintain palette consistency.

### Input Fields
- Use a light gray background (#F1F1F1) with no border in its default state.
- On focus, transition to a 1.5px Charcoal border.
- Labels sit above the field in `label-caps`.

### Sticky Navigation
- A thin white header that sticks to the top on scroll. 
- Use the primary logo on the left, centered search bar with a "rugged" thick icon, and utility icons (Account, Cart) on the right in Deep Charcoal.

### Chips/Badges
- Use for "In Stock," "New," or "Sale." These should be rectangular with 4px corners, using high-contrast background colors from the named palette (e.g., Red for Sale, Charcoal for New).