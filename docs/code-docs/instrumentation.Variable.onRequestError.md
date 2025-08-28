[frontend](../wiki/packages) / [instrumentation](../wiki/instrumentation) / onRequestError

# Variable: onRequestError()

> `const` **onRequestError**: (`error`, `request`, `errorContext`) => `void` = `Sentry.captureRequestError`

Defined in: [apps/frontend/src/instrumentation.ts:13](https://github.com/benhorner-dev/portfolio/blob/0e9d0e504e7eee41beb58859ec8f4465c8293147/apps/frontend/src/instrumentation.ts#L13)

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
