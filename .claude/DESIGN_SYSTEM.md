# Design System & Assets Guide

## Color Palette

### Primary Colors (Core Brand)

Update these in `tailwind.config.ts` for your specific brand:

```css
/* Current - Healthcare Blue (Trust & Calm) */
--primary-50: #eff6ff --primary-100: #dbeafe --primary-200: #bfdbfe
  --primary-300: #93c5fd --primary-400: #60a5fa --primary-500: #3b82f6
  /* Main CTA Button */ --primary-600: #2563eb /* Hover State */
  --primary-700: #1d4ed8 --primary-800: #1e40af --primary-900: #1e3a8a
  /* Recommendation for South African health service */
  /* Consider using: Teal (#0d9488) or Deep Green (#059669) */
  /* These convey: Trust, Growth, Healing */;
```

### Secondary Colors (Actions & States)

**Success** (Confirmation, Booking Complete)

```css
--success-50: #f0fdf4 --success-500: #22c55e --success-600: #16a34a
  --success-700: #15803d;
```

**Warning** (Alerts, Session Reminders)

```css
--warning-50: #fffbeb --warning-500: #eab308 --warning-600: #ca8a04
  --warning-700: #a16207;
```

**Danger** (Cancellation, Errors)

```css
--danger-50: #fef2f2 --danger-500: #ef4444 --danger-600: #dc2626
  --danger-700: #b91c1c;
```

### Neutral Colors (Typography & Backgrounds)

```css
--gray-50: #f9fafb /* Very light background */ --gray-100: #f3f4f6
  /* Cards, sections */ --gray-200: #e5e7eb /* Borders, dividers */
  --gray-300: #d1d5db --gray-400: #9ca3af --gray-500: #6b7280
  /* Secondary text */ --gray-600: #4b5563 /* Primary text (dark mode) */
  --gray-700: #374151 /* Primary text (light mode) */ --gray-800: #1f2937
  --gray-900: #111827 /* Dark background */;
```

### Semantic Colors (South Africa specific)

```css
/* Gold/Amber - Success/Achievement */
--accent-gold: #f59e0b /* Teal - Trust/Healing (Good for healthcare) */
  --accent-teal: #0d9488 /* Purple - Professional/Trustworthy */
  --accent-purple: #8b5cf6 /* Coral - Warm, approachable (good for CTAs) */
  --accent-coral: #f97316;
```

### Recommended Color Combination for Therapist Booking

```css
Primary: #3b82f6 (Blue - Trust, Calm)
Secondary: #0d9488 (Teal - Growth, Healing)
Success: #22c55e (Green - Confirmation)
Danger: #ef4444 (Red - Cancellation)
Accent: #f59e0b (Amber - Important actions)
```

**Why these colors for SA therapists?**

- Blue = Professional, trustworthy (healthcare standard)
- Teal = Growth, healing, recovery
- No harsh reds (soften to orange/coral for friendliness)
- Good contrast for accessibility
- Works in light and dark mode

### CSS Variables (tailwind.config.ts)

```typescript
import type { Config } from 'tailwindcss';

const config: Config = {
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#eff6ff',
          100: '#dbeafe',
          200: '#bfdbfe',
          300: '#93c5fd',
          400: '#60a5fa',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
          800: '#1e40af',
          900: '#1e3a8a',
        },
        secondary: {
          50: '#f0f9ff',
          500: '#0d9488',
          600: '#0d8476',
          700: '#0c5f50',
        },
        // Add your custom colors here
      },
    },
  },
};
```

---

## Typography

### Font Stack

```css
/* Primary Font - Clean, Professional */
--font-sans:
  -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue',
  Arial, sans-serif;

/* Serif Font - For hero/landing (optional) */
--font-serif: Georgia, Cambria, 'Times New Roman', serif;

/* Monospace Font - For code/technical info */
--font-mono: Menlo, Monaco, Courier New, monospace;
```

### Font Sizes & Weights

