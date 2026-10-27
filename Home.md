# open-a11y

**One accessible widget, every frontend.**

open-a11y is an MIT-licensed accessibility widget with 29 tools, 7 profiles,
persistent preferences, keyboard shortcuts, and adapters for Vanilla JS, React,
Vue, Svelte, Angular, and Laravel.

![open-a11y Vanilla demo](https://raw.githubusercontent.com/aotr/open-a11y/main/docs/assets/demo.png)

## Start here

| Page | What it covers |
| --- | --- |
| [Installation](Installation) | npm package, exports, peer dependencies |
| [Vanilla JavaScript](Vanilla-JavaScript) | Web Components and the core engine |
| [React](React) | Provider, hooks, widget, inline panel |
| [Vue](Vue) | Plugin, composable, declarative widget |
| [Svelte](Svelte) | Readable store and widget action |
| [Angular](Angular) | Provider, signal service, mount helper |
| [Configuration](Configuration) | Defaults, merge precedence, branding, labels |
| [State and Persistence](State-and-Persistence) | Canonical state and storage |
| [CSP and Security](CSP-and-Security) | Nonce support and style injection |
| [Live Demos](Live-Demos) | Hosted demos and local example commands |
| [Testing and Development](Testing-and-Development) | Vite+, build, tests, releases |
| [Publishing](Publishing) | npm release and GitHub Pages |
| [Troubleshooting](Troubleshooting) | Common installation and runtime issues |

## Quick start

```bash
npm install @aotr/open-a11y
```

```ts
import {
  AccessibilityEngine,
  localStorageAdapter,
  createAccessibilityUI,
  mergeConfig,
} from "@aotr/open-a11y";

const engine = new AccessibilityEngine({
  storage: localStorageAdapter,
  config: mergeConfig({
    position: "bottom-right",
    brand: { primary: "#1f4bd8", accent: "#b23a25" },
  }),
});

await engine.init();
createAccessibilityUI(engine);
```

The widget is a pair of web components (`<asw-widget>` and `<asw-menu>`), so it
works with any framework or plain HTML.

## Live demos

**https://aotr.github.io/open-a11y/**

- Vanilla: `/vanilla/`
- React: `/react/`
- Vue: `/vue/`
- Svelte: `/svelte/`
- Angular: `/angular/`

## Laravel

Blade, Livewire, and Inertia React/Vue/Svelte live in the companion package:

**https://github.com/aotr/open-a11y-laravel/wiki**

## Repository

- Source: https://github.com/aotr/open-a11y
- npm: https://www.npmjs.com/package/@aotr/open-a11y
- MIT licensed
