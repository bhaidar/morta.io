# Morta Homepage Redesign - Design Specification

## Overview

A professional, trust-focused redesign for Morta's homepage targeting construction industry decision-makers. The design emphasizes credibility, clarity, and enterprise-readiness while maintaining a modern, approachable feel.

---

## Design Philosophy

### Core Principles

1. **Trust & Authority**: Deep navy and royal blue convey reliability and professionalism
2. **Clarity Over Cleverness**: Clear information hierarchy, no visual gimmicks
3. **Breathing Room**: Generous whitespace lets content speak
4. **Mobile-First Responsive**: Fluid layouts that work on any device
5. **Performance**: Minimal dependencies, fast load times

### Target Audience

- Digital Construction Managers
- BIM Leads and Coordinators
- Project Information Managers
- Enterprise procurement teams evaluating software

---

## Color System

### Primary Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `--color-primary` | `#0F172A` | Headlines, primary buttons, header |
| `--color-secondary` | `#1E40AF` | Accent text, links, labels |
| `--color-accent` | `#3B82F6` | Interactive elements, hover states |
| `--color-accent-light` | `#DBEAFE` | Badges, icon backgrounds |
| `--color-success` | `#059669` | Checkmarks, positive indicators |

### Neutral Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `--color-surface` | `#FFFFFF` | Primary background |
| `--color-surface-elevated` | `#F8FAFC` | Section backgrounds |
| `--color-surface-muted` | `#F1F5F9` | Hover states, cards |
| `--color-border` | `#E2E8F0` | Borders, dividers |
| `--color-text-primary` | `#0F172A` | Headlines, body text |
| `--color-text-secondary` | `#475569` | Descriptions, secondary text |
| `--color-text-muted` | `#64748B` | Labels, captions |

---

## Typography

### Font Family

**Inter** - A highly legible, professional sans-serif designed for screens.

```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```

### Type Scale

| Size Token | Value | Usage |
|------------|-------|-------|
| `--font-size-xs` | 0.75rem (12px) | Captions, fine print |
| `--font-size-sm` | 0.875rem (14px) | Labels, nav items, body small |
| `--font-size-base` | 1rem (16px) | Body text |
| `--font-size-lg` | 1.125rem (18px) | Lead paragraphs |
| `--font-size-xl` | 1.25rem (20px) | Card titles |
| `--font-size-2xl` | 1.5rem (24px) | Section subtitles |
| `--font-size-3xl` | 2rem (32px) | Section titles (mobile) |
| `--font-size-4xl` | 2.5rem (40px) | Section titles |
| `--font-size-5xl` | 3.5rem (56px) | Hero headline |

### Font Weights

- **400 (Regular)**: Body text, descriptions
- **500 (Medium)**: Buttons, nav items, emphasis
- **600 (Semibold)**: Card titles, labels
- **700 (Bold)**: Headlines, section titles

---

## Spacing System

Based on 4px grid with semantic tokens:

| Token | Value | Common Usage |
|-------|-------|--------------|
| `--space-1` | 4px | Icon gaps |
| `--space-2` | 8px | Tight spacing |
| `--space-3` | 12px | Button padding |
| `--space-4` | 16px | Standard gaps |
| `--space-6` | 24px | Section padding (mobile) |
| `--space-8` | 32px | Card padding |
| `--space-10` | 40px | Between grid items |
| `--space-12` | 48px | Section spacing (small) |
| `--space-16` | 64px | Section spacing |
| `--space-20` | 80px | Hero padding |
| `--space-24` | 96px | Section padding |

---

## Layout

### Container

- **Max width**: 1200px
- **Horizontal padding**: 24px (mobile), scales up
- **Centered**: auto margins

### Grid System

Flexible CSS Grid with responsive breakpoints:

```
Desktop (>968px):  Multiple columns (2-5 depending on section)
Tablet (768-968px): 2 columns or stacked
Mobile (<768px):    Single column
```

### Breakpoints

| Name | Width | Usage |
|------|-------|-------|
| Mobile | < 480px | Single column, stacked CTAs |
| Small Tablet | 480-640px | Feature cards single column |
| Tablet | 640-768px | Navigation collapses |
| Desktop | 768-968px | 2-column layouts |
| Wide | > 968px | Full multi-column layouts |

---

## Components

### 1. Header / Navigation

**Structure:**
- Fixed position with backdrop blur
- Height: 72px
- Logo left, nav center, actions right

**Desktop Nav:**
- Ghost button style links
- Hover: subtle background
- Dropdowns for Product/Solutions/Resources

**Mobile Nav:**
- Hamburger menu (hidden on desktop)
- Slide-out or full-screen overlay
- Keep primary CTA visible

**Actions:**
- Sign in (ghost)
- Request demo (secondary/outline)
- Get started (primary)

### 2. Hero Section

**Layout:** Two-column grid (content | visual)

**Content Side:**
- Trust badge (user count)
- Two-line headline with accent color
- Supporting paragraph (2-3 sentences max)
- CTA buttons (primary + secondary with icon)
- Stats row (3 metrics with labels)

**Visual Side:**
- Product screenshot/video
- Floating notification card (social proof)
- Subtle shadow and border radius

**Mobile:** Single column, content first

### 3. Logo Strip (Social Proof)

**Design:**
- Subtle section with borders top/bottom
- Uppercase label: "Trusted by leading construction teams"
- Grayscale logos, color on hover
- Flex wrap with generous gaps

