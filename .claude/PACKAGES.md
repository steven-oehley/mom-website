# Dependencies & Package Management

## Full package.json

```json
{
  "name": "therapist-booking-saas",
  "version": "0.1.0",
  "description": "Modern booking system for therapists with integrated payments and calendar sync",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint && prettier --check .",
    "lint:fix": "next lint --fix && prettier --write .",
    "type-check": "tsc --noEmit",
    "db:migrate": "prisma migrate dev",
    "db:migrate:prod": "prisma migrate deploy",
    "db:seed": "node prisma/seed.ts",
    "db:studio": "prisma studio",
    "test": "vitest",
    "test:coverage": "vitest --coverage",
    "prepare": "husky install"
  },
  "dependencies": {
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "next": "^15.0.0",
    "@next/third-parties": "^15.0.0",

    "typescript": "^5.3.3",
    "@types/node": "^20.10.4",
    "@types/react": "^18.2.45",
    "@types/react-dom": "^18.2.18",

    "@prisma/client": "^5.7.0",
    "prisma": "^5.7.0",

    "better-auth": "^0.10.0",
    "@better-auth/prisma": "^0.10.0",

    "zod": "^3.22.4",
    "react-hook-form": "^7.48.0",
    "@hookform/resolvers": "^3.3.4",

    "@radix-ui/react-dialog": "^1.1.1",
    "@radix-ui/react-dropdown-menu": "^2.0.6",
    "@radix-ui/react-form": "^0.0.8",
    "@radix-ui/react-label": "^2.0.2",
    "@radix-ui/react-popover": "^1.0.7",
    "@radix-ui/react-select": "^2.0.0",
    "@radix-ui/react-separator": "^1.0.3",
    "@radix-ui/react-slot": "^2.0.2",
    "@radix-ui/react-toast": "^1.1.5",

    "class-variance-authority": "^0.7.0",
    "clsx": "^2.0.0",
    "tailwind-merge": "^2.2.2",
    "tailwindcss-animate": "^1.0.7",

    "shadcn-ui": "^0.8.0",
    "lucide-react": "^0.294.0",

    "date-fns": "^2.30.0",
    "react-calendar": "^4.2.1",
    "react-big-calendar": "^1.8.5",
    "@types/react-big-calendar": "^1.8.9",

    "google-auth-library": "^9.4.1",
    "googleapis": "^118.0.0",

    "resend": "^3.0.0",

    "axios": "^1.6.5",
    "dotenv": "^16.3.1",
    "next-safe-action": "^7.3.0"
  },
  "devDependencies": {
    "autoprefixer": "^10.4.16",
    "postcss": "^8.4.32",
    "tailwindcss": "^3.4.1",

    "prettier": "^3.1.1",
    "eslint": "^8.56.0",
    "eslint-config-next": "^15.0.0",
    "@typescript-eslint/eslint-plugin": "^6.15.0",
    "@typescript-eslint/parser": "^6.15.0",

    "vitest": "^1.0.4",
    "@vitest/ui": "^1.0.4",
    "@testing-library/react": "^14.1.2",
    "@testing-library/jest-dom": "^6.1.5",
    "jsdom": "^23.0.1",

    "husky": "^8.0.3",
    "lint-staged": "^15.2.2",

    "@types/jest": "^29.5.11",
    "ts-node": "^10.9.2",

    "@next/bundle-analyzer": "^15.0.0"
  }
}
```

---

## Dependencies Explanation

### Core Framework & Runtime

| Package      | Version | Purpose                                                                               |
| ------------ | ------- | ------------------------------------------------------------------------------------- |
| `next`       | ^15.0.0 | React framework with app router, server components, API routes, built-in optimization |
| `react`      | ^19.0.0 | UI library with hooks, server components, concurrent features                         |
| `react-dom`  | ^19.0.0 | DOM rendering for React                                                               |
| `typescript` | ^5.3.3  | Static type checking, better DX, catch errors at compile time                         |

