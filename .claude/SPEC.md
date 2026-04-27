# Therapist Booking SaaS - Project Specification

## Project Overview

A full-stack Next.js 15 booking system for therapists with integrated calendar sync, automated reminders, and payment processing. Designed for solo therapists in South Africa but globally accessible.

**Target user**: Independent therapists, counsellors, coaches
**Primary revenue**: Subscription or per-session commission
**MVP timeline**: 4-6 weeks
**Deployment**: Vercel (paid tier required for cron jobs)

---

## Technology Stack

### Core Framework
- **Next.js 15** with TypeScript
- **React 19** (latest)
- **Tailwind CSS 3.x** for styling
- **shadcn/ui** for component library
- **Vercel** for hosting and cron jobs

### Backend & Database
- **PostgreSQL** (Vercel Postgres or external)
- **Prisma ORM** for database access
- **Better Auth** for authentication
- **Zod** for runtime schema validation

### Third-party Services
- **Google Calendar API** - Sync therapist availability
- **Google Meet API** - Generate meeting links
- **Resend** - Transactional emails
- **Polar** or **Stripe** - Payment processing
- **Vercel Cron** - Scheduled reminder emails

### Development Tools
- **ESLint** with Next.js config
- **Prettier** for code formatting
- **TypeScript** strict mode
- **Vitest** for unit tests (optional, for payment logic)

---

## Database Schema

### Core Tables

#### `therapists`
```prisma
model Therapist {
  id                    String    @id @default(cuid())
  email                 String    @unique
  name                  String
  bio                   String?
  phone                 String?
  timezone              String    @default("Africa/Johannesburg")
  
  // Google integration
  googleCalendarId      String?   @unique
  googleRefreshToken    String?   @db.Text
  googleAccessToken     String?   @db.Text
  googleTokenExpiry     DateTime?
  
  // Business info
  sessionPrice          Int       // in cents (e.g., 40000 = R400)
  sessionDurationMins   Int       @default(60)
  currency              String    @default("ZAR")
  
  // Status
  isActive              Boolean   @default(true)
  createdAt             DateTime  @default(now())
  updatedAt             DateTime  @updatedAt
  
  // Relations
  availabilitySlots     AvailabilitySlot[]
  sessions              Session[]
  account               Account?
}
```

#### `patients`
```prisma
model Patient {
  id                    String    @id @default(cuid())
  email                 String    @unique
  name                  String
  phone                 String?
  timezone              String    @default("Africa/Johannesburg")
  
  // Preferences
  remindersEnabled      Boolean   @default(true)
  notes                 String?   @db.Text
  
  // Metadata
  createdAt             DateTime  @default(now())
  updatedAt             DateTime  @updatedAt
  
  // Relations
  sessions              Session[]
  payments              Payment[]
}
```

#### `sessions`
```prisma
model Session {
  id                    String    @id @default(cuid())
  therapistId           String
  therapist             Therapist @relation(fields: [therapistId], references: [id], onDelete: Cascade)
  
  patientId             String
  patient               Patient   @relation(fields: [patientId], references: [id], onDelete: Cascade)
  
  // Timing (stored in therapist's timezone)
  startTime             DateTime
  endTime               DateTime
  
  // Integration
  googleCalendarEventId String?   @unique
  googleMeetLink        String?
  
  // Status
  status                SessionStatus @default(BOOKED) // BOOKED, COMPLETED, CANCELLED
  cancellationReason    String?
  
  // Payment
  isPaid                Boolean   @default(false)
  payment               Payment?
  
  // Metadata
  notes                 String?   @db.Text
  reminderSentAt        DateTime?
  createdAt             DateTime  @default(now())
  updatedAt             DateTime  @updatedAt
  
  @@unique([therapistId, googleCalendarEventId])
}

enum SessionStatus {
  BOOKED
  COMPLETED
  CANCELLED
}
```

