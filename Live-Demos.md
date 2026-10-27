# Live Demos

Hosted demos: **https://aotr.github.io/open-a11y/**

| Adapter | Hosted route | Local command |
| --- | --- | --- |
| Vanilla | `/vanilla/` | `npm run demo:vanilla` |
| React | `/react/` | `npm run demo:react` |
| Vue | `/vue/` | `npm run demo:vue` |
| Svelte | `/svelte/` | `npm run demo:svelte` |
| Angular | `/angular/` | `npm run demo:angular` |

All demos include:

- live widget mounting
- position, side, offset, blur, and button-size controls
- brand color, footer, menu title, and language controls
- a state inspector
- the same accessibility engine and persistence layer

## Build the static site

```bash
npm install
npm run build:demos
```

The output is assembled in `site/`. GitHub Actions deploys `site/` to GitHub
Pages on every push to `main`.

## Angular demo

The Angular example uses Angular CLI and its own isolated dependencies:

```bash
pnpm --dir examples/angular install
npm run demo:angular
```

Next: [Testing and Development](Testing-and-Development)
