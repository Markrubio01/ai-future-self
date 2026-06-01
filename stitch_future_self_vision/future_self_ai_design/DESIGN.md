---
name: Future Self AI
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#464554'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#767586'
  outline-variant: '#c7c4d7'
  surface-tint: '#494bd6'
  primary: '#4648d4'
  on-primary: '#ffffff'
  primary-container: '#6063ee'
  on-primary-container: '#fffbff'
  inverse-primary: '#c0c1ff'
  secondary: '#a93349'
  on-secondary: '#ffffff'
  secondary-container: '#fe7488'
  on-secondary-container: '#730425'
  tertiary: '#6b38d4'
  on-tertiary: '#ffffff'
  tertiary-container: '#8455ef'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e1e0ff'
  primary-fixed-dim: '#c0c1ff'
  on-primary-fixed: '#07006c'
  on-primary-fixed-variant: '#2f2ebe'
  secondary-fixed: '#ffdadc'
  secondary-fixed-dim: '#ffb2b9'
  on-secondary-fixed: '#400010'
  on-secondary-fixed-variant: '#891933'
  tertiary-fixed: '#e9ddff'
  tertiary-fixed-dim: '#d0bcff'
  on-tertiary-fixed: '#23005c'
  on-tertiary-fixed-variant: '#5516be'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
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
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1280px
  gutter: 24px
---

## Brand & Style

The design system centers on a "Humanistic-Tech" philosophy, bridging the gap between advanced artificial intelligence and personal emotional growth. The aesthetic is defined by **Minimalism infused with Glassmorphism**, creating an interface that feels both futuristic and approachable. 

The target audience consists of individuals seeking self-reflection and long-term goal alignment. To evoke a sense of clarity and optimism, the UI utilizes expansive whitespace, breathable layouts, and soft, translucent layers that suggest a "window into the future." Visual depth is achieved through layered glass panels rather than heavy shadows, ensuring the product feels light, ethereal, and intellectually stimulating.

## Colors

The palette balances the "Visionary Indigo" of technology with the "Soft Rose" of human emotion. 

- **Primary (Indigo):** Used for core actions, branding, and progress indicators. It represents intelligence and the vastness of the future.
- **Secondary (Rose):** Applied to highlights, emotional check-ins, and soft accents to provide warmth and contrast against the cool indigo.
- **Backgrounds:** Light mode uses a pristine `Slate-50` (#f8fafc) to keep the focus on content. Dark mode transitions to a "Deep Navy" `Slate-950` (#020617) to provide a meditative, focused environment.
- **Gradients:** Use a linear 135° gradient from Indigo to Rose for hero sections and high-impact "aha" moments.

## Typography

This design system prioritizes legibility and a systematic, technical feel. **Geist** is utilized for headlines and labels to provide a sharp, modern, and developer-adjacent precision. **Inter** is reserved for body text to ensure maximum readability during long-form reflections or AI-generated insights.

Key typographic rules:
- **Tracking:** Use tighter letter-spacing for large headlines to maintain a cohesive visual block.
- **Line Height:** Generous leading in body text (1.5x+) prevents cognitive fatigue.
- **Hierarchy:** Maintain a clear distinction between metadata (Labels) and primary content (Body) through weight and capitalization.

## Layout & Spacing

The layout follows a **fluid 12-column grid** designed for desktop-first workflows, scaling gracefully down to a single-column mobile view. 

- **Desktop (1280px+):** 12 columns, 24px gutters, 80px side margins.
- **Tablet (768px - 1279px):** 8 columns, 16px gutters, 48px side margins.
- **Mobile (<767px):** 4 columns, 16px gutters, 16px side margins.

We employ a "breathable" spacing model. Components should rarely feel cramped; when in doubt, increase the `padding-y` to the next scale increment to maintain the minimal, calm aesthetic.

## Elevation & Depth

Depth in this design system is created through **Backdrop Blurs** and **Tonal Layers** rather than physical shadow metaphors.

1.  **Level 0 (Surface):** The base background (Slate-50).
2.  **Level 1 (Subtle):** White containers with a 1px border (#e2e8f0) and a very soft 4% opacity shadow.
3.  **Level 2 (Glass):** Semi-transparent white (80% opacity) with a `20px` backdrop blur. This is used for navigation bars and floating action panels.
4.  **Level 3 (Overlay):** Modals and dropdowns. These use a more pronounced blur and a thin, high-contrast border to separate them from the background.

Avoid using pure black for shadows; always tint shadows with the primary Indigo or a deep Navy to keep the UI feeling "atmospheric."

## Shapes

The shape language is characterized by **large, friendly radii** that soften the technical nature of the AI.

- **Standard Elements (Buttons, Inputs):** Use `rounded-lg` (16px) as the default.
- **Containers (Cards, Sections):** Use `rounded-xl` (24px) to create a soft, framing effect.
- **Special Elements (Chips, Avatars):** Use full pill-shaped rounding for a organic feel.

Borders should be kept thin (1px) and low-contrast, acting more as a guide than a hard container.

## Components

### Buttons
Primary buttons utilize the Indigo-to-Rose gradient with white text. Secondary buttons should be "ghost" style with a subtle border or a low-opacity glass effect. All buttons feature a 200ms transition on hover, subtly increasing in scale (1.02x).

### Cards
Cards are the primary content vessel. They feature a white background (80% opacity in dark mode), 24px padding, and 24px border radius. In dark mode, use a `linear-gradient` border to give a "glowing edge" effect.

### Input Fields
Inputs are minimalist: a subtle light-gray background that turns white on focus, with the border color shifting to Primary Indigo. Ensure high contrast for placeholder text.

### Chips & Tags
Used for categorizing thoughts or AI tags. These should be small, pill-shaped, and use a low-opacity version of the Primary or Secondary color (e.g., Indigo at 10% opacity) with dark text.

### Icons
Use **Lucide** icons. Maintain a "Regular" stroke weight (2px) to match the Geist typography weight. Icons should be used sparingly to maintain the minimal aesthetic, primarily as visual cues for actions.