#### `availability_slots`
```prisma
model AvailabilitySlot {
  id                    String    @id @default(cuid())
  therapistId           String
  therapist             Therapist @relation(fields: [therapistId], references: [id], onDelete: Cascade)
  
  // Day of week (0 = Monday, 6 = Sunday)
  dayOfWeek             Int
  
  // Time range in HH:MM format
  startTime             String    // "09:00"
  endTime               String    // "17:00"
  
  // Exceptions (specific dates to exclude)
  isExceptionDate       Boolean   @default(false)
  exceptionDate         DateTime?
  
  createdAt             DateTime  @default(now())
  updatedAt             DateTime  @updatedAt
  
  @@unique([therapistId, dayOfWeek, startTime, endTime])
}
```

#### `payments`
```prisma
model Payment {
  id                    String    @id @default(cuid())
  sessionId             String    @unique
  session               Session   @relation(fields: [sessionId], references: [id], onDelete: Cascade)
  
  patientId             String
  patient               Patient   @relation(fields: [patientId], references: [id], onDelete: Cascade)
  
  // Payment details
  amount                Int       // in cents
  currency              String    @default("ZAR")
  
  // Provider (Polar or Stripe)
  provider              String    // "polar" or "stripe"
  transactionId         String    @unique
  checkoutSessionId     String?   @unique
  
  // Status
  status                PaymentStatus @default(PENDING)
  
  metadata              Json?
  createdAt             DateTime  @default(now())
  updatedAt             DateTime  @updatedAt
}

enum PaymentStatus {
  PENDING
  COMPLETED
  FAILED
  REFUNDED
}
```

#### `accounts` (BetterAuth)
```prisma
model Account {
  id                    String    @id @default(cuid())
  therapistId           String    @unique
  therapist             Therapist @relation(fields: [therapistId], references: [id], onDelete: Cascade)
  
  // Auth provider details
  provider              String
  providerAccountId     String
  
  createdAt             DateTime  @default(now())
  updatedAt             DateTime  @updatedAt
  
  @@unique([provider, providerAccountId])
}
```

---

## API Routes & Server Actions

### Authentication Routes
```
POST   /api/auth/[...betterauth]  - BetterAuth endpoints
GET    /api/auth/callback/*       - OAuth callbacks
```

### Therapist Routes (Protected)
```
GET    /api/therapist/profile     - Get therapist details
PATCH  /api/therapist/profile     - Update profile
GET    /api/therapist/availability - Get availability slots
POST   /api/therapist/availability - Create availability slot
DELETE /api/therapist/availability/:id - Delete slot
GET    /api/therapist/sessions    - List therapist's sessions
```

### Booking Routes (Public)
```
GET    /api/bookings/slots        - Get available time slots
  Query: therapistId, startDate, endDate
POST   /api/bookings              - Create booking
GET    /api/bookings/:id          - Get booking details (patient only)
PATCH  /api/bookings/:id/cancel   - Cancel booking
```

### Payment Routes (Protected)
```
POST   /api/payments/create       - Create payment session
POST   /api/payments/webhook      - Polar/Stripe webhook
GET    /api/payments/:id          - Get payment status
```

### Cron Routes
```
POST   /api/cron/send-reminders   - Vercel cron job (24hr before)
```

### Server Actions (Prefer these over API routes)
```
lib/actions/auth.ts
  - registerTherapist()
  - loginTherapist()
  - logoutTherapist()

lib/actions/bookings.ts
  - createBooking()
  - cancelBooking()
  - getAvailableSlots()

lib/actions/payments.ts
  - createCheckoutSession()
  - verifyPayment()

lib/actions/emails.ts
  - sendBookingConfirmation()
  - send24HourReminder()
  - sendPaymentReceipt()

lib/actions/google.ts
  - syncGoogleCalendarAvailability()
  - createGoogleCalendarEvent()
  - generateGoogleMeetLink()
  - revokeGoogleAuth()
```

---

## Application Routes (Pages)

### Public Routes
```
/                    - Landing page
  - Hero with CTA
  - Features section
  - How it works
  - Pricing
  - FAQ

/therapist/:id      - Therapist public profile
  - Bio, credentials
  - Availability
  - Booking button

/booking/:id        - Booking page
  - Date/time picker
  - Patient info form
  - Payment (if applicable)

/booking/success    - Confirmation page

/booking/cancelled  - Cancellation confirmation
```

