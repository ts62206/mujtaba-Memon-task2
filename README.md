# NovaFlow — SPA Starter

A polished responsive single-page website demonstrating client-side routing and persistent light/dark mode. This project is intentionally separate from LedgerPro.

## Features
- Four History API routes: `/`, `/services`, `/about`, `/contact`
- Client-side navigation with `pushState` and browser back/forward support
- Dark/light mode toggle with `localStorage` persistence
- System preference detection through `prefers-color-scheme`
- Responsive desktop, tablet, and mobile layouts
- Jest unit tests for route matching and theme persistence
- Vite SPA build configuration

## Run locally
1. Install Node.js 18 or newer.
2. Open this folder in a terminal.
3. Run `npm install`.
4. Run `npm run start` and open the local URL shown in the terminal.

## Build and test
- `npm test` — run Jest unit tests
- `npm run build` — create the production build in `dist/`

## Routes
- `/` — Home
- `/services` — Services
- `/about` — About
- `/contact` — Contact

## GitHub
GitHub repository creation, remote configuration, pushing, and deployment are intentionally left to the project owner.