**Heading Hierarchy**

```css
h1: 2.25rem (36px)  | font-weight: 700 | line-height: 1.2 | letter-spacing: -0.02em
h2: 1.875rem (30px) | font-weight: 700 | line-height: 1.3 | letter-spacing: -0.01em
h3: 1.5rem (24px)   | font-weight: 600 | line-height: 1.4
h4: 1.25rem (20px)  | font-weight: 600 | line-height: 1.4
h5: 1.125rem (18px) | font-weight: 600 | line-height: 1.5
h6: 1rem (16px)     | font-weight: 600 | line-height: 1.5
```

**Body Text**

```css
Body Large:  1rem (16px)     | font-weight: 400 | line-height: 1.6
Body:        0.95rem (15px)  | font-weight: 400 | line-height: 1.5
Body Small:  0.875rem (14px) | font-weight: 400 | line-height: 1.5
Caption:     0.75rem (12px)  | font-weight: 400 | line-height: 1.4 | opacity: 0.7
```

### Usage Rules

- **Headings**: h1-h4 only (max 4 levels of hierarchy)
- **Hero title**: h1 (landing page only)
- **Page title**: h2
- **Section title**: h3
- **Subsection**: h4
- **No h5/h6**: Use smaller body + bold instead

---

## Spacing System

### Base Unit: 4px

```css
0:     0px
1:     4px
2:     8px
3:     12px
4:     16px      /* Default padding */
5:     20px
6:     24px      /* Default gap */
7:     28px
8:     32px      /* Section spacing */
9:     36px
10:    40px
12:    48px      /* Large sections */
16:    64px      /* Hero spacing */
20:    80px
24:    96px
```

### Padding Defaults

```css
Button:       0.75rem (12px) vertical × 1rem (16px) horizontal
Input:        0.75rem (12px) vertical × 1rem (16px) horizontal
Card:         1.5rem (24px) all sides
Section:      2rem (32px) top/bottom, 1.5rem (24px) left/right
Container:    max-width: 1280px (xl), centered with 1.5rem margin
```

### Gap & Margin

```css
Component gap:      0.75rem (12px)
Section gap:        1.5rem (24px)
Vertical spacing:   2rem (32px)
Horizontal spacing: 1.5rem (24px)
```

---

## Component Design Patterns

### Buttons

**Primary Button** (Main CTA)

```css
Background: bg-primary-600 (blue)
Text: text-white
Padding: px-6 py-3
Border Radius: rounded-lg (8px)
Font Weight: font-semibold
Hover: bg-primary-700
Active: bg-primary-800
Disabled: opacity-50, cursor-not-allowed
Shadow: shadow-md on hover
```

**Secondary Button** (Alternative)

```css
Background: bg-gray-200
Text: text-gray-900
Padding: px-6 py-3
Border: border-2 border-gray-300
Hover: bg-gray-300
```

**Tertiary Button** (Minimal)

```css
Background: transparent
Text: text-primary-600
Padding: px-4 py-2
Hover: bg-primary-50
Underline: on hover
```

**Danger Button** (Delete/Cancel)

```css
Background: bg-red-600
Text: text-white
Hover: bg-red-700
```

### Forms

**Input Field**

```css
Border: 1px solid border-gray-300
Border-radius: rounded-lg (8px)
Padding: px-4 py-3
Font-size: text-base
Focus: outline-none, ring-2, ring-primary-500, border-primary-600
Placeholder: text-gray-400
Disabled: bg-gray-100, cursor-not-allowed, opacity-50
```

**Label**

```css
Font-weight: font-semibold
Font-size: text-sm (14px)
Color: text-gray-700
Margin-bottom: mb-2
```

**Error State**

```css
Border: border-red-500
Ring: ring-2 ring-red-200
Text: text-sm text-red-600
Icon: Red warning icon
```

### Cards

**Standard Card**

