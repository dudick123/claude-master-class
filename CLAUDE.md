# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start dev server at http://localhost:3000
npm run build    # Production build
npm run lint     # ESLint
npm run test     # Run all tests in watch mode (Vitest)
npx vitest run tests/components/Navbar.test.tsx  # Run a single test file (non-watch)
```

## Architecture

**Pocket Heist** is a Next.js 16 (App Router) + React 19 + TypeScript app. It uses two route groups to separate layout concerns:

- `app/(public)/` — unauthenticated pages (home, login, signup, preview). Layout wraps content in `<main class="public">`. The home page (`page.tsx`) is a splash/redirect page: logged-in users go to `/heists`, guests go to `/login` (auth logic not yet implemented).
- `app/(dashboard)/` — authenticated pages (heists list, detail, create). Layout injects `<Navbar />` above all content.

Most pages are stubs — auth, data fetching, and business logic are not yet implemented.

**Styling** uses a hybrid of Tailwind CSS v4 and CSS Modules:
- Global theme tokens (colors, font) are defined in `app/globals.css` using Tailwind's `@theme` block.
- Component CSS Modules reference those tokens via `@reference "../../app/globals.css"`.
- Global layout utility classes (`.page-content`, `.center-content`, `.form-title`) are defined in `globals.css` and used directly in JSX.

**Icons** use `lucide-react`.

**Components** live in `components/<ComponentName>/` with a barrel `index.ts` export.

**Tests** live in `tests/` mirroring the source structure. Vitest is configured with jsdom, React Testing Library, and `@testing-library/jest-dom` matchers. TypeScript path aliases (`@/*`) work in tests via `vite-tsconfig-paths`.

**Color palette** (dark theme with purple/pink accents):
- `primary`: #C27AFF (purple), `secondary`: #FB64B6 (pink)
- `dark`: #030712 (page bg), `light`: #0A101D (navbar bg), `lighter`: #101828
- `success`: #05DF72, `error`: #FF6467
- `heading`: white, `body`: #99A1AF
