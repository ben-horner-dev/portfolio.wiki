[frontend](../wiki/packages) / [instrumentation-client](../wiki/instrumentation-client) / onRouterTransitionStart

# Variable: onRouterTransitionStart()

> `const` **onRouterTransitionStart**: (`href`, `navigationType`) => `void` = `Sentry.captureRouterTransitionStart`

Defined in: [apps/frontend/src/instrumentation-client.ts:86](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/instrumentation-client.ts#L86)

Captures the start of a router transition using Sentry.

A handler for Next.js' `onRouterTransitionStart` hook in `instrumentation-client.ts` to record navigation spans in Sentry.

## Parameters

### href

`string`

### navigationType

`string`

## Returns

`void`

## Remarks

This function is exported for use in other parts of the application to track when a router transition begins.
It helps in monitoring user navigation and identifying potential issues during route changes.

## Returns

This function does not return a value.

## Example

```ts
// Use the onRouterTransitionStart in your routing logic
import { onRouterTransitionStart } from './instrumentation-client';
router.events.on('routeChangeStart', onRouterTransitionStart);
```
