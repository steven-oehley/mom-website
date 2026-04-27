# ESLint & Code Standards

## ESLint Configuration

### .eslintrc.json (Recommended)

```json
{
  "extends": [
    "next/core-web-vitals",
    "next/typescript",
    "plugin:@typescript-eslint/recommended",
    "plugin:@typescript-eslint/recommended-requiring-type-checking"
  ],
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaVersion": "latest",
    "sourceType": "module",
    "project": "./tsconfig.json"
  },
  "plugins": ["@typescript-eslint", "react", "react-hooks"],
  "rules": {
    // TypeScript
    "@typescript-eslint/no-explicit-any": "error",
    "@typescript-eslint/no-unused-vars": [
      "error",
      {
        "argsIgnorePattern": "^_",
        "varsIgnorePattern": "^_"
      }
    ],
    "@typescript-eslint/explicit-function-return-types": "off",
    "@typescript-eslint/explicit-module-boundary-types": "off",
    "@typescript-eslint/no-non-null-assertion": "warn",
    
    // React
    "react/react-in-jsx-scope": "off",
    "react/prop-types": "off",
    "react/jsx-no-comment-textnodes": "error",
    "react/jsx-no-target-blank": "error",
    "react/jsx-key": "error",
    "react/no-unescaped-entities": "warn",
    
    // React Hooks
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn",
    
    // General JavaScript
    "no-console": [
      "warn",
      {
        "allow": ["warn", "error", "info"]
      }
    ],
    "no-var": "error",
    "prefer-const": "error",
    "prefer-arrow-callback": "warn",
    "no-unused-expressions": "error",
    "eqeqeq": ["error", "always"],
    "no-implicit-coercion": "error",
    "radix": "error",
    "prefer-template": "warn",
    "prefer-spread": "warn",
    "object-shorthand": "warn",
    "no-nested-ternary": "warn",
    "yoda": "error",
    "no-shadow": "off",
    "@typescript-eslint/no-shadow": "error",
    
    // Next.js Specific
    "@next/next/no-html-link-for-pages": "off",
    "@next/next/no-img-element": "warn"
  },
  "overrides": [
    {
      "files": ["*.test.ts", "*.test.tsx"],
      "rules": {
        "@typescript-eslint/no-explicit-any": "off"
      }
    },
    {
      "files": ["next.config.js", "tailwind.config.ts"],
      "rules": {
        "@typescript-eslint/no-var-requires": "off"
      }
    }
  ]
}
```

### Run Linting

```bash
# Check for issues
npm run lint

# Fix automatically
npm run lint:fix

# Type check only
npm run type-check
```

---

## Prettier Configuration

### .prettierrc.json

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "bracketSpacing": true,
  "arrowParens": "always",
  "jsxSingleQuote": false,
  "endOfLine": "lf"
}
```

### .prettierignore

```
# Dependencies
node_modules
.next
dist
build

# Ignore
.git
.gitignore
.prettierignore
.env*
package-lock.json
yarn.lock

# Generated
.prisma
prisma/migrations
```

---

## TypeScript Configuration

### tsconfig.json (Strict Mode)

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "jsx": "react-jsx",
    "module": "ESNext",
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "alwaysStrict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noPropertyAccessFromIndexSignature": false,
    "allowUnusedLabels": false,
    "allowUnreachableCode": false,
    
    "moduleResolution": "node",
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    },
    "types": ["node", "vitest/globals"]
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx"],
  "exclude": ["node_modules", ".next", "dist"]
}
```

---

## Code Standards

### 1. Naming Conventions

#### Files & Directories
```
✓ components/
  ✓ ui/Button.tsx           (PascalCase for components)
  ✓ booking/BookingForm.tsx (grouped in folders)
  
✓ lib/
  ✓ utils.ts                (camelCase for utilities)
  ✓ validations/            (folder for related utilities)
  
✓ app/
  ✓ (dashboard)/            (route groups in parentheses)
  ✓ bookings/[id]/page.tsx  (route slugs in [brackets])
  
✗ helpers.js               (use .ts or .tsx)
✗ MyComponent.js           (use TypeScript)
✗ my-component.tsx         (use PascalCase)
```

