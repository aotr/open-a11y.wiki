# Vue

```bash
npm install @aotr/open-a11y vue
```

## Plugin

```ts
import { createApp } from "vue";
import { AccessibilityEngine, localStorageAdapter } from "@aotr/open-a11y";
import { createAccessibilityPlugin } from "@aotr/open-a11y/vue";

const engine = new AccessibilityEngine({ storage: localStorageAdapter });

createApp(App)
  .use(createAccessibilityPlugin(engine, { showWidgetOnMount: true }))
  .mount("#app");
```

Plugin options:

| Option | Meaning |
| --- | --- |
| `showWidgetOnMount` | Mount the floating widget during install |
| `widgetOptions` | Position, side, offset, blur, container, config overrides |

## Composable

```vue
<script setup lang="ts">
import { useAccessibility } from "@aotr/open-a11y/vue";

const { settings, states, toggleTool, setFontScale, applyProfile, reset } =
  useAccessibility();
</script>

<template>
  <button
    type="button"
    :aria-pressed="states['font-weight'] === true"
    @click="toggleTool('font-weight')"
  >
    Bold text
  </button>
  <pre>{{ settings.states }}</pre>
</template>
```

The context exposes readonly reactive `settings`, computed `states`, `engine`, all
engine actions, `showWidget`, `hideWidget`, and `dispose`.

## Declarative widget

```vue
<script setup lang="ts">
import { A11yWidget } from "@aotr/open-a11y/vue";

const options = {
  position: "bottom-right" as const,
  config: { buttonSize: 56 },
};
</script>

<template>
  <A11yWidget :options="options" />
</template>
```

The component renders no markup. It mounts the web components and remounts when
`options` changes.

Next: [Configuration](Configuration)
