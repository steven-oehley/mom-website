# claude.md - Project Context & Conventions

This file documents project structure, code patterns, naming conventions, and architectural decisions to help AI assistants (and future developers) understand the codebase.

---

## Project Identity

**Name**: Therapist Booking SaaS
**Stack**: Next.js 15 + React 19 + TypeScript + Tailwind CSS + shadcn/ui
**Target**: Solo therapists in South Africa (but globally applicable)
**Timeframe**: MVP in 4-6 weeks
**Hosting**: Vercel (paid tier required for cron jobs)

---

## Directory Structure

```
therapist-booking/
├── app/                           # Next.js 15 app router
│   ├── (auth)/                   # Auth route group
│   │   ├── signin/page.tsx
│   │   ├── signup/page.tsx
│   │   └── oauth/callback/page.tsx
│   │
│   ├── (public)/                 # Public marketing routes
│   │   ├── page.tsx              # Landing page
│   │   ├── therapist/
│   │   │   └── [id]/page.tsx     # Public therapist profile
│   │   └── booking/
│   │       ├── [therapistId]/page.tsx  # Booking form
│   │       ├── success/page.tsx
│   │       └── cancelled/page.tsx
│   │
│   ├── (dashboard)/              # Protected therapist dashboard
│   │   ├── layout.tsx            # Shared dashboard layout
│   │   ├── page.tsx              # Dashboard home
│   │   ├── sessions/page.tsx
│   │   ├── availability/page.tsx
│   │   ├── settings/page.tsx
│   │   ├── payments/page.tsx
│   │   └── patients/page.tsx
│   │
│   ├── api/                      # API routes
│   │   ├── auth/
│   │   │   └── [...betterauth]/route.ts
│   │   ├── bookings/
│   │   │   ├── route.ts          # POST create, GET list
│   │   │   ├── [id]/route.ts
│   │   │   └── slots/route.ts    # GET available slots
│   │   ├── therapist/
│   │   │   ├── profile/route.ts
│   │   │   └── availability/route.ts
│   │   ├── payments/
│   │   │   ├── create/route.ts
│   │   │   ├── webhook/route.ts
│   │   │   └── [id]/route.ts
│   │   └── cron/
│   │       └── send-reminders/route.ts
│   │
│   └── layout.tsx                # Root layout
│
├── components/                   # React components (shadcn + custom)
│   ├── ui/                      # shadcn/ui components (auto-imported)
│   ├── common/                  # Reusable custom components
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   ├── Navigation.tsx
│   │   └── LoadingSpinner.tsx
│   ├── auth/                    # Auth-related components
│   │   ├── SignInForm.tsx
│   │   ├── SignUpForm.tsx
│   │   └── GoogleOAuthButton.tsx
│   ├── booking/                 # Booking-related components
│   │   ├── DatePicker.tsx
│   │   ├── TimeSlotSelector.tsx
│   │   ├── BookingForm.tsx
│   │   └── BookingSummary.tsx
│   ├── dashboard/               # Dashboard components
│   │   ├── SessionsList.tsx
│   │   ├── AvailabilityEditor.tsx
│   │   ├── StatsCard.tsx
│   │   └── SessionDetails.tsx
│   └── payments/                # Payment components
│       ├── PolarCheckout.tsx
│       └── PaymentStatus.tsx
│
├── lib/                         # Utilities & helpers
│   ├── db.ts                   # Prisma client & DB helpers
│   ├── auth.ts                 # BetterAuth config & helpers
│   ├── google.ts               # Google Calendar & Meet API
│   ├── resend.ts               # Resend email templates
│   ├── polar.ts                # Polar payment helpers
│   ├── utils.ts                # General utilities
│   ├── constants.ts            # App constants
│   ├── validations/            # Zod schemas
│   │   ├── auth.ts
│   │   ├── booking.ts
│   │   └── payment.ts
│   └── actions/                # Server actions (prefer over API routes)
│       ├── auth.ts             # registerTherapist, loginTherapist, etc.
│       ├── bookings.ts         # createBooking, cancelBooking, etc.
│       ├── payments.ts         # createCheckoutSession, verifyPayment, etc.
│       ├── emails.ts           # sendBookingConfirmation, etc.
│       └── google.ts           # syncCalendarAvailability, etc.
│
├── prisma/
│   ├── schema.prisma           # Database schema
│   └── migrations/             # Database migrations
│
├── public/                     # Static assets
│   ├── images/
│   │   ├── logo.svg
│   │   ├── og-image.png
│   │   └── therapist-placeholder.png
│   └── fonts/                  # Custom fonts (if any)
│
├── styles/                     # Global styles
│   └── globals.css             # Tailwind + custom CSS
│
├── hooks/                      # Custom React hooks
│   ├── useAuth.ts              # Auth context hook
│   ├── useTherapistProfile.ts
│   ├── useAvailability.ts
│   └── usePaymentStatus.ts
│
├── context/                    # React context providers
│   └── AuthContext.tsx         # Auth provider
│
├── types/                      # TypeScript types & interfaces
│   ├── index.ts                # Export all types
│   ├── user.ts                 # User-related types
│   ├── booking.ts              # Booking types
│   └── payment.ts              # Payment types
│
├── middleware.ts               # Next.js middleware (auth checks)
├── next.config.js              # Next.js configuration
├── tailwind.config.ts          # Tailwind CSS config
├── tsconfig.json               # TypeScript config
├── .eslintrc.json              # ESLint config
├── .prettier.json              # Prettier config
├── vercel.json                 # Vercel cron config
├── .env.example                # Environment variables template
└── package.json                # Dependencies
```

