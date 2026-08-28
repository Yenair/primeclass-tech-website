---
name: Prime Scholar System
colors:
  surface: '#f8f9fb'
  surface-dim: '#d9dadc'
  surface-bright: '#f8f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#edeef0'
  surface-container-high: '#e7e8ea'
  surface-container-highest: '#e1e2e4'
  on-surface: '#191c1e'
  on-surface-variant: '#454654'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f3'
  outline: '#757686'
  outline-variant: '#c5c5d7'
  surface-tint: '#3d4dd7'
  primary: '#3444ce'
  on-primary: '#ffffff'
  primary-container: '#4f5fe8'
  on-primary-container: '#f3f1ff'
  inverse-primary: '#bdc2ff'
  secondary: '#575e72'
  on-secondary: '#ffffff'
  secondary-container: '#dbe2fa'
  on-secondary-container: '#5d6478'
  tertiary: '#005c85'
  on-tertiary: '#ffffff'
  tertiary-container: '#0076a9'
  on-tertiary-container: '#eaf4ff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dfe0ff'
  primary-fixed-dim: '#bdc2ff'
  on-primary-fixed: '#000964'
  on-primary-fixed-variant: '#2031bf'
  secondary-fixed: '#dbe2fa'
  secondary-fixed-dim: '#bfc6dd'
  on-secondary-fixed: '#141b2c'
  on-secondary-fixed-variant: '#3f4759'
  tertiary-fixed: '#c9e6ff'
  tertiary-fixed-dim: '#89ceff'
  on-tertiary-fixed: '#001e2f'
  on-tertiary-fixed-variant: '#004c6e'
  background: '#f8f9fb'
  on-background: '#191c1e'
  surface-variant: '#e1e2e4'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  headline-md:
    fontFamily: Inter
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
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 40px
  margin-mobile: 16px
---

## Brand & Style

This design system focuses on the EdTech sector. It creates a professional and trustworthy environment for students and teachers. The brand personality is modern, premium, and very simple.

The design style uses **Corporate Modern**. It features a clean look with lots of white space. We use smooth transitions and soft shadows. The goal is to make learning feel organized and high-quality. Users should feel calm and confident when using the interface.

## Colors

The color palette uses Indigo for strength and Sky Blue for approachability. 

- **Primary (#4F5FE8):** Used for main headings, buttons, and important highlights.
- **Secondary (#E0E7FF):** A very light sky-blue for soft backgrounds and icon containers.
- **Tertiary (#0EA5E9):** A brighter blue for active states or specific decorative icons.
- **Neutral (#F8F9FB):** The base background color to keep the UI clean.
- **Text:** High-contrast dark gray (#1F2937) for body text to ensure readability.

## Typography

The design system uses **Inter** for all text. It is a clean sans-serif font that looks professional.

- **Headings:** Use bold weights and Primary Indigo color for major titles. 
- **Body Text:** Use regular weight in dark gray. Keep line heights generous for easy reading.
- **Labels:** Use medium or semi-bold weights for buttons and navigation items.

## Layout & Spacing

The layout uses a **Fluid Grid** model with a maximum width for desktop.

- **Grid:** A 12-column system for desktop and a 4-column system for mobile.
- **Rhythm:** All spacing follows an 8px scale (8, 16, 24, 32, 48, 64).
- **Margins:** Use large 40px margins on desktop to create a premium, "airy" feel. Use 16px on mobile to save space.
- **Gutters:** Standard 24px gutters keep content separated but related.

## Elevation & Depth

This design system uses **Ambient Shadows** to create a soft sense of depth.

- **Level 1 (Cards):** Very soft, diffused shadow (0px 4px 20px rgba(0,0,0,0.05)).
- **Level 2 (Hover):** When hovering over a card, the shadow becomes deeper and the element lifts 4px up.
- **Level 3 (Modals):** High-diffusion shadows to focus the user's attention.
- **Tonal Layers:** Use the neutral background (#F8F9FB) for the page and pure white (#FFFFFF) for cards to show hierarchy without heavy lines.

## Shapes

The shape language is **Rounded**. This makes the software feel friendly and safe for learning.

- **Standard Cards:** Use a 16px (1rem) corner radius.
- **Buttons:** Use a 0.5rem radius for a professional look.
- **Icons:** Place icons inside rounded squares with 12px radius, matching the style of the graduation cap logo.

## Components

### Buttons
- **Primary:** Solid Indigo background with white text. 
- **Secondary:** Light sky-blue background with Indigo text.
- **Effect:** Subtle scale-down (0.98x) on click for tactile feedback.

### Cards
- White background, 16px rounded corners, and subtle shadows.
- Must include a "hover lift" animation.

### Input Fields
- Border-based (1px light gray). 
- Primary Indigo border on focus.
- Labels sit clearly above the input field.

### Chips & Tags
- Used for course categories or status. 
- Small text, semi-bold, with a 20px radius (pill-style).

### Progress Bars
- Rounded containers with Indigo fill. 
- Shows student progress in a clean, non-distracting way.