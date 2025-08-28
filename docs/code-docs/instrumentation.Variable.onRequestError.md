[frontend](../wiki/packages) / [instrumentation](../wiki/instrumentation) / onRequestError

# Variable: onRequestError()

> `const` **onRequestError**: (`error`, `request`, `errorContext`) => `void` = `Sentry.captureRequestError`

Defined in: [apps/frontend/src/instrumentation.ts:65](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/instrumentation.ts#L65)

Captures request errors using Sentry's error tracking.

This function is a direct reference to Sentry's `captureRequestError` method,
which captures errors that occur during request handling. It can be used to log
errors that happen in API routes or during server-side rendering.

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

## Param

The error object that needs to be captured.

## Returns

A promise that resolves when the error has been captured.

## Example

```ts
// Usage in an API route
export default async function handler(req, res) {
    try {
        // Your API logic here
    } catch (error) {
        await onRequestError(error);
        res.status(500).json({ message: "Internal Server Error" });
    }
}
```
