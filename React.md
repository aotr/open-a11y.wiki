# React

```bash
npm install @aotr/open-a11y react react-dom
```

## Provider

```tsx
"use client";

import { AccessibilityEngine, localStorageAdapter } from "@aotr/open-a11y";
import { AccessibilityProvider } from "@aotr/open-a11y/react";

const engine = new AccessibilityEngine({ storage: localStorageAdapter });

export function Root({ children }: { children: React.ReactNode }) {
  return (
    <AccessibilityProvider engine={engine} autoInit>
      {children}
    </AccessibilityProvider>
  );
}
```

`AccessibilityProvider` props:

| Prop | Default | Meaning |
| --- | --- | --- |
| `engine` | required | AccessibilityEngine instance |
| `autoInit` | `true` | Call `engine.init()` on mount |
| `showWidgetOnMount` | `false` | Mount the floating widget |
| `widgetOptions` | — | Initial UI options |

## Widget and panel

```tsx
import { AccessibilityWidget, AccessibilityPanel } from "@aotr/open-a11y/react";

<AccessibilityWidget config={{ position: "bottom-right" }} />
<AccessibilityPanel />
```

The widget component renders no DOM itself; it mounts the core web components.
Changing the `config` object remounts the widget while preserving engine state.

## Hooks

```tsx
import { useAccessibility, useAccessibilityTool } from "@aotr/open-a11y/react";

const { settings, states, toggleTool, applyProfile, reset } = useAccessibility();
const bold = useAccessibilityTool("font-weight");

bold.toggle();
bold.setEnabled(true);
```

`useAccessibilityTool` understands boolean, continuous, and exclusive tools. Use
the group key for exclusive state reads: `contrast` and `textAlign`.

## Re-exports

The React entry re-exports `AccessibilityEngine`, `localStorageAdapter`, and
`createMemoryAdapter` for single-import convenience.

Next: [Configuration](Configuration) · [State and Persistence](State-and-Persistence)