### 4. Feature Cards

**Layout:** 3-column grid

**Card Structure:**
- Icon in colored container (48x48px)
- Title (font-size-xl, semibold)
- Description (2-3 lines)
- Benefit list (checkmarks)

**Interaction:**
- Hover: lift (translateY -4px), shadow, accent border
- Focus: visible outline for accessibility

### 5. Showcase Sections (Alternating)

**Layout:** 2-column grid, alternating image position

**Content:**
- Small label (uppercase, accent color)
- Section title (font-size-3xl)
- Description paragraph
- "Learn more" link/button

**Image:**
- Screenshot or illustration
- Large border radius
- Subtle shadow

### 6. Testimonial Cards

**Layout:** 3-column grid (1 column on mobile)

**Card Structure:**
- Quote text (italic)
- Author section:
  - Avatar (initials fallback)
  - Name (semibold)
  - Role + Company

### 7. CTA Section

**Design:**
- Dark gradient background (primary color)
- Centered content
- White/light text
- Inverted button colors

### 8. Footer

**Layout:** 5-column grid (brand + 4 link columns)

**Structure:**
- Brand column: Logo, tagline
- Link columns: Product, Solutions, Resources, Company
- Bottom bar: Copyright, legal links

---

## Interaction & Animation

### Transitions

All interactive elements use smooth transitions:

```css
--transition-fast: 150ms ease;   /* Hovers, focus */
--transition-base: 200ms ease;   /* State changes */
--transition-slow: 300ms ease;   /* Complex animations */
```

### Hover States

- **Buttons**: Slight lift, shadow increase
- **Cards**: Lift, shadow, optional border color change
- **Links**: Color shift to primary
- **Logos**: Grayscale to color

### Scroll Behavior

```css
scroll-behavior: smooth;
```

### Reduced Motion

Respect user preferences:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Shadows

| Token | Value | Usage |
|-------|-------|-------|
| `--shadow-sm` | `0 1px 2px rgb(0 0 0 / 0.05)` | Subtle depth |
| `--shadow-md` | `0 4px 6px -1px rgb(0 0 0 / 0.1)` | Cards, buttons |
| `--shadow-lg` | `0 10px 15px -3px rgb(0 0 0 / 0.1)` | Hover states |
| `--shadow-xl` | `0 20px 25px -5px rgb(0 0 0 / 0.1)` | Hero images |

---

## Border Radius

| Token | Value | Usage |
|-------|-------|-------|
| `--radius-sm` | 6px | Small elements, badges |
| `--radius-md` | 8px | Buttons, inputs |
| `--radius-lg` | 12px | Cards |
| `--radius-xl` | 16px | Large cards, images |
| `--radius-full` | 9999px | Avatars, pills |

---

## Accessibility Checklist

- [ ] Color contrast meets WCAG AA (4.5:1 for text)
- [ ] Focus states visible on all interactive elements
- [ ] Skip-to-content link for keyboard users
- [ ] Semantic HTML (proper heading hierarchy)
- [ ] Alt text for all images
- [ ] ARIA labels for icon buttons
- [ ] Touch targets minimum 44x44px on mobile
- [ ] Reduced motion media query support

---

## Implementation Notes

### Next.js Migration

The prototype uses vanilla HTML/CSS. For Next.js implementation:

1. **CSS Approach Options:**
   - CSS Modules (current site uses this)
   - Tailwind CSS (faster iteration)
   - Styled Components / Emotion

2. **Component Structure:**
   ```
   components/
   ├── layout/
   │   ├── Header.tsx
   │   └── Footer.tsx
   ├── sections/
   │   ├── Hero.tsx
   │   ├── LogoStrip.tsx
   │   ├── Features.tsx
   │   ├── Showcase.tsx
   │   ├── Testimonials.tsx
   │   └── CTA.tsx
   └── ui/
       ├── Button.tsx
       ├── Card.tsx
       └── Badge.tsx
   ```

3. **Images:**
   - Use Next.js `<Image>` component
   - Provide multiple sizes via srcSet
   - Add blur placeholders for LCP images

4. **Fonts:**
   - Use `next/font/google` for Inter
   - Preload for performance

### Performance Targets

- **LCP**: < 2.5s
- **FID**: < 100ms
- **CLS**: < 0.1
- **Total Page Weight**: < 500KB (excluding images)

---

## Files Included

1. `redesign-prototype.html` - Full working prototype
2. `DESIGN-SPEC.md` - This document

---

## Key Differences from Current Design

| Aspect | Current | Redesign |
|--------|---------|----------|
| Color palette | Light teal/cream backgrounds | Navy/white with blue accents |
| Typography | Mixed weights, varied sizes | Consistent scale, Inter font |
| Hero | Text-heavy, video below | Split layout, stats visible |
| Social proof | Small logos below hero | Dedicated section, grayscale treatment |
| Features | Alternating text/image | Card grid for overview, then deep dives |
| CTA | Scattered throughout | Clear final CTA section |
| Footer | Complex multi-column | Simplified, scannable |
| Overall feel | Startup/friendly | Enterprise/trustworthy |

---

## Next Steps

1. Review prototype in browser (`redesign-prototype.html`)
2. Gather feedback on visual direction
3. Iterate on specific sections as needed
4. Plan phased implementation in Next.js codebase