### Database & ORM

| Package          | Version | Purpose                                              |
| ---------------- | ------- | ---------------------------------------------------- |
| `@prisma/client` | ^5.7.0  | Database client for querying (runtime)               |
| `prisma`         | ^5.7.0  | Prisma CLI for migrations, studio, schema management |

### Authentication

| Package               | Version | Purpose                                                    |
| --------------------- | ------- | ---------------------------------------------------------- |
| `better-auth`         | ^0.10.0 | Simple auth library with email/password and OAuth2 support |
| `@better-auth/prisma` | ^0.10.0 | Prisma adapter for Better Auth                             |

### Form & Validation

| Package               | Version | Purpose                                              |
| --------------------- | ------- | ---------------------------------------------------- |
| `react-hook-form`     | ^7.48.0 | Efficient form handling with minimal re-renders      |
| `zod`                 | ^3.22.4 | TypeScript-first schema validation (runtime + types) |
| `@hookform/resolvers` | ^3.3.4  | Integrates Zod with React Hook Form                  |

### UI Components

| Package                    | Version  | Purpose                                                      |
| -------------------------- | -------- | ------------------------------------------------------------ |
| `shadcn-ui`                | ^0.8.0   | Copy-paste component library built on Radix UI + Tailwind    |
| `lucide-react`             | ^0.294.0 | Beautiful, lightweight SVG icons as React components         |
| `@radix-ui/*`              | Latest   | Headless UI primitives (Dialog, Dropdown, Form, Label, etc.) |
| `class-variance-authority` | ^0.7.0   | CSS class composition for component variants                 |
| `clsx`                     | ^2.0.0   | Utility for conditional className strings                    |
| `tailwind-merge`           | ^2.2.2   | Merge Tailwind classes without conflicts                     |

### Styling

| Package               | Version  | Purpose                            |
| --------------------- | -------- | ---------------------------------- |
| `tailwindcss`         | ^3.4.1   | Utility-first CSS framework        |
| `autoprefixer`        | ^10.4.16 | PostCSS plugin for vendor prefixes |
| `postcss`             | ^8.4.32  | CSS transformation tool            |
| `tailwindcss-animate` | ^1.0.7   | Pre-built Tailwind animations      |

### Calendar & Date Handling

| Package              | Version | Purpose                                                     |
| -------------------- | ------- | ----------------------------------------------------------- |
| `date-fns`           | ^2.30.0 | Modern date utility library (timezone handling, formatting) |
| `react-calendar`     | ^4.2.1  | Lightweight calendar component for date selection           |
| `react-big-calendar` | ^1.8.5  | Full-featured calendar component for viewing/editing events |

### Google APIs

| Package               | Version  | Purpose                                     |
| --------------------- | -------- | ------------------------------------------- |
| `googleapis`          | ^118.0.0 | Official Google API client library          |
| `google-auth-library` | ^9.4.1   | Google authentication helpers (OAuth2, JWT) |

### Email

| Package  | Version | Purpose                                                  |
| -------- | ------- | -------------------------------------------------------- |
| `resend` | ^3.0.0  | Transactional email service with React component support |

### Utilities

| Package            | Version | Purpose                                      |
| ------------------ | ------- | -------------------------------------------- |
| `axios`            | ^1.6.5  | HTTP client for making API requests          |
| `dotenv`           | ^16.3.1 | Load environment variables from .env file    |
| `next-safe-action` | ^7.3.0  | Type-safe server actions with error handling |

---

## DevDependencies Explanation

### Linting & Formatting

| Package                            | Version | Purpose                             |
| ---------------------------------- | ------- | ----------------------------------- |
| `eslint`                           | ^8.56.0 | JavaScript linter for code quality  |
| `eslint-config-next`               | ^15.0.0 | ESLint config optimized for Next.js |
| `@typescript-eslint/parser`        | ^6.15.0 | Parse TypeScript for ESLint         |
| `@typescript-eslint/eslint-plugin` | ^6.15.0 | ESLint rules for TypeScript         |
| `prettier`                         | ^3.1.1  | Code formatter for consistent style |

