# Vanilla JavaScript

The core package has no framework peer dependency. The UI is rendered with the
`<asw-widget>` and `<asw-menu>` custom elements.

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
    side: "right",
    position: "bottom-right",
    blur: true,
  }),
});

await engine.init();
const controller = createAccessibilityUI(engine);
```

## Lifecycle

- `engine.init()` loads translations, hydrates storage, and applies saved tools.
- `createAccessibilityUI(engine)` mounts one widget session.
- `controller.destroy()` removes the widget and its listeners.
- Mounting another widget replaces the previous session through the lifecycle
  registry.

## UI overrides

```ts
createAccessibilityUI(engine, {
  position: "top-left",
  offsetX: 24,
  offsetY: 24,
  side: "left",
  blur: false,
  config: {
    buttonSize: 64,
    showButton: true,
  },
});
```

Omitted options fall back to `engine.config`.

## Events and triggers

- `Alt+A` opens/closes the menu.
- `Alt+R` resets accessibility settings.
- `Escape` closes the menu or description modal.
- Header buttons can use `data-asw-toggle`.
- External triggers can use `triggerSelector` in config.
- `document.dispatchEvent(new CustomEvent("asw:toggle-accessibility"))` toggles
  the widget.

## Reset

```ts
engine.reset();
```

Reset clears the state transaction, applies default tool states, removes injected
styles, root classes, and `--asw-font-scale`.

Next: [Configuration](Configuration) · [State and Persistence](State-and-Persistence)
