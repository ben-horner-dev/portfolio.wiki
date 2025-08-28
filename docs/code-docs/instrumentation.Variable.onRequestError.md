[frontend](../wiki/packages) / [instrumentation](../wiki/instrumentation) / onRequestError

# Variable: onRequestError()

> `const` **onRequestError**: (`error`, `request`, `errorContext`) => `void` = `Sentry.captureRequestError`

Defined in: [apps/frontend/src/instrumentation.ts:13](https://github.com/benhorner-dev/portfolio/blob/cd20b4d606c18f29feb7cd86063cd20cc62ea1ac/apps/frontend/src/instrumentation.ts#L13)

Reports errors passed to the the Next.js `onRequestError` instrumentation hook.

## Parameters

### error

`unknown`

### request

`RequestInfo`

### errorContext

`ErrorContext`

## Returns

`void`
