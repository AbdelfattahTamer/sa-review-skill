# Frontend checklist (Angular)

Check `@angular/core` in `package.json` first. Rules marked with a version apply from that version on. In an older project, judge new code by the project's own style.

## Component design
- One responsibility per component. Container and presentational parts are split.
- Inputs and outputs, not shared mutable state. No business logic in templates.
- 17+: `@if`, `@for` and `@switch` in new code, not `*ngIf`, `*ngFor` and `*ngSwitch`. Standalone components (`standalone: true` in 17 and 18, the default from 19).
- Where the project uses `inject()`, signals, `viewChild()` or `#private` members, new code does too.
- Components over about 500 lines and functions over about 80 lines need splitting.

## Change detection
- `OnPush` on new components. From 22 it is the default, so flag `ChangeDetectionStrategy.Eager` there instead.
- No method calls, getters with work in them, or heavy pipes in templates
- `trackBy` on `*ngFor`. For `@for`, a stable `track` key, not `$index`, when the list can change.
- `effect()` and `computed()` read signals only. Reading a plain field inside them goes stale without an error.

## RxJS and async
- Every subscription closes: `async` pipe, `toSignal`, `takeUntilDestroyed` or `takeUntil`. One-shot HTTP calls complete by themselves, but their callback can still run after the component is gone.
- No nested `subscribe`. The right operator: `switchMap` for "latest wins", `concatMap` for order, `exhaustMap` for submit buttons, `mergeMap` only when order does not matter.
- Errors are handled, and an error inside a long-lived stream does not end it
- Loading flags are reset on failure as well as success (`finalize`)

## State and data flow
- One clear owner for each piece of state (service, store or signal)
- No direct DOM changes. Immutable updates where `OnPush` or signals depend on them.
- `??`, not `||`, for defaults where `0`, `''` or `false` is a valid value. Page index `0` is the usual case.

## Forms
- Validation matches what the API accepts, and errors are shown to the user
- Submit is disabled or guarded while saving. Nothing fails silently.
- Reactive forms in projects that use them, not new `[(ngModel)]`

## HTTP and services
- Typed responses, no `any`
- Loading, error and empty states exist
- `HttpClient` calls live in services, not components
- No large page size used in place of paging or search

## Accessibility and translation
- Semantic elements, labels, keyboard operation, focus management, no meaning by colour alone
- `alt` on images. An accessible name on icon-only buttons.
- In a translated app: no hardcoded text in templates or `aria-label`, and every new key exists in every language file

## Performance
- Lazy-loaded routes. Heavy libraries loaded with `import()` where they are used.
- Virtual scrolling or paging for long lists

## Security
- No new `bypassSecurityTrust*`, and no HTML written straight to the DOM (`nativeElement.innerHTML`). Angular sanitizes a plain `[innerHTML]` binding, so that alone is not XSS.
- Safe URL handling, and `https://` for production addresses
- No tokens, secrets or personal data in client code, browser storage or logs. No `Math.random()` for tokens or codes.
- Guards deny by default

## Type safety and maintainability
- No new `any`, `@ts-ignore`, `@ts-expect-error`, or `eslint-disable` without a rule name
- Clear names, no duplicated logic, no dead or commented-out code, no `console.log`
- Consistent with the components and services around it

## Severity here
CRITICAL: XSS, or broken behaviour on a main path. HIGH: likely bug, leaked subscription, missing edge case. MEDIUM: unclear logic, accessibility gap, missing translation.

Leave formatting, import order and quote style to the linter.
