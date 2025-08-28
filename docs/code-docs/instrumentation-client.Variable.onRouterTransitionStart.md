[frontend](../wiki/packages) / [instrumentation-client](../wiki/instrumentation-client) / onRouterTransitionStart

# Variable: onRouterTransitionStart()

> `const` **onRouterTransitionStart**: (`href`, `navigationType`) => `void` = `Sentry.captureRouterTransitionStart`

Defined in: [apps/frontend/src/instrumentation-client.ts:24](https://github.com/benhorner-dev/portfolio/blob/f534aaf1f73a04187e6ae751824f0529f9a5b5bb/apps/frontend/src/instrumentation-client.ts#L24)

A handler for Next.js' `onRouterTransitionStart` hook in `instrumentation-client.ts` to record navigation spans in Sentry.

## Parameters

### href

`string`

### navigationType

`string`

## Returns

`void`