---

## Code Patterns & Conventions

### 1. File Naming

- **Components**: PascalCase (e.g., `BookingForm.tsx`)
- **Pages**: lowercase with kebab-case or PascalCase in folders (Next.js convention)
- **Utils/helpers**: camelCase (e.g., `calculateAvailableSlots.ts`)
- **Types**: PascalCase (e.g., `Therapist.ts`, `Booking.ts`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `TIMEZONES.ts`)

### 2. Component Structure

```typescript
// Always export the component at the bottom
// Use 'use client' at the top if it's a client component
'use client';

import { FC } from 'react';
import { Button } from '@/components/ui/button';

interface BookingFormProps {
  therapistId: string;
  onSuccess?: () => void;
}

/**
 * BookingForm component for patients to book sessions
 * Handles date/time selection and patient info submission
 */
export const BookingForm: FC<BookingFormProps> = ({
  therapistId,
  onSuccess,
}) => {
  // Component logic
  return <div>{/* JSX */}</div>;
};

export default BookingForm;
```

### 3. Server Actions Pattern

```typescript
// lib/actions/bookings.ts
'use server';

import { auth } from '@/lib/auth';
import { db } from '@/lib/db';
import { createBookingSchema } from '@/lib/validations/booking';

export async function createBooking(formData: FormData) {
  try {
    // 1. Validate input
    const parsed = createBookingSchema.parse(Object.fromEntries(formData));

    // 2. Check auth/permissions
    const session = await auth();
    if (!session?.user) throw new Error('Unauthorized');

    // 3. Database operation
    const booking = await db.session.create({
      data: {
        therapistId: parsed.therapistId,
        patientId: parsed.patientId,
        startTime: parsed.startTime,
        endTime: parsed.endTime,
      },
    });

    // 4. Side effects (emails, integrations)
    await sendBookingConfirmation(booking);
    await createGoogleCalendarEvent(booking);

    // 5. Return result
    return { success: true, bookingId: booking.id };
  } catch (error) {
    return { success: false, error: error.message };
  }
}
```

### 4. API Route Pattern (when server actions aren't enough)

```typescript
// app/api/payments/webhook/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { verifyPolarWebhook } from '@/lib/polar';

export async function POST(req: NextRequest) {
  try {
    const body = await req.json();

    // Verify webhook signature
    const isValid = await verifyPolarWebhook(
      body,
      req.headers.get('x-webhook-signature'),
    );
    if (!isValid)
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });

    // Process webhook
    await handlePaymentCompleted(body);

    return NextResponse.json({ success: true });
  } catch (error) {
    console.error('Webhook error:', error);
    return NextResponse.json({ error: 'Internal error' }, { status: 500 });
  }
}
```

### 5. Protected Routes (Middleware)

```typescript
// middleware.ts
import { NextRequest, NextResponse } from 'next/server';
import { auth } from '@/lib/auth';

export async function middleware(req: NextRequest) {
  const session = await auth();

  // Protect dashboard routes
  if (req.nextUrl.pathname.startsWith('/dashboard')) {
    if (!session?.user) {
      return NextResponse.redirect(new URL('/signin', req.url));
    }
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*', '/api/protected/:path*'],
};
```

### 6. Zod Validation Pattern

