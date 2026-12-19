---
inclusion: auto
name: angular
description: "Engineering standard for Angular and TypeScript: architecture, components, signals and RxJS, HTTP, forms, routing, security, microfrontends, formatting, accessibility, performance and testing. Use when reading, writing, testing or reviewing Angular components, services, templates, styles or TypeScript code."
---

# Angular / TypeScript engineering standard

Where the repo has its own convention, follow it unless it conflicts with `security`. Where neither the repo nor the team defines a rule, apply this standard. Match the Angular version and style the repo uses; do not introduce a new style (e.g. NgModules vs standalone, RxJS vs signals) in one file without telling the user. When you deviate, say why.

## Architecture
- Organize by feature. Container components load data and handle events; presentational components receive inputs and emit outputs.
- Data access and business logic live in services, not in components or templates.
- New components are standalone when the repo uses standalone components.

## TypeScript
- `strict` mode. No `any`: use precise types, or `unknown` with narrowing. Type every API response.
- Explicit return types on public methods; `readonly` where values do not change. No non-null assertion (`!`) without a stated reason.

## Components and state
- `ChangeDetectionStrategy.OnPush`. Use signals and `computed` for local state where the repo uses them; `inject()` for dependencies when the repo does.
- Built-in control flow (`@if`, `@for` with `track`) where the repo's Angular version supports it.
- No function calls or heavy logic in templates; use `computed` or pure pipes. No direct DOM manipulation.
- Use a state library (e.g. NgRx) only if the repo already does.

## RxJS
- Prefer the `async` pipe; otherwise clean up with `takeUntilDestroyed`. No nested `subscribe`.
- Choose the flattening operator deliberately: `switchMap` for searches, `exhaustMap` or `concatMap` for submits so a double click does not send twice.
- Handle errors with `catchError` and show the user a meaningful state.

## HTTP
- Typed `HttpClient` calls in services. Authentication, error handling and correlation ids in interceptors (functional where the repo uses them).
- Base URLs from environment or runtime configuration; never hard-coded.
- Retry only idempotent requests, with a limit. Set timeouts.
- Never compute money with JavaScript `number` arithmetic. Amounts come from the backend as decimal strings; display them with Angular/Intl formatting, and leave calculations to the backend or a decimal library the repo already uses.

## Forms
- Typed reactive forms. Client-side validation mirrors the server's rules but the server stays authoritative.
- Disable submit while a request is pending; show validation errors next to fields and accessibly.

## Routing
- Lazy-load feature routes. Guards are for user experience only; the backend enforces authorization.

## Security
- Rely on Angular's sanitization. Never use `bypassSecurityTrust*` or `innerHTML` with data that is not fully trusted.
- No inline scripts or styles that break a Content Security Policy.
- Tokens: use the repo's authentication library . Do not store tokens or personal data in `localStorage`, `sessionStorage`, cookies or URLs unless that library requires it.
- No personal or financial data in `console` output or client-side error tracking.
- No secrets in frontend code: everything shipped to the browser is public.

## Microfrontends (shell and remotes)
- Contracts between shell and remotes (routes, shared libraries and their versions, custom events, shared state) are public APIs: change them only after telling the user, and keep them backward compatible.
- Shared libraries are singletons with aligned versions. No direct imports from another remote's internals.
- Each remote must also build and run on its own.

## Formatting and language
- Vietnamese text with diacritics must render, sort and search correctly.
- Format numbers, currency and dates with the `vi-VN` locale unless the repo defines otherwise; display times in `Asia/Ho_Chi_Minh`; parse API dates as ISO-8601 with offset.

## Accessibility
- WCAG 2.1 AA: semantic HTML, labels for every input, full keyboard operation, visible focus, sufficient contrast. ARIA only where native HTML is not enough.

## Performance
- Lazy routes and `@defer` for heavy content; `track` in every `@for`.
- Respect the bundle budgets in `angular.json`; do not add large libraries for small needs.

## Testing
- Use the repo's test runner. Test components through their public behaviour (TestBed, component harnesses), services with `HttpTestingController`. No real HTTP calls.
- Deterministic tests: control time and async work with the framework's fake timers.
- Cover loading, empty, error and permission-denied states, not only the happy path.
- Never weaken or skip tests to make them pass. Run the repo's test command and report the real result.

## Lint and format
- Follow the repo's ESLint and Prettier setup. Do not disable a rule inline without a comment explaining why.
