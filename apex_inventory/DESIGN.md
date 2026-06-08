---
name: Apex Inventory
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
  on-surface-variant: '#45464d'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#9d4300'
  on-secondary: '#ffffff'
  secondary-container: '#fd761a'
  on-secondary-container: '#5c2400'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#0d1c2f'
  on-tertiary-container: '#76859b'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#ffdbca'
  secondary-fixed-dim: '#ffb690'
  on-secondary-fixed: '#341100'
  on-secondary-fixed-variant: '#783200'
  tertiary-fixed: '#d5e3fd'
  tertiary-fixed-dim: '#b9c7e0'
  on-tertiary-fixed: '#0d1c2f'
  on-tertiary-fixed-variant: '#3a485c'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  data-mono:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  container-max: 1440px
  gutter: 20px
---

## Brand & Style

This design system is engineered for the high-performance automotive and motorcycle industry. It balances technical precision with the visceral energy of motor sports. The aesthetic is **Corporate / Modern** with a slight "industrial-tech" edge—utilizing clean lines, structured grids, and a palette that evokes asphalt, chrome, and high-visibility racing accents.

The design should feel:
- **Calibrated:** Precise spacing and high information density without clutter.
- **Durable:** Heavy use of solid neutrals and deep blues to convey stability.
- **Dynamic:** Strategic pops of high-energy color to guide action and denote status.

The target audience consists of inventory managers, sales associates, and service technicians who require speed of thought and immediate data legibility.

## Colors

The palette is anchored by **Slate Grays** and **Deep Navy Blues** to establish a professional, institutional foundation.
- **Primary (Deep Navy):** Used for navigation, headers, and core brand elements.
- **Secondary (Racing Orange):** A vibrant accent used for primary actions, notifications, and critical alerts. It provides the necessary contrast against the "asphalt" tones.
- **Neutral/Surface:** A spectrum of cool grays provides depth to data tables and functional areas, ensuring long-term legibility for data-heavy tasks.
- **Semantic Colors:** Emerald for "In Stock/Sold," Scarlet for "Out of Stock/Overdue," and Amber for "Low Stock/Pending."

## Typography

The design system utilizes **Inter** for its exceptional legibility and neutral tone, allowing the data to take center stage. 
- **Hierarchy:** Bold weights are reserved for page headers and critical inventory counts. 
- **Data Tables:** Use `body-md` for standard cell content. For VIN numbers or technical specifications, use a monospaced font (JetBrains Mono) to prevent character confusion.
- **Labels:** Small caps with tracking are used for table headers and form labels to provide clear structural scaffolding.

## Layout & Spacing

This system uses a **Fluid Grid** with a 12-column structure for dashboard views.
- **Density:** The design favors "Moderate-High" density. For inventory tables, vertical padding is minimized (`sm` or 8px) to maximize the amount of data visible on a single screen.
- **Margins:** 24px margins on mobile scaling up to 48px on large desktops.
- **Breakpoints:**
  - Mobile: < 640px (Single column, cards instead of tables).
  - Tablet: 640px - 1024px (Reduced columns, horizontally scrolling tables).
  - Desktop: > 1024px (Full 12-column grid, persistent sidebar).

## Elevation & Depth

To maintain a clean, professional appearance, the system uses **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows.
- **Levels:**
  - **Level 0 (Background):** Solid `#F8FAFC`.
  - **Level 1 (Cards/Tables):** White surface with a 1px border in `#E2E8F0`. No shadow.
  - **Level 2 (Modals/Popovers):** White surface with a soft, diffused ambient shadow (0px 10px 15px -3px rgba(0,0,0,0.05)) and a subtle blue tint.
- **Interactions:** Hover states on table rows are indicated by a subtle shift to a light blue tint (`#F1F5F9`) rather than elevation changes.

## Shapes

The shape language is **Soft (0.25rem)**. This provides a modern touch while maintaining the disciplined, rectangular feel of an industrial tool.
- **Input Fields & Buttons:** 4px radius.
- **Status Badges:** Fully pill-shaped (100px radius) to distinguish them clearly from interactive buttons.
- **Cards:** 8px (rounded-lg) for outer containers to create a distinct frame for the internal data.

## Components

### Data Tables
- **Headers:** Sticky positioning, background `#F1F5F9`, bold `label-md` text.
- **Rows:** Alternate row striping is unnecessary; use 1px horizontal dividers instead.
- **Alignment:** Numerical data (prices, years, CC) should be right-aligned. Text strings left-aligned.

### Status Badges
- **Style:** Subtle background tints with high-contrast text.
- **Example:** "In Stock" uses light green background with deep green text. "On Hold" uses light orange background with deep orange text.

### Form Inputs
- **Default:** White background, 1px slate-300 border.
- **Focus:** 1px Racing Orange border with a 2px semi-transparent orange ring.
- **Validation:** Error states replace the border with Scarlet Red and add a helper icon.

### Primary Action (Button)
- **Visuals:** Solid Racing Orange (`#F97316`) with white text.
- **Feedback:** Darkens by 10% on hover. No shadow on rest; slight inward shadow on click (pressed state).

### Inventory Cards (Mobile)
- When screen size is below 640px, data tables transform into stacked cards.
- The Primary ID (e.g., "Moto Model") becomes the card title in `headline-sm`.