```typescript
// lib/validations/booking.ts
import { z } from 'zod';

export const createBookingSchema = z
  .object({
    therapistId: z.string().cuid('Invalid therapist'),
    patientEmail: z.string().email('Invalid email'),
    patientName: z.string().min(2).max(100),
    patientPhone: z.string().optional(),
    startTime: z.coerce
      .date()
      .refine((d) => d > new Date(), 'Date must be in future'),
    endTime: z.coerce.date(),
    notes: z.string().max(500).optional(),
  })
  .refine((data) => data.endTime > data.startTime, {
    message: 'End time must be after start time',
    path: ['endTime'],
  });

export type CreateBooking = z.infer<typeof createBookingSchema>;
```

### 7. Type Safety Pattern

```typescript
// types/booking.ts
import { Session } from '@prisma/client';

export type BookingWithDetails = Session & {
  therapist: {
    name: string;
    email: string;
  };
  patient: {
    name: string;
    email: string;
  };
};

export type AvailableSlot = {
  startTime: Date;
  endTime: Date;
  therapistId: string;
};
```

### 8. Error Handling Pattern

```typescript
// Always use custom error class for consistency
class TherapistBookingError extends Error {
  constructor(
    public code: string,
    message: string,
    public statusCode: number = 400,
  ) {
    super(message);
    this.name = 'TherapistBookingError';
  }
}

// Usage
throw new TherapistBookingError(
  'BOOKING_CONFLICT',
  'Time slot already booked',
  409,
);
```

### 9. Async Data Fetching (Server Components)

```typescript
// app/(dashboard)/sessions/page.tsx
async function SessionsPage() {
  // Server component - fetch data directly
  const session = await auth();

  const sessions = await db.session.findMany({
    where: { therapistId: session.user.id },
    include: { patient: true },
    orderBy: { startTime: 'asc' },
  });

  return <SessionsList sessions={sessions} />;
}
```

---

## BetterAuth Configuration

```typescript
// lib/auth.ts
import { betterAuth } from 'better-auth';
import { prismaAdapter } from 'better-auth/adapters/prisma';
import { db } from './db';

export const auth = betterAuth({
  database: prismaAdapter(db),
  emailAndPassword: {
    enabled: true,
    minPasswordLength: 8,
  },
  oauth2: {
    providers: [
      {
        id: 'google',
        clientId: process.env.GOOGLE_CLIENT_ID,
        clientSecret: process.env.GOOGLE_CLIENT_SECRET,
        scopes: [
          'openid',
          'profile',
          'email',
          'https://www.googleapis.com/auth/calendar',
        ],
      },
    ],
  },
  trusted: {
    allowInsecureOrigin: process.env.NODE_ENV === 'development',
  },
});
```

---

## Styling Approach

### Color System (Tailwind + Custom)

- **Primary**: Blue-600 for buttons and CTAs
- **Secondary**: Gray-600 for secondary actions
- **Success**: Green-600 for confirmations
- **Danger**: Red-600 for cancellations/errors
- **Warning**: Amber-600 for alerts
- **Background**: White (light mode), Dark gray (dark mode)

### Component Styling

- Use shadcn/ui components where possible
- Extend with Tailwind utility classes
- Create custom CSS modules for complex layouts
- Keep component-scoped styles minimal

### Responsive Design

- Mobile-first approach
- Breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)
- Test on common devices (iPhone, iPad, Desktop)

---

## Testing Strategy

### Unit Tests (Vitest)

```typescript
// lib/__tests__/calculateAvailableSlots.test.ts
import { describe, it, expect } from 'vitest';
import { calculateAvailableSlots } from '@/lib/utils';

describe('calculateAvailableSlots', () => {
  it('should return available slots for a given day', () => {
    const slots = calculateAvailableSlots(
      new Date('2024-01-15'),
      '09:00',
      '17:00',
    );
    expect(slots.length).toBeGreaterThan(0);
  });
});
```

### Integration Tests

- Booking flow (select time → enter info → confirm)
- Payment flow (checkout → webhook → status update)
- Email sending (send → verify delivery)

### Manual Testing Checklist

- [ ] Therapist signup & profile setup
- [ ] Google Calendar connection
- [ ] Set availability
- [ ] Patient booking on public page
- [ ] Booking confirmation email
- [ ] Payment checkout
- [ ] Cron job sends reminder

---

## Performance & Optimization

### Image Optimization

- Use `next/image` for all images
- Provide multiple sizes for responsive images
- Lazy load below-the-fold images
- Use WebP format where possible

### Data Fetching

- Use server components for data fetching when possible
- Implement pagination for lists (bookings, sessions)
- Cache static data with `unstable_cache`
- Revalidate tags appropriately

### Bundle Size

- Code split large pages
- Lazy load heavy libraries (date-pickers, maps)
- Monitor bundle size with `@next/bundle-analyzer`

---

## ESLint & Code Quality