### Testing

| Package                     | Version | Purpose                                   |
| --------------------------- | ------- | ----------------------------------------- |
| `vitest`                    | ^1.0.4  | Fast unit test framework (Vite-native)    |
| `@vitest/ui`                | ^1.0.4  | Visual UI for test results                |
| `@testing-library/react`    | ^14.1.2 | Test utilities for React components       |
| `@testing-library/jest-dom` | ^6.1.5  | Custom matchers for DOM testing           |
| `jsdom`                     | ^23.0.1 | JavaScript DOM implementation for testing |

### Pre-commit Hooks

| Package       | Version | Purpose                                   |
| ------------- | ------- | ----------------------------------------- |
| `husky`       | ^8.0.3  | Git hooks framework                       |
| `lint-staged` | ^15.2.2 | Run scripts on staged files before commit |

### Utilities

| Package                 | Version | Purpose                                          |
| ----------------------- | ------- | ------------------------------------------------ |
| `ts-node`               | ^10.9.2 | Run TypeScript files directly (for seed scripts) |
| `@next/bundle-analyzer` | ^15.0.0 | Analyze Next.js bundle size                      |

---

## Installation & Setup

### 1. Initialize Project

```bash
npx create-next-app@latest therapist-booking \
  --typescript \
  --tailwind \
  --eslint \
  --app \
  --src-dir
cd therapist-booking
```

### 2. Install Additional Dependencies

```bash
npm install better-auth @better-auth/prisma zod react-hook-form @hookform/resolvers
npm install shadcn-ui lucide-react date-fns react-calendar react-big-calendar
npm install googleapis google-auth-library resend axios next-safe-action
npm install -D husky lint-staged vitest @testing-library/react
```

### 3. Setup Husky Pre-commit Hooks

```bash
npx husky install
npx husky add .husky/pre-commit "npx lint-staged"
```

### 4. Create .lintstagedrc.json

```json
{
  "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
  "*.{json,md}": ["prettier --write"]
}
```

### 5. Initialize Prisma

```bash
npx prisma init
```

---

## Version Management

### Why These Specific Versions?

- **Next.js 15**: Latest stable with React 19 support, improved performance
- **React 19**: Latest features, better hooks, concurrent rendering
- **Prisma 5.7**: Latest with better MySQL/PostgreSQL support
- **Better Auth 0.10**: Stable, well-maintained, good for indie projects
- **Zod 3.22**: Latest with TypeScript improvements
- **Tailwind 3.4**: Latest utility classes and improvements
- **Vitest 1.0**: Fast, Vite-native testing

### Upgrade Strategy

- **Minor updates** (security patches): Update monthly
- **Major updates**: Update every 6 months after testing
- **Keep in sync**: Next.js and React versions should align

```bash
# Check for updates
npm outdated

# Update all safely
npm update

# Update major versions (careful!)
npx npm-check-updates -u
npm install
```

---

## Dependency Justification

### Why NOT include certain popular packages:

| Package     | Why Not                                        | Recommendation  |
| ----------- | ---------------------------------------------- | --------------- |
| NextAuth.js | Better Auth is simpler for this use case       | Better Auth     |
| Redux       | React hooks and context are enough             | React Context   |
| Chakra UI   | shadcn/ui is more lightweight and customizable | shadcn/ui       |
| Moment.js   | date-fns is smaller and modular                | date-fns        |
| Firebase    | PostgreSQL + Prisma gives better control       | Postgres        |
| Socket.io   | Webhooks and polling are sufficient for MVP    | REST + Webhooks |
| GraphQL     | REST API routes are simpler to start           | REST API        |

---

## Import Organization