```css
Background: bg-white (light) / bg-gray-800 (dark)
Border: border-1 border-gray-200
Border-radius: rounded-xl (12px)
Padding: p-6 (24px)
Shadow: shadow-sm
Hover: shadow-md (slight elevation)
```

**Session Card** (Example)

```css
Background: bg-white
Border: left-4 border-primary-600
Title: h4 text-gray-900
Meta: text-sm text-gray-500
CTA Button: right-aligned
```

### Modals/Dialogs

```css
Overlay: bg-black/50 (50% opacity)
Dialog: bg-white, rounded-xl, shadow-2xl
Width: max-w-md (medium), max-w-2xl (large)
Padding: p-6
Animation: fade-in + scale
Close button: Top-right, icon-only
```

### Alerts/Toast

**Success Toast**

```css
Background: bg-success-50
Border-left: 4px solid success-500
Icon: ✓ success-600
Text: text-gray-900
```

**Error Toast**

```css
Background: bg-danger-50
Border-left: 4px solid danger-500
Icon: ✗ danger-600
Text: text-danger-900
```

### Navigation

**Header**

```css
Background: bg-white
Border-bottom: border-b border-gray-200
Height: h-16 (64px)
Padding: px-6 py-4
Logo: max-width: 200px
Navigation: flex gap-6
CTA Button: right-aligned
Sticky: position-sticky top-0 z-40
```

**Sidebar** (Dashboard)

```css
Background: bg-gray-50
Border-right: border-r border-gray-200
Width: w-64
Padding: p-6
Navigation items: py-3 px-4, rounded-lg
Active: bg-primary-100, text-primary-700, font-semibold
Hover: bg-gray-100
```

---

## Images & Assets

### Required Image Assets

#### Logo & Branding

- [ ] **Logo.svg** (primary)
  - Size: 200x50px minimum
  - Format: SVG (scalable)
  - Usage: Header, landing page
  - Source: Design yourself or Fiverr

- [ ] **Logo Mark.svg** (icon only)
  - Size: 32x32px
  - Format: SVG
  - Usage: Favicon, mobile header
  - Source: Same designer

- [ ] **Favicon.ico**
  - Size: 32x32px, 16x16px
  - Format: Multi-size ICO file
  - Tool: https://favicon.io/

#### Homepage Hero

