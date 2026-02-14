# CLAUDE.md

## Project Overview

Bill-Maker is an Angular 4 bill/invoice management web application with Electron desktop support. It includes customer management (add, edit, view) and a dashboard with chart visualizations.

## Tech Stack

- **Framework:** Angular 4.0.0 (Angular CLI 1.1.3)
- **Language:** TypeScript 2.3.3
- **UI:** Bootstrap 4 (alpha.6), PrimeNG 4.1.0-rc.2, Font-Awesome 4.7.0
- **Charts:** Chart.js 2.6.0 (via PrimeNG)
- **Desktop:** Electron
- **Testing:** Jasmine + Karma (unit), Protractor (e2e)
- **Linting:** TSLint + Codelyzer

## Project Structure

```
src/
├── app/
│   ├── app.component.ts          # Root component with pie chart
│   ├── app.module.ts             # Root module
│   ├── dashboard/                # Dashboard component
│   └── customer/
│       ├── add/                  # Add customer component
│       ├── edit/                 # Edit customer component
│       └── detail/               # View customer detail component
├── assets/                       # Static assets
├── environments/                 # Dev/prod environment configs
├── electron/                     # Electron main process files
├── index.html                    # App entry HTML
├── main.ts                       # Angular bootstrap entry
├── polyfills.ts                  # Browser polyfills
├── styles.css                    # Global styles
└── test.ts                       # Test bootstrap
e2e/                              # End-to-end tests (Protractor)
```

Each component follows the standard Angular pattern: `.ts`, `.html`, `.css`, `.spec.ts`.

## Commands

| Command | Description |
|---------|-------------|
| `npm start` | Dev server at http://localhost:4200/ |
| `npm run build` | Production build to `dist/` |
| `npm test` | Unit tests via Karma (Chrome) |
| `npm run e2e` | E2E tests via Protractor |
| `npm run lint` | Lint with TSLint |
| `npm run electron` | Build and run as Electron desktop app |

## Code Conventions

- **Indentation:** 2 spaces
- **Quotes:** Single quotes
- **Semicolons:** Always required
- **Max line length:** 140 characters
- **Variables:** Use `const`/`let`, never `var`
- **Equality:** Triple equals (`===`), null checks allowed
- **Component selectors:** Kebab-case prefixed with `app-` (e.g., `app-dashboard`)
- **Directive selectors:** camelCase attribute prefixed with `app`
- **Class suffixes:** Required (`Component`, `Directive`, `Service`)
- **Imports:** Import specific RxJS operators, never import all of `rxjs`
- **Console:** Only `debug`, `info`, `time`, `timeEnd`, `trace` allowed — no `console.log`
- **Member ordering:** Static before instance, variables before functions

## Testing

- Unit test files live alongside source files as `*.spec.ts`
- Karma runs on port 9876 with Chrome
- E2E tests use the page object pattern (`e2e/app.po.ts`)
- Protractor targets `http://localhost:4200/`

## Build Configuration

- Angular CLI config: `.angular-cli.json`
- TypeScript target: ES5 (app), ES2015 (app tsconfig), CommonJS (tests)
- Output directory: `dist/`
- Global styles include Bootstrap and Font-Awesome via `node_modules`