#### Variables & Functions
```typescript
// Constants - UPPER_SNAKE_CASE
const API_TIMEOUT = 5000;
const MAX_SESSION_DURATION = 120;

// Variables & functions - camelCase
let sessionCount = 0;
function getAvailableSlots() {}
const calculatePrice = () => {};

// Type names - PascalCase
type Booking = {};
interface Session {}
class TherapistService {}

// Enum - PascalCase
enum SessionStatus {
  BOOKED = 'BOOKED',
  COMPLETED = 'COMPLETED',
}
```

### 2. Component Structure

#### Function Component Template
```typescript
'use client'; // If client component

import { FC, useState, useCallback } from 'react';
import type { Props } from '@/types/booking';
import { Button } from '@/components/ui/button';
import { cn } from '@/lib/utils';

interface BookingFormProps {
  therapistId: string;
  onSuccess?: (bookingId: string) => void;
  className?: string;
}

/**
 * BookingForm allows patients to book sessions with a therapist
 * 
 * @param {string} therapistId - The therapist's unique identifier
 * @param {function} onSuccess - Callback when booking succeeds
 * @param {string} className - Additional CSS classes
 */
export const BookingForm: FC<BookingFormProps> = ({
  therapistId,
  onSuccess,
  className,
}) => {
  const [isLoading, setIsLoading] = useState(false);

  const handleSubmit = useCallback(async (formData: FormData) => {
    setIsLoading(true);
    try {
      // Logic here
    } catch (error) {
      // Error handling
    } finally {
      setIsLoading(false);
    }
  }, [therapistId, onSuccess]);

  return (
    <form onSubmit={handleSubmit} className={cn('space-y-4', className)}>
      {/* JSX */}
    </form>
  );
};

export default BookingForm;
```

#### Server Component Template
```typescript
// app/(dashboard)/sessions/page.tsx
// No 'use client' directive - this is a server component by default

import { auth } from '@/lib/auth';
import { db } from '@/lib/db';
import { SessionsList } from '@/components/dashboard/SessionsList';
import { notFound } from 'next/navigation';

export const metadata = {
  title: 'My Sessions | Therapist Booking',
};

export default async function SessionsPage() {
  const session = await auth();
  
  if (!session?.user) {
    notFound();
  }

  const sessions = await db.session.findMany({
    where: { therapistId: session.user.id },
    include: { patient: true },
    orderBy: { startTime: 'asc' },
  });

  return (
    <div className="space-y-6">
      <h1 className="text-3xl font-bold">My Sessions</h1>
      <SessionsList sessions={sessions} />
    </div>
  );
}
```

### 3. Import Organization

```typescript
// 1. React & Next.js imports
import { FC, useState, useCallback } from 'react';
import { useRouter, useSearchParams } from 'next/navigation';
import Image from 'next/image';
import Link from 'next/link';

// 2. Third-party library imports (alphabetical)
import { format, isPast } from 'date-fns';
import { useForm } from 'react-hook-form';
import { z } from 'zod';

// 3. UI component imports
import { Button } from '@/components/ui/button';
import { Card, CardContent, CardHeader } from '@/components/ui/card';
import { Input } from '@/components/ui/input';

// 4. Local component imports
import { SessionCard } from '@/components/dashboard/SessionCard';
import { LoadingSpinner } from '@/components/common/LoadingSpinner';

// 5. Type imports
import type { Booking, Session } from '@/types';
import type { FC } from 'react';

// 6. Utility & hook imports
import { cn } from '@/lib/utils';
import { useAuth } from '@/hooks/useAuth';

// 7. Constants
import { TIMEZONES, SESSION_DURATION } from '@/lib/constants';
```

