# Installation

## npm

```bash
npm install @aotr/open-a11y
```

Peer adapters are optional:

| Adapter | Install |
| --- | --- |
| React | `npm install @aotr/open-a11y react react-dom` |
| Vue | `npm install @aotr/open-a11y vue` |
| Svelte | `npm install @aotr/open-a11y svelte` |
| Angular | `npm install @aotr/open-a11y @angular/core` |

## Package exports

| Entry | Contents |
| --- | --- |
| `@aotr/open-a11y` | engine, storage, config, tools, profiles, i18n, web components |
| `@aotr/open-a11y/react` | provider, hooks, widget, inline panel |
| `@aotr/open-a11y/vue` | plugin, composable, widget |
| `@aotr/open-a11y/svelte` | readable store, widget action |
| `@aotr/open-a11y/angular` | environment provider, signal service, mount helper |
| `@aotr/open-a11y/styles.css` | optional base stylesheet |
| `@aotr/open-a11y/browser` | standalone IIFE bundle |

## Browser script

```html
<script src="https://cdn.jsdelivr.net/npm/@aotr/open-a11y@2/dist/open-a11y.js"></script>
<script>
  const engine = new OpenA11y.AccessibilityEngine({
    storage: OpenA11y.localStorageAdapter,
  });
  engine.init().then(() => {
    OpenA11y.createAccessibilityUI(engine);
  });
</script>
```

For production applications, prefer installing the package and importing the
core or a framework adapter.

## Requirements

- Modern browser with Custom Elements and Shadow DOM
- Node 22 only for development and rebuilding demos
- The package itself is framework-agnostic

Next: [Vanilla JavaScript](Vanilla-JavaScript) · [React](React) ·
[Configuration](Configuration)
