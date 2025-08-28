[frontend](../wiki/packages) / [instrumentation](../wiki/instrumentation) / onRequestError

# Variable: onRequestError()

> `const` **onRequestError**: (`error`, `request`, `errorContext`) => `void` = `Sentry.captureRequestError`

Defined in: [apps/frontend/src/instrumentation.ts:13](https://github.com/benhorner-dev/portfolio/blob/3ca24188925ecc73a95e263a9d1416d74938895a/apps/frontend/src/instrumentation.ts#L13)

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