### 4. Error Handling

```typescript
// Custom Error Class
export class TherapistBookingError extends Error {
  constructor(
    public code: string,
    message: string,
    public statusCode: number = 400,
    public details?: Record<string, any>
  ) {
    super(message);
    this.name = 'TherapistBookingError';
    Error.captureStackTrace(this, this.constructor);
  }
}

// Usage in Server Action
'use server';

export async function createBooking(formData: FormData) {
  try {
    // Validation
    const parsed = createBookingSchema.parse(Object.fromEntries(formData));
    
    // Database operation
    const booking = await db.session.create({
      data: parsed,
    });
    
    return { success: true, bookingId: booking.id };
  } catch (error) {
    if (error instanceof z.ZodError) {
      return { 
        success: false, 
        error: 'Validation failed',
        details: error.errors,
      };
    }
    
    if (error instanceof TherapistBookingError) {
      return { 
        success: false, 
        error: error.message,
        code: error.code,
      };
    }
    
    // Log unexpected errors
    console.error('Unexpected error in createBooking:', error);
    return { 
      success: false, 
      error: 'An unexpected error occurred',
    };
  }
}
```

### 5. Async/Await Pattern

```typescript
// ✓ Good - clear async flow
async function fetchUserBookings(userId: string) {
  try {
    const bookings = await db.session.findMany({
      where: { therapistId: userId },
    });
    return bookings;
  } catch (error) {
    console.error('Failed to fetch bookings:', error);
    throw error;
  }
}

// ✗ Bad - mixing Promise chains
function fetchUserBookings(userId: string) {
  return db.session.findMany({
    where: { therapistId: userId },
  }).then(bookings => {
    return bookings;
  }).catch(error => {
    console.error('Failed to fetch bookings:', error);
  });
}

// ✗ Bad - not handling async in useEffect
useEffect(() => {
  fetchData(); // This might not complete before unmount
}, []);

// ✓ Good - proper async handling
useEffect(() => {
  let mounted = true;
  
  const loadData = async () => {
    const data = await fetchData();
    if (mounted) {
      setData(data);
    }
  };
  
  loadData();
  
  return () => {
    mounted = false;
  };
}, []);
```

### 6. React Hooks Best Practices

```typescript
// ✓ Good - extract complex logic to custom hook
function useBookingForm(therapistId: string) {
  const [formData, setFormData] = useState({});
  const [isLoading, setIsLoading] = useState(false);
  
  const submit = useCallback(async () => {
    setIsLoading(true);
    try {
      // Logic
    } finally {
      setIsLoading(false);
    }
  }, [therapistId]);
  
  return { formData, setFormData, submit, isLoading };
}

// ✗ Bad - putting everything in component
function BookingForm() {
  const [formData, setFormData] = useState({});
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState(null);
  // ... 50 more lines of logic
}

// ✓ Good - dependency array complete
useEffect(() => {
  const subscription = eventEmitter.on('update', handleUpdate);
  return () => subscription.unsubscribe();
}, [handleUpdate]); // handleUpdate in dependencies

// ✗ Bad - missing dependencies
useEffect(() => {
  const subscription = eventEmitter.on('update', handleUpdate);
  return () => subscription.unsubscribe();
}, []); // Missing handleUpdate!
```

### 7. Type Safety

```typescript
// ✓ Good - full type coverage
interface Session {
  id: string;
  startTime: Date;
  endTime: Date;
  status: 'BOOKED' | 'COMPLETED' | 'CANCELLED';
}

function getSessionDuration(session: Session): number {
  const duration = session.endTime.getTime() - session.startTime.getTime();
  return duration / 1000 / 60; // minutes
}

// ✗ Bad - any type defeats purpose
function getSessionDuration(session: any): any {
  return (session.endTime - session.startTime) / 1000 / 60;
}

// ✓ Good - discriminated unions
type Result<T> = 
  | { success: true; data: T }
  | { success: false; error: string };

function handleResult<T>(result: Result<T>) {
  if (result.success) {
    console.log(result.data); // TypeScript knows it's T
  } else {
    console.log(result.error); // TypeScript knows it's string
  }
}

// ✗ Bad - optional chaining abuse
const value = obj?.prop?.nested?.deep?.value;
// Use proper error handling instead
```

