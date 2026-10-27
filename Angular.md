# Angular

```bash
npm install @aotr/open-a11y @angular/core
```

The Angular entry is built with ng-packagr and provides AOT-ready provider
metadata. Create the engine, initialize it, and register it at bootstrap.

## Bootstrap

```ts
import { bootstrapApplication } from "@angular/platform-browser";
import { AccessibilityEngine, localStorageAdapter } from "@aotr/open-a11y";
import { provideAccessibility } from "@aotr/open-a11y/angular";
import { App } from "./app";

const engine = new AccessibilityEngine({ storage: localStorageAdapter });

await engine.init();
bootstrapApplication(App, {
  providers: [provideAccessibility(engine)],
});
```

## Service

```ts
import { Component, inject } from "@angular/core";
import { AccessibilityService } from "@aotr/open-a11y/angular";

@Component({
  selector: "app-toolbar",
  template: `
    <button type="button" (click)="service.toggleTool('font-weight')">
      Bold text
    </button>
  `,
})
export class Toolbar {
  readonly service = inject(AccessibilityService);
}
```

`service.settings` and `service.states` are Angular signals. The service exposes
profile, language, reset, tool, and widget actions.

## Mount helper

```ts
import { Component, afterNextRender, inject } from "@angular/core";
import {
  AccessibilityService,
  mountAccessibilityWidget,
} from "@aotr/open-a11y/angular";

@Component({ selector: "app-root", template: "" })
export class App {
  readonly service = inject(AccessibilityService);

  constructor() {
    afterNextRender(() =>
      mountAccessibilityWidget(this.service, { side: "right" }),
    );
  }
}
```

Call the helper after the view exists. It returns the widget controller; destroy
it to remount with new options.

Next: [Configuration](Configuration)
