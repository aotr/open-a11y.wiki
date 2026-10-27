# State and Persistence

`AccessibilityEngine` is the public state owner. `StateManager` is internal.

## Canonical state

Exclusive tools store the active tool ID under their group key:

```ts
{
  contrast: "high-contrast",       // or false
  textAlign: "text-align-center",  // or false
  fontSize: 1.5,
  lineHeight: 1.4,
  letterSpacing: 2,
  "font-weight": true,
  activeProfile: "vision-impaired",
}
```

Profiles and individual tools write the same vocabulary. Legacy saved states like
`{ "high-contrast": true }` are migrated during hydration.

## Persistence

```ts
import { AccessibilityEngine, localStorageAdapter } from "@aotr/open-a11y";

const engine = new AccessibilityEngine({ storage: localStorageAdapter });
await engine.init();
```

`engine.init()` hydrates storage and applies saved tools. Writes are serialized
through the storage adapter and pending writes can be flushed in tests:

```ts
await (engine as any).flushPersistence?.();
```

In production use the engine API rather than reaching into StateManager.

## Transactions

Each `toggleTool`, `applyProfile`, language change, and reset performs one state
transaction and one persistence write. Profile application also clears
`activeProfile` in the same write.

## Reset

```ts
engine.reset();
```

Reset preserves the current language, clears tool state, applies defaults, and
removes injected CSS/classes.

Next: [CSP and Security](CSP-and-Security)
