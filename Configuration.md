# Configuration

`mergeConfig` resolves package defaults, the engine snapshot, and explicit
overrides into one config.

```ts
import { mergeConfig } from "@aotr/open-a11y";

const config = mergeConfig({
  side: "right",
  position: "bottom-right",
  offset: [20, 20],
  blur: true,
  buttonSize: 56,
  buttonSizeMobile: 44,
  showButton: true,
  defaultLanguage: "en",
  brand: {
    name: "Acme",
    url: "https://example.com",
    footerText: "Accessibility tools by Acme",
    primary: "#1f4bd8",
    primaryDark: "#1739a8",
    accent: "#b23a25",
  },
  labels: {
    "widget.menuTitle": "Accessibility options",
  },
});
```

## Precedence

1. Explicit `createAccessibilityUI(engine, options)` values
2. `options.config` passed to the UI mount
3. `engine.config` (engine constructor config)
4. `DEFAULT_ACCESSIBILITY_CONFIG`

`mergeConfig(custom, base?)` overlays `custom` on an already-resolved base. Passing
`engine.config` as `base` preserves one precedence chain.

## Top-level options

| Option | Type | Default |
| --- | --- | --- |
| `side` | `right \| left` | `right` |
| `position` | `bottom-right \| bottom-left \| top-right \| top-left` | `bottom-right` |
| `offset` | `[number, number]` | `[20, 20]` |
| `blur` | boolean | `false` |
| `enabled` | boolean | `true` |
| `buttonSize` | number | `56` |
| `buttonSizeMobile` | number | `44` |
| `showButton` | boolean | `true` |
| `triggerSelector` | string | `""` |
| `defaultLanguage` / `lang` | string | `en` |

## Brand

`brand.primary`, `brand.primaryDark`, and `brand.accent` become CSS custom
properties. `brand.name`, `brand.url`, and `brand.footerText` control the optional
footer. Set `footerText` to `""` to hide it.

## Labels

Every UI string can be overridden by i18n key:

```ts
labels: {
  "widget.menuTitle": "Reading options",
  "widget.reset": "Clear all settings",
}
```

The same labels apply to the web component menu and the React inline panel.

## Features

`features.tools` and `features.profiles` are visibility flags. Defaults come from
the manifest, so new tools appear unless explicitly disabled.

```ts
features: {
  tools: { "dark-contrast": false },
  profiles: { "seizure-safe": false },
  languageChange: true,
}
```

Next: [State and Persistence](State-and-Persistence)