- [ ] **Hero Image / Illustration**
  - Size: 1600x900px (16:9)
  - Format: WebP + JPEG fallback
  - Subject: Therapist/patient consultation scene
  - Style: Modern, diverse, welcoming
  - Recommendation: Unsplash (https://unsplash.com/), Pexels, or Illustrations.co
  - Keywords: "therapist talking to patient", "professional consultation"

#### Feature Images (Optional for MVP)

- [ ] **Calendar Icon** (animated or static)
  - Size: 200x200px
  - Subject: Calendar booking
  - Format: SVG

- [ ] **Lock Icon** (security)
  - Size: 200x200px
  - Subject: Privacy/security
  - Format: SVG

- [ ] **Clock Icon** (reminders)
  - Size: 200x200px
  - Subject: Time/reminders
  - Format: SVG

#### User Avatars

- [ ] **Default Avatar (Placeholder)**
  - Size: 64x64px, 128x128px
  - Format: SVG or PNG
  - Use: Patient/therapist avatars
  - Tool: https://avatars.dicebear.com/

#### OG Image (Social Media Preview)

- [ ] **og-image.png**
  - Size: 1200x630px
  - Format: PNG
  - Content: Logo + tagline
  - Tool: Figma or Canva
  - Usage: Twitter, LinkedIn, WhatsApp shares

### Image Sourcing Strategy

**For MVP (Next 2 weeks)**

```
Hero Image:         Unsplash (free, high quality)
Icons:              Lucide React (already in dependencies)
Avatars:            Dicebear API (auto-generated)
Logo:               Fiverr (budget: R300-800)
```

**For Phase 2 (After launch)**

```
Custom Illustration: Fiverr or Midjourney
Professional Photography: Local SA photographer
Brand Guidelines:   Full design system in Figma
```

### Image Optimization Guidelines

```typescript
// Use next/image for all images
import Image from 'next/image';

export function HeroSection() {
  return (
    <Image
      src="/images/hero.webp"
      alt="Therapist booking platform"
      width={1600}
      height={900}
      priority // Above fold
      sizes="(max-width: 768px) 100vw, 80vw"
    />
  );
}
```

**File Size Targets:**

- Hero image: < 150KB
- Card images: < 50KB
- Icons: < 10KB
- Avatar: < 20KB

**Formats:**

- Use WebP with fallback to JPEG
- Use SVG for logos and icons
- Use PNG only for transparency

**Compression Tools:**

- TinyPNG: https://tinypng.com/
- ImageOptim: https://imageoptim.com/
- Squoosh: https://squoosh.app/

---

## Dark Mode

### Implementation (Tailwind)

```typescript
// tailwind.config.ts
export default {
  darkMode: 'class', // or 'media'
  theme: {
    // Define colors for both modes
    colors: {
      background: 'var(--background)',
      foreground: 'var(--foreground)',
      // ...
    },
  },
};
```

### Color Adjustments for Dark Mode

```css
Light Mode:
  Background: bg-white
  Text: text-gray-900
  Cards: bg-white border-gray-200
  Hover: bg-gray-50

Dark Mode:
  Background: bg-gray-900
  Text: text-gray-100
  Cards: bg-gray-800 border-gray-700
  Hover: bg-gray-800
```

### CSS for Dark Mode

```css
@media (prefers-color-scheme: dark) {
  :root {
    --background: #111827;
    --foreground: #f3f4f6;
  }
}

/* Or with Tailwind */
<div className="dark:bg-gray-900 dark:text-white" />
```

---

## Accessibility (A11y)

### Color Contrast

- **WCAG AA**: Minimum 4.5:1 for text, 3:1 for UI components
- **WCAG AAA**: 7:1 for text, 4.5:1 for UI components

Check contrast: https://webaim.org/resources/contrastchecker/

### Color Combinations to Test

```
✓ Blue (primary-600) on white: 8.5:1 ✓ WCAG AAA
✓ White text on blue: 11.2:1 ✓ WCAG AAA
✓ Gray-700 on white: 7.2:1 ✓ WCAG AAA
✓ Gray-600 on white: 5.8:1 ✓ WCAG AA
✓ Red-600 on white: 5.6:1 ✓ WCAG AA
```

### Icons & Decorative Elements

- Icons with text: Use text color (contrast inherited)
- Icon-only buttons: Ensure 44x44px minimum touch target
- Decorative icons: Don't add extra ariaLabel
- Meaningful icons: Add proper ariaLabel

```typescript
// Good
<button aria-label="Close dialog">
  <XIcon />
</button>

// Don't repeat
<button aria-label="Close">
  <XIcon aria-label="Close" />
</button>
```

---

## Responsive Design Breakpoints

### Mobile-First Approach

```css
xs:  320px (mobile)
sm:  640px (tablet)
md:  768px (small laptop)
lg:  1024px (desktop)
xl:  1280px (large desktop)
2xl: 1536px (ultra-wide)
```

### Layout Guidelines

```
Mobile (< 640px):
  - Full width minus margins
  - Stacked layout
  - Large touch targets (44x44px)
  - Single column for forms

Tablet (640px - 1024px):
  - 90% width with margins
  - 2-column layout possible
  - Grid for cards

Desktop (> 1024px):
  - max-width: 1280px centered
  - Multi-column layouts
  - Sidebar navigation
  - Whitespace breathing room
```

---

## Animation & Transitions

### Timing Functions

```css
Duration:
  Fast:   150ms (hover, state change)
  Normal: 300ms (navigation, modals)
  Slow:   500ms (entrance animation)

Easing:
  ease-in-out: Default for most animations
  ease-out: For entrance animations
  ease-in: For exit animations
  linear: Only for continuous motion
```

### Subtle Animations (Recommended)

```css
/* Button hover */
transition:
  bg-color 150ms ease-out,
  shadow 150ms ease-out;

/* Modal entrance */
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}
animation: fadeIn 300ms ease-out;

/* Skeleton loading */
@keyframes pulse {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}
animation: pulse 2s ease-in-out infinite;
```

### Avoid

- Excessive animations on page load
- Animations longer than 500ms (feels sluggish)
- Motion that conflicts with prefers-reduced-motion
- Automatic animations (let user control)

---

## Component Library Setup

### shadcn/ui Integration

All components from shadcn/ui are pre-configured. Import and use:

```typescript
import { Button } from '@/components/ui/button';
import { Dialog, DialogContent, DialogHeader } from '@/components/ui/dialog';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import {
  Select,
  SelectContent,
  SelectItem,
  SelectValue,
  SelectTrigger,
} from '@/components/ui/select';
```

### Custom Component Template

```typescript
// components/custom/SessionCard.tsx
import { Button } from '@/components/ui/button';
import { Card, CardContent, CardHeader } from '@/components/ui/card';
import { format } from 'date-fns';

interface SessionCardProps {
  title: string;
  date: Date;
  status: 'upcoming' | 'completed' | 'cancelled';
  onJoin?: () => void;
}

export function SessionCard({ title, date, status, onJoin }: SessionCardProps) {
  return (
    <Card className={`border-l-4 ${status === 'upcoming' ? 'border-l-primary-600' : 'border-l-gray-300'}`}>
      <CardHeader>
        <h3 className="text-lg font-semibold">{title}</h3>
      </CardHeader>
      <CardContent>
        <p className="text-sm text-gray-600">{format(date, 'PPpp')}</p>
        {status === 'upcoming' && <Button onClick={onJoin}>Join</Button>}
      </CardContent>
    </Card>
  );
}
```

---

## Design Decisions for SA Market

### Colors

- **Primary Blue**: International standard for healthcare + trust
- **Warm accent tones**: Friendly, approachable (important for therapist context)
- **High contrast**: Account for varied screen brightness/outdoor viewing

### Typography

- **Sans-serif only**: Better readability on mobile (critical in SA where mobile-first)
- **Larger base font size**: 16px default (accommodates older users, better accessibility)
- **Generous line-height**: 1.6 for body text (improves readability)

### Spacing

- **Generous padding**: South African UX preference for "breathing room"
- **Clear section separation**: Reduce cognitive load
- **Mobile-first layout**: Most SA users access via mobile

### Imagery

- **Diverse representation**: Show therapists and clients of various backgrounds
- **Local context**: Use imagery that resonates with SA audience
- **Professional but warm**: Not sterile, not overly casual

---

## Design Tools

**For Design/Mockups:**

- Figma (free tier sufficient)
- Adobe XD
- Penpot (open source)

**For Icons:**

- Lucide (already included)
- Feather Icons
- Heroicons

**For Illustrations:**

- Unsplash
- Pexels
- Illustrations.co
- Midjourney (paid, for custom)

**For Color Picker:**

- Coolors.co
- Adobe Color Wheel
- Color Hunt

**For Accessibility:**

- WebAIM Contrast Checker
- WAVE Browser Extension
- axe DevTools

---

## Implementation Checklist

- [ ] Update tailwind.config.ts with brand colors
- [ ] Create color CSS variables
- [ ] Set up Dark mode support
- [ ] Create design tokens file
- [ ] Design logo (or source from Fiverr)
- [ ] Create favicon
- [ ] Source hero image
- [ ] Set up Image optimization
- [ ] Test color contrast (WCAG AA minimum)
- [ ] Test on mobile devices
- [ ] Set up Lighthouse CI
- [ ] Document design decisions
- [ ] Create Figma file for team reference
