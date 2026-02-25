## Cursor Cloud specific instructions

### Product overview
FIFA World Cup 2026 companion web app built with **Next.js 16** (App Router, React 19, TypeScript, Tailwind CSS v4). Single service — no database, no Docker. All data is stored in JSON files under `data/`.

### Running the app
- `npm run dev` starts the dev server on port 3000.
- AI features (Google Gemini) degrade gracefully when `GEMINI_API_KEY` is not set — the app uses fallback/mock data.
- Admin panel (`/admin`) requires `ADMIN_USER` and `ADMIN_PASSWORD` env vars for basic auth.

### Commands reference (see `package.json` scripts)
| Task | Command |
|------|---------|
| Dev server | `npm run dev` |
| Lint | `npm run lint` |
| Unit tests | `npm run test:unit` |
| E2E tests | `npm run test:e2e` |
| Build | `npm run build` |

### Non-obvious notes
- **ESLint has pre-existing errors** (18 errors, 15 warnings as of initial setup). These are in the existing codebase and not blocking the build.
- **Playwright `webServer` config** auto-starts `npm run dev` when running E2E tests, so you don't need a separate dev server for `npm run test:e2e`. However, if a dev server is already running on port 3000 it will reuse it (due to `reuseExistingServer: !process.env.CI`).
- **E2E test `home.spec.ts`** has a pre-existing failure: the `h1` locator matches 3 elements (strict mode violation). The other 4 E2E tests pass.
- **Playwright browsers** must be installed separately with `npx playwright install --with-deps`. This is done during initial setup but not in the update script since browser versions rarely change.
- **RSS feed tests** may emit `403` errors for Reddit feeds — this is expected due to Reddit rate-limiting and does not fail the tests.