```typescript
// Recommended order in files:
// 1. React/Next imports
import { FC, useState } from 'react';
import { useRouter } from 'next/navigation';

// 2. Third-party library imports
import { format } from 'date-fns';
import { Button } from '@/components/ui/button';

// 3. Local imports (lib, utils, types)
import { sendEmail } from '@/lib/resend';
import type { Booking } from '@/types/booking';

// 4. Component or default export
export default function BookingPage() {}
```

---

## Performance Considerations

### Bundle Size Goals

- **Initial JS**: < 100KB (gzipped)
- **CSS**: < 20KB (gzipped)
- **Total page**: < 250KB initial, < 500KB total

### Monitoring

```bash
# Analyze bundle
npm run build
npm run analyze

# Check file sizes
npx next-stats
```

### Optimizations Included

- ✅ Code splitting (Next.js automatic)
- ✅ Image optimization (next/image)
- ✅ CSS optimization (Tailwind PurgeCSS)
- ✅ Dynamic imports for heavy libraries
- ✅ Server components (no JavaScript sent to browser)

---

## Security Considerations

### Package Security

```bash
# Audit dependencies
npm audit

# Fix vulnerabilities
npm audit fix
npm audit fix --force # (only if necessary)

# Monitor with Dependabot
# Enable in GitHub repository settings
```

### Critical Packages to Keep Updated

1. **Prisma** - Database security
2. **Better Auth** - Authentication/authorization
3. **Next.js** - Security patches
4. **React** - Security updates

---

## Export & Usage Examples

### Using Server Actions

```typescript
// lib/actions/bookings.ts - Define
export async function createBooking(formData: FormData) {
  // server-only code
}

// app/booking/page.tsx - Use
import { createBooking } from '@/lib/actions/bookings';

export default function BookingPage() {
  return (
    <form action={createBooking}>
      <input name="therapistId" type="hidden" value={id} />
      <button type="submit">Book Now</button>
    </form>
  );
}
```

### Using Prisma Client

```typescript
// lib/db.ts - Initialize
export const db = new PrismaClient();

// Usage in server action or API route
const therapist = await db.therapist.findUnique({
  where: { id: therapistId },
});
```

### Using Zod Validation

```typescript
import { z } from 'zod';

const bookingSchema = z.object({
  therapistId: z.string().cuid(),
  startTime: z.date(),
});

// In server action
const parsed = bookingSchema.parse(data);
```

---

## Troubleshooting Dependencies

### Issue: Type errors after installation

```bash
# Regenerate types
npx prisma generate
npm run type-check
```

### Issue: ESLint not working

```bash
# Clear cache and reinstall
rm -rf node_modules .next
npm install
npx eslint --init
```

### Issue: Prisma migration fails

```bash
# Reset database (development only!)
npx prisma migrate reset
```

### Issue: Import errors in components

```bash
# Check tsconfig.json paths are correct
# Ensure @/ is aliased to src/
```

---

## Recommended Extensions (for development)

### VS Code Extensions

- ESLint
- Prettier - Code formatter
- Tailwind CSS IntelliSense
- Prisma
- Thunder Client or REST Client (for API testing)

### Browser Extensions

- React Developer Tools
- Redux DevTools (if added later)

---

## Next.js Specific Configuration

### next.config.js

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: '*.googleapis.com',
      },
      {
        protocol: 'https',
        hostname: 'avatars.githubusercontent.com',
      },
    ],
  },
  headers: async () => [
    {
      source: '/:path*',
      headers: [
        {
          key: 'X-DNS-Prefetch-Control',
          value: 'on',
        },
      ],
    },
  ],
};

module.exports = nextConfig;
```

### tsconfig.json Paths

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

---

## Performance Optimization Checklist

- [ ] Install all dependencies
- [ ] Remove unused imports
- [ ] Code split heavy components
- [ ] Lazy load non-critical routes
- [ ] Optimize images
- [ ] Cache API responses
- [ ] Minify CSS/JS in production
- [ ] Monitor bundle size
- [ ] Test on slow 3G
- [ ] Test on low-end device
