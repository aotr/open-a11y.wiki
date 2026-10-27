# CSP and Security

open-a11y injects its visual effects through `<style>` elements. Under a strict
Content-Security-Policy, those styles need a nonce.

## Set a nonce

```ts
import { setStyleNonce } from "@aotr/open-a11y";

setStyleNonce(
  document.querySelector<HTMLMetaElement>('meta[name="csp-nonce"]')?.content,
);
```

Every existing and future stylesheet created by the injector receives the nonce.
The React and framework entries use the same injector, so one call is enough.

## What is injected

- Tool stylesheets with `data-asw="true"`
- Root classes such as `asw-filter` and `asw-line-height`
- The `--asw-font-scale` custom property
- No inline event handlers
- No external runtime assets beyond the package and its icon dependency

## Reset cleanup

`removeAllStylesheets()` removes:

- `style[id^="asw-"]`
- root classes beginning `asw-`
- `--asw-font-scale`

## Trust boundaries

- Config is developer-controlled.
- Labels and footer text are rendered as text, not HTML.
- Stored preferences are normalized on hydration.
- The widget reads only its own storage key, `asw-user-settings`.

Next: [Live Demos](Live-Demos)
