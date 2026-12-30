# Read Books

Search books and authors from the [Open Library](https://openlibrary.org) catalog.

**Live:** <https://books.satishjhanwer.dev/>

- Search books by title, author or keyword, or browse a subject. Sort by relevance, rating or date, filter by publication year, and share the URL.
- Search authors by name
- "Load more" pagination everywhere
- Book pages with cover, description, a ratings breakdown, subjects, links, more books by the same author, and every
  edition (publisher, date, pages, language, ISBN)
- Author pages with photo, bio, dates and a list of their books
- A reading list ("Want to read", "Reading", "Read") saved on your device, with JSON export/import to move it between browsers
- English, German, Spanish and French
- Light and dark mode: follows your system setting, or pick one with the theme button
- Installable as an app (PWA). Recently viewed pages and covers keep working offline
- No backend and no API key: the browser talks to Open Library directly

## Tech stack

Vite · React 19 · TypeScript · React Router · TanStack Query · Zod · react-intl · Tailwind CSS · vite-plugin-pwa ·
Vitest + Testing Library + MSW · Playwright + axe · GitHub Actions · GitHub Pages

## Getting started

Requires Node 26+ (see `.nvmrc`) and Corepack, which provides the pinned Yarn version.

```sh
npm install --global corepack   # Node 25+ no longer bundles it
corepack enable
yarn install
yarn dev                        # http://localhost:5173/
```

## Scripts

| Command              | What it does                                                          |
| -------------------- | --------------------------------------------------------------------- |
| `yarn dev`           | Dev server with hot reload                                            |
| `yarn build`         | Type-check and build to `dist/`                                       |
| `yarn preview`       | Serve the production build                                            |
| `yarn serve:pages`   | Serve `dist/` the way GitHub Pages does (no SPA fallback)             |
| `yarn test`          | Unit and component tests (Vitest)                                     |
| `yarn test:watch`    | Unit and component tests in watch mode                                |
| `yarn test:coverage` | Unit and component tests with a coverage report                       |
| `yarn test:e2e`      | End-to-end and accessibility tests (Playwright; builds the app first) |
| `yarn lint`          | ESLint (`yarn lint:fix` also applies fixes)                           |
| `yarn typecheck`     | TypeScript                                                            |
| `yarn format`        | Prettier (`yarn format:check` only checks, as CI does)                |

First-time e2e setup: `yarn playwright install chromium`.

## Project structure

```text
src/
  api/          Open Library client: fetch, Zod validation, mapping to app types
  components/   Shared UI (layout, book cards, covers, ratings, error states)
  features/     search/, book/, author/ and reading-list/: pages, data hooks, reading list storage
  i18n/         en/de/es/fr message catalogs and locale provider
  lib/          Query client (and its localStorage persistence), theme store, small helpers
  test/         MSW handlers, fixtures and render helpers
public/         Favicon, PWA icons, robots.txt and sitemap.xml
e2e/            Playwright tests (Open Library mocked from the same fixtures)
scripts/        Local GitHub Pages simulator used by e2e
```

All Open Library access goes through `src/api/openLibrary.ts`. It validates every response, follows merged-record
redirects, and returns typed app models, so components never handle raw API data.

## Testing

- **Unit/component:** Vitest in jsdom. Network calls are served by MSW from trimmed real Open Library responses in
  `src/test/fixtures`, and any request without a handler fails the test.
- **End-to-end:** Playwright runs on desktop and mobile Chrome against the production build, served like GitHub Pages.
  Every page is checked with axe for WCAG 2.1 AA in light and dark mode.

## Deployment

Each push to `master` runs `.github/workflows/deploy.yml`: lint, typecheck, unit and end-to-end tests, build, then
publish `dist/` to GitHub Pages. The build also writes `404.html` as a copy of `index.html`, so deep links like `/book/OL27482W`
work even though Pages has no SPA routing.

One-time setup: **Settings → Pages → Source: GitHub Actions**, and **Custom domain: `books.satishjhanwer.dev`** (a DNS-only
CNAME to `satishjhanwer.github.io` in Cloudflare). Actions deployments need no `CNAME` file.

## History

v3 is a rewrite. v2 was a react-boilerplate app (Redux, redux-saga, webpack, Express) built on the Goodreads API, which
was shut down in 2020. The rewrite is in [#44](https://github.com/satishjhanwer/read-books/pull/44).

## License

[MIT](LICENSE). Book data and covers come from [Open Library](https://openlibrary.org/developers/licensing).