### 8. Conditional Rendering

```typescript
// ✓ Good - clear ternary
return isLoading ? <LoadingSpinner /> : <Content />;

// ✓ Good - guard clause
if (!user) return <LoginPrompt />;
return <Dashboard />;

// ✗ Bad - complex ternary
return isLoading ? <LoadingSpinner /> : isError ? <ErrorMessage /> : isFetching ? <SkeletonLoader /> : <Content />;

// ✓ Good - extract to variable
const content = isLoading ? (
  <LoadingSpinner />
) : isError ? (
  <ErrorMessage />
) : isFetching ? (
  <SkeletonLoader />
) : (
  <Content />
);
return content;

// ✗ Bad - rendering in condition
{isAdmin && <AdminPanel />} // This is fine, but be careful

// ✓ Good - use logical AND carefully
{notifications.length > 0 && <NotificationBell count={notifications.length} />}

// ✗ Bad - falsy values
{notifications && <NotificationBell count={notifications.length} />} // 0 is falsy!
```

### 9. Comments & Documentation

```typescript
// ✓ Good - meaningful comments
// User can only view their own sessions (auth check in middleware)
const sessions = await db.session.findMany({
  where: { therapistId: session.user.id },
});

// ✓ Good - JSDoc for public functions
/**
 * Calculates available booking slots for a therapist on a given date
 * 
 * @param {string} therapistId - The therapist's unique ID
 * @param {Date} date - The date to check availability
 * @param {number} durationMins - Session duration in minutes
 * @returns {Promise<Slot[]>} Array of available time slots
 * @throws {TherapistBookingError} If therapist not found
 */
export async function getAvailableSlots(
  therapistId: string,
  date: Date,
  durationMins: number
): Promise<Slot[]> {
  // Implementation
}

// ✗ Bad - obvious comments
const user = await db.user.findUnique(id); // Find user by id

// ✗ Bad - no comments where needed
const slots = calculateSlots(therapistId, date, duration);
// What does this calculate? How is duration used?

// ✓ Good - comment explains WHY
// Timezone matters because therapist operates in SAST but patients might be in different zones
const therapistTime = convertToTherapistTimezone(bookingTime);
```

### 10. Testing Patterns

```typescript
// lib/__tests__/calculateSlots.test.ts
import { describe, it, expect, beforeEach, afterEach } from 'vitest';
import { getAvailableSlots } from '@/lib/bookings';

describe('getAvailableSlots', () => {
  let mockDate: Date;
  
  beforeEach(() => {
    mockDate = new Date('2024-01-15T09:00:00Z');
    vi.useFakeTimers();
    vi.setSystemTime(mockDate);
  });
  
  afterEach(() => {
    vi.restoreAllMocks();
  });
  
  it('should return available slots for a given day', async () => {
    const slots = await getAvailableSlots('therapist-1', mockDate, 60);
    
    expect(slots).toHaveLength(8); // 9-5 with 1hr slots
    expect(slots[0].startTime).toEqual(new Date('2024-01-15T09:00:00Z'));
  });
  
  it('should exclude booked slots', async () => {
    // Setup: Create a booked session
    await createSession({
      therapistId: 'therapist-1',
      startTime: new Date('2024-01-15T10:00:00Z'),
    });
    
    const slots = await getAvailableSlots('therapist-1', mockDate, 60);
    
    const bookedSlot = slots.find(s => s.startTime.getHours() === 10);
    expect(bookedSlot).toBeUndefined();
  });
  
  it('should throw error for non-existent therapist', async () => {
    await expect(
      getAvailableSlots('invalid-id', mockDate, 60)
    ).rejects.toThrow('Therapist not found');
  });
});
```