### ESLint Rules

```json
{
  "extends": ["next/core-web-vitals", "next/typescript"],
  "rules": {
    "react/jsx-no-undef": "error",
    "no-unused-vars": "warn",
    "prefer-const": "error",
    "@typescript-eslint/no-explicit-any": "error",
    "no-console": ["warn", { "allow": ["warn", "error"] }]
  }
}
```

### Prettier Format

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false
}
```

### Pre-commit Hooks (Husky)

```bash
# .husky/pre-commit
npm run lint
npm run type-check
```

---

## Git Workflow & Commits

### Branch Naming

- Feature: `feature/booking-form`
- Bug fix: `fix/payment-webhook`
- Hotfix: `hotfix/cron-job-crash`
- Release: `release/v1.0.0`

### Commit Messages

```
feat: Add Google Calendar sync
fix: Handle timezone conversion in availability slots
refactor: Simplify email template structure
docs: Update authentication flow documentation
test: Add unit tests for payment validation
chore: Update dependencies
```

### PR Process

1. Create branch from `main`
2. Make changes with descriptive commits
3. Test locally (run tests, build, preview)
4. Push and create PR
5. Request review
6. Squash merge to main
7. Delete branch

---

## Deployment Checklist

- [ ] All environment variables set in Vercel
- [ ] Database migrations run
- [ ] Emails tested (confirmation, reminder, receipt)
- [ ] Google OAuth configured for production domain
- [ ] Polar/Stripe webhook URLs updated
- [ ] Vercel Cron configured in vercel.json
- [ ] Monitoring set up (Sentry, LogRocket)
- [ ] Error tracking configured
- [ ] Domain DNS configured
- [ ] SSL certificate enabled
- [ ] Performance tested (Lighthouse > 80)
- [ ] Accessibility tested (WAVE, axe)
- [ ] Security headers configured (CSP, X-Frame-Options)
- [ ] Rate limiting enabled
- [ ] Backup strategy in place

---

## Key Decision Records

### 1. Why BetterAuth over NextAuth.js?

- Simpler setup for this use case
- Better TypeScript support out of the box
- Easier OAuth provider configuration

### 2. Why Vercel Cron over external cron service?

- No additional infrastructure
- Built-in to Next.js deployment
- Simple to manage with vercel.json

### 3. Why Server Actions over pure API routes?

- Type safety end-to-end
- Reduced boilerplate
- Easier to maintain
- Better for forms

### 4. Why Polar over Stripe?

- Simpler setup for indie developers
- Native ZAR support
- Lower compliance burden
- Can migrate to Stripe later

### 5. Why Google Calendar sync (read-only)?

- Therapist already manages availability there
- Avoid duplicate entry point
- True source of truth in Google Calendar
- Can extend to write later if needed

---

## Troubleshooting Guide

### Common Issues

**Issue**: "Email not sending"

- Check RESEND_API_KEY is valid
- Verify RESEND_FROM_EMAIL is verified in Resend dashboard
- Check Resend template IDs match

**Issue**: "Google Calendar sync fails"

- Verify GOOGLE_CLIENT_ID and SECRET are correct
- Check refresh token hasn't expired
- Ensure API is enabled in Google Cloud Console
- Check scope includes calendar

**Issue**: "Cron job not running"

- Verify vercel.json has correct path and schedule
- Check Vercel cron logs in dashboard
- Ensure production deployment (not preview)
- Verify environment variables exist in prod

**Issue**: "Payment webhook not received"

- Check webhook URL is correct in Polar dashboard
- Verify webhook secret matches in env
- Check request signature verification logic
- Look at Polar webhook logs

---

## Documentation References

- [Next.js 15 Docs](https://nextjs.org/docs)
- [Prisma Docs](https://www.prisma.io/docs/)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [shadcn/ui](https://ui.shadcn.com/)
- [Better Auth](https://www.betterauth.dev/)
- [Resend](https://resend.com/docs)
- [Polar Docs](https://docs.polar.sh/)
- [Google Calendar API](https://developers.google.com/calendar)
- [Vercel Cron](https://vercel.com/docs/cron-jobs)

---

## Quick Start Commands

```bash
# Setup
npm install
npx prisma migrate dev
npm run dev

# Database
npx prisma studio
npx prisma migrate reset

# Build & Test
npm run build
npm run lint
npm test

# Type checking
npm run type-check
```

---

## Contact & Maintainers

**Primary Developer**: You (Solo developer in South Africa)
**Deployment**: Vercel
**Database**: Vercel PostgreSQL or external Postgres
**Support**: Self-hosted documentation + code comments