### Therapist Routes (Protected)
```
/dashboard          - Dashboard home
  - This week's sessions
  - Stats (bookings, revenue)
  - Quick actions

/dashboard/sessions - Sessions list
  - Upcoming
  - Past
  - Cancelled
  - Search/filter

/dashboard/settings - Settings
  - Profile info
  - Session price/duration
  - Timezone
  - Google Calendar sync status

/dashboard/availability - Manage availability
  - Weekly schedule
  - Exception dates
  - Bulk edit

/dashboard/payments - Payment history
  - List of all payments
  - Export CSV

/dashboard/patients - Patients directory
  - All booked patients
  - Notes per patient
```

### Auth Routes (BetterAuth)
```
/auth/signin         - Sign in page
/auth/signup         - Sign up page
/auth/forgot-password - Password reset
/auth/oauth/google   - Google OAuth flow
```

---

## Features Breakdown

### MVP (Week 1-3)
- ✅ Therapist registration & profile
- ✅ Availability management (weekly schedule)
- ✅ Booking form for patients
- ✅ Available time slots display
- ✅ Booking confirmation email (Resend)
- ✅ Dashboard with session list
- ✅ Manual payment (Polar checkout)

### Phase 2 (Week 4-5)
- ✅ Google Calendar sync (read availability)
- ✅ Google Meet link generation
- ✅ 24-hour reminder email (Vercel Cron)
- ✅ Payment webhook & status tracking
- ✅ Session notes in dashboard

### Phase 3 (Week 6+)
- ⚠️ Patient cancellation (up to 24hrs)
- ⚠️ Refund handling
- ⚠️ Multiple therapists per instance
- ⚠️ Video call integration (Zoom/Google Meet UI)
- ⚠️ Session recording notes
- ⚠️ Analytics dashboard

---

## User Flows

### Therapist Signup Flow
1. Land on `/therapist/signup`
2. Enter email, password, name
3. Create profile (bio, phone, session price, duration)
4. Optional: Connect Google Calendar
5. Set availability (weekly schedule)
6. Verify email
7. Redirected to dashboard