---

## Git Commit Conventions

### Conventional Commits Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, semicolons, etc.)
- `refactor`: Code refactoring without feature change
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `chore`: Build, CI, dependencies, etc.

### Examples

```bash
# Feature
git commit -m "feat(booking): add Google Calendar sync"

# Bug fix
git commit -m "fix(auth): handle OAuth token refresh correctly"

# Documentation
git commit -m "docs(api): add webhook signature verification guide"

# Refactor
git commit -m "refactor(db): simplify availability slot queries"

# With body
git commit -m "feat(payment): integrate Polar payment processing

- Create checkout session on booking confirm
- Verify webhook signatures for security
- Update session payment status on completion

Fixes #42"
```

---

## Pre-commit Hooks (Husky)

### Setup
```bash
npx husky install
npx husky add .husky/pre-commit "npx lint-staged"
npx husky add .husky/commit-msg "npm run commitlint"
```

### .husky/pre-commit
```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

npx lint-staged
```

### .lintstagedrc.json
```json
{
  "*.{ts,tsx}": [
    "eslint --fix",
    "prettier --write"
  ],
  "*.{json,md,css}": [
    "prettier --write"
  ]
}
```

---

## Code Review Checklist

**Before submitting PR:**
- [ ] Code passes `npm run lint`
- [ ] Code passes `npm run type-check`
- [ ] Tests written and passing
- [ ] No console.log statements (except console.warn/error)
- [ ] Comments explain WHY, not WHAT
- [ ] TypeScript strict mode - no `any` types
- [ ] Error handling included
- [ ] Performance considered (no n+1 queries)
- [ ] Accessibility considered (WCAG)
- [ ] Mobile responsive

**Reviewer should check:**
- [ ] Business logic correct
- [ ] Security implications considered
- [ ] Error messages user-friendly
- [ ] Database queries optimized
- [ ] No hardcoded values
- [ ] Naming clear and consistent
- [ ] Tests cover edge cases

---

## Performance Optimization Checklist

- [ ] No unused imports
- [ ] No circular dependencies
- [ ] Server components where possible (no 'use client' if not needed)
- [ ] Database queries only include needed fields
- [ ] Images optimized and lazy-loaded
- [ ] No prop drilling beyond 2 levels
- [ ] Memoization used appropriately (useMemo, useCallback)
- [ ] No inline function definitions in render (causes re-renders)

---

## Debugging Tips

### Enable Debug Logging
```typescript
// Only in development
if (process.env.NODE_ENV === 'development') {
  console.log('Debug info:', data);
}

// Or use debug library
import debug from 'debug';
const log = debug('app:booking');
log('Booking created:', booking);
```

### Use Prisma Studio
```bash
npx prisma studio
# Opens http://localhost:5555 - visual DB explorer
```

### Check Type Errors
```bash
npm run type-check
# Reveals TypeScript errors without building
```

### Common ESLint Disable (Use Sparingly)
```typescript
// Disable for single line
// eslint-disable-next-line @typescript-eslint/no-explicit-any
const result: any = JSON.parse(data);

// Disable for block
/* eslint-disable @typescript-eslint/no-explicit-any */
const data1: any = fetch();
const data2: any = parse();
/* eslint-enable @typescript-eslint/no-explicit-any */

// Always add reason
// eslint-disable-next-line no-console -- Intentional logging for debugging
console.log(sensitiveData);
```

---

## Continuous Integration

### GitHub Actions Example

```yaml
name: CI

on: [push, pull_request]

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Install Node
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Lint
        run: npm run lint
      
      - name: Type check
        run: npm run type-check
      
      - name: Build
        run: npm run build
      
      - name: Tests
        run: npm test
```

This enforces all standards automatically before merge.
