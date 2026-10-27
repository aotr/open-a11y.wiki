# Troubleshooting

## The widget does not appear

1. Confirm `engine.init()` was awaited.
2. Confirm `createAccessibilityUI(engine)` was called.
3. Check `config.enabled` and `config.showButton`.
4. Check the browser console for a CSP or custom-element error.
5. Confirm only one widget session is mounted.

## CSS is blocked by CSP

Call `setStyleNonce(...)` before mounting the widget. See
[CSP and Security](CSP-and-Security).

## Vue composable throws

`useAccessibility()` must run under the plugin:

```ts
app.use(createAccessibilityPlugin(engine));
```

## Angular widget does not mount

- Call `mountAccessibilityWidget(service, options)` after the view exists, for
  example inside `afterNextRender`.
- Register the engine with `provideAccessibility(engine)`.
- Ensure `@angular/core` is installed and the engine was initialized.

## Duplicate widgets

All adapters use one process-wide lifecycle registry. A new mount replaces the
previous session. If two frameworks or wrappers mount, keep one owner and let the
others call `hideWidget`/`destroy`.

## State does not persist

- Use a working storage adapter (`localStorageAdapter` or `createMemoryAdapter`).
- Check `asw-user-settings` in storage.
- In tests, await pending persistence.

## Settings look stale after a profile

Profiles write canonical group keys (`contrast`, `textAlign`) and continuous
values. Read those keys rather than individual tool IDs.

## Build or type errors

- Run `npm run lint`.
- Run `npm test`.
- Run `npm run build` and `npm run test:dist`.
- For Angular, rebuild `angular-lib` before the demo.

## Legacy preferences

Old exclusive-tool keys are migrated on hydration. No manual migration is
required.