### Booking Flow (Patient)
1. Visit `/therapist/[id]` (therapist's public page)
2. Click "Book Session"
3. Go to `/booking/[therapistId]`
4. Select date → see available times
5. Pick time slot
6. Enter name, email, phone, notes
7. Proceed to payment (if therapist charges)
8. Polar/Stripe checkout
9. Redirect to success page
10. Confirmation email sent

### Session Reminder Flow
1. Vercel Cron fires at 08:00 UTC daily
2. Query sessions where `startTime = tomorrow`
3. For each session with patient email:
   - Generate reminder email
   - Send via Resend
   - Mark `reminderSentAt` timestamp
4. Therapist gets summary of upcoming sessions

---

## Integration Details

### Google Calendar API
**Scope**: `calendar`, `calendar.events`

**What we need**:
- List therapist's calendars
- Read calendar events (to check availability)
- Create calendar events (when booking made)
- Generate Google Meet link

**Flow**:
1. Therapist clicks "Connect Google Calendar" on settings
2. OAuth 2.0 flow → save refresh token
3. On booking creation: create event in therapist's calendar
4. Extract Google Meet link from event

### Resend Email
**Email templates needed**:
- Booking confirmation (patient)
- Booking notification (therapist)
- 24-hour reminder (patient)
- Payment receipt (patient)
- Cancellation confirmation (both)

**Variables**:
- Therapist name
- Patient name
- Session date/time
- Google Meet link
- Booking reference
- Cancel URL
- Therapist website URL

### Polar Payment
**Checkout flow**:
1. Patient clicks "Confirm Booking" → creates Payment record (PENDING)
2. Server action calls Polar API with session details
3. Redirect to Polar checkout
4. Customer pays
5. Webhook sent to `/api/payments/webhook`
6. Verify webhook signature
7. Mark payment as COMPLETED
8. Update Session as `isPaid = true`
9. Send receipt email

---

## Environment Variables

```env
# Database
DATABASE_URL="postgresql://user:password@localhost/therapist_booking"

# BetterAuth
BETTER_AUTH_SECRET="your-secret-key-here"
BETTER_AUTH_URL="http://localhost:3000"

# Google OAuth
GOOGLE_CLIENT_ID="xxx.apps.googleusercontent.com"
GOOGLE_CLIENT_SECRET="xxx"
GOOGLE_REDIRECT_URI="http://localhost:3000/api/auth/google/callback"

# Google Calendar & Meet API
GOOGLE_CALENDAR_API_KEY="xxx"

# Resend
RESEND_API_KEY="re_xxx"
RESEND_FROM_EMAIL="noreply@yourdomain.com"
RESEND_FROM_NAME="Therapist Booking"

# Polar
POLAR_API_KEY="xxx"
POLAR_WEBHOOK_SECRET="xxx"
POLAR_PRODUCT_ID="xxx"

# Stripe (alternative to Polar)
STRIPE_SECRET_KEY="sk_xxx"
STRIPE_PUBLISHABLE_KEY="pk_xxx"
STRIPE_WEBHOOK_SECRET="whsec_xxx"

# App
NEXT_PUBLIC_APP_URL="https://yourdomain.com"
NEXT_PUBLIC_THERAPIST_PUBLIC_DOMAIN="https://yourdomain.com/therapist"
NODE_ENV="development"
```

---

## Deployment & Cron Setup

### Vercel Deployment
1. Push to GitHub
2. Connect to Vercel
3. Set environment variables
4. Deploy

### Vercel Cron Configuration
**vercel.json**:
```json
{
  "crons": [{
    "path": "/api/cron/send-reminders",
    "schedule": "0 8 * * *"
  }]
}
```

This runs daily at 8:00 UTC (10:00 SAST/Africa/Johannesburg)

---

## Security Considerations

1. **Authentication**: Use BetterAuth with email verification
2. **Authorization**: Check therapistId on all protected routes
3. **CORS**: Set appropriate CORS headers for API routes
4. **Rate limiting**: Use Vercel's built-in rate limiting
5. **Webhook verification**: Always verify Polar/Stripe signatures
6. **Sensitive data**: Never expose refresh tokens in client
7. **Session security**: Use secure, httpOnly cookies
8. **PII**: Encrypt phone numbers, patient notes in DB
9. **Payment**: Never handle card data (use Polar/Stripe)
10. **Timezone**: Always store dates in UTC, convert to therapist timezone for display

---

## Performance Targets

- Page load: < 2s (Lighthouse)
- First Contentful Paint: < 1.2s
- Largest Contentful Paint: < 2.5s
- Cumulative Layout Shift: < 0.1
- API response: < 200ms
- Cron job: < 30s

---

## Testing Strategy

### Unit Tests (Vitest)
- Payment logic
- Availability slot validation
- Timezone conversion

### Integration Tests
- Booking flow end-to-end
- Google Calendar sync
- Email sending

### Manual Testing
- Therapist signup & OAuth
- Booking from patient perspective
- Payment webhook
- Cron reminder email

---

## Success Metrics (Post-Launch)

1. Therapist onboarding time < 10 mins
2. Booking completion rate > 80%
3. Payment success rate > 95%
4. Email delivery rate > 98%
5. Google Calendar sync uptime > 99%
6. Session reminder email open rate > 60%

---

## Known Constraints & Decisions

1. **Single therapist per account initially** — No multi-therapist instance support yet
2. **Polar or Stripe only** — No manual payment collection
3. **Timezone**: Using `Africa/Johannesburg` as default for SA users
4. **Session duration**: Fixed or configurable per therapist (not variable per session)
5. **Availability**: Week-based repeating schedule (not single-day exceptions yet)
6. **Google Calendar**: Read-only from therapist calendar (we create events, we don't delete)
7. **Payment**: One-time per session (no subscriptions yet)

---

## Future Enhancements (Post-MVP)

1. Multiple therapists per instance (clinic model)
2. Subscription billing model
3. SMS reminders
4. Built-in video calls (instead of Google Meet redirect)
5. Automated payment refunds on cancellation
6. Waitlist management
7. Patient self-service rescheduling
8. Session notes & patient files
9. Integration with EHR systems
10. Mobile app (React Native)
