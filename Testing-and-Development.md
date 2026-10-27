# Testing and Development

## Requirements

- Node 22+
- npm
- pnpm only for the isolated Angular build/demo workspaces

## Install

```bash
npm install
pnpm --dir angular-lib install
pnpm --dir examples/angular install
```

## Vite+

Checks, tests, formatting, linting, and demo builds use Vite+:

```bash
npm run lint        # vp check: format + lint + type-check
npm test            # vp test (Vitest 5)
npm run typecheck   # tsc --noEmit
```

The current suite has **17 test files and 118 passing tests**, covering engine
transactions, configuration precedence, lifecycle, storage, tools, profiles, CSS
injection, i18n, icons, React, Vue, Svelte, Angular, and CSP.

## Library build

```bash
npm run build
```

The build uses:

- **Rollup** for minified core and adapter ESM/CJS bundles
- **TypeScript** for declaration files
- **ng-packagr** for Angular AOT metadata
- a standalone IIFE bundle at `dist/open-a11y.js`

Adapters import the shared core entry at runtime; they do not duplicate the engine
or locale table.

## Verify the distribution

```bash
npm run build
npm run test:dist
```

The dist smoke test checks that React, Vue, Svelte, and Angular share one core
runtime and that every adapter entry points at the built core.

## Demos

```bash
npm run build:demos
```

This builds every example through Vite+ and assembles `site/`.

Next: [Troubleshooting](Troubleshooting)
