# Svelte

```bash
npm install @aotr/open-a11y svelte
```

The Svelte adapter ships a readable store and a widget action. It does not require
a compiled `.svelte` component from the package.

## Store

```svelte
<script lang="ts">
  import { AccessibilityEngine, localStorageAdapter } from "@aotr/open-a11y";
  import { createAccessibilityStore } from "@aotr/open-a11y/svelte";

  const engine = new AccessibilityEngine({ storage: localStorageAdapter });
  const a11y = createAccessibilityStore(engine);

  void engine.init();
</script>

<button
  type="button"
  aria-pressed={$a11y.states["font-weight"] === true}
  onclick={() => a11y.toggleTool("font-weight")}
>
  Bold text
</button>
```

The store exposes:

- `engine`
- actions for tools, profiles, language, reset
- `isToolEnabled` and `getToolValue`
- `showWidget` and `hideWidget`

## Widget action

```svelte
<script lang="ts">
  import { accessibilityWidget } from "@aotr/open-a11y/svelte";

  const options = { engine };
</script>

<div use:accessibilityWidget={options}></div>
```

Update the action value to remount with new UI options. The action destroys its
controller on node removal.

Next: [Configuration](Configuration)
