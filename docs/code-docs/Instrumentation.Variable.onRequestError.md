[frontend](../wiki/packages) / [Instrumentation](../wiki/Instrumentation) / onRequestError

# Variable: onRequestError()

> `const` **onRequestError**: (`error`, `request`, `errorContext`) => `void` = `Sentry.captureRequestError`

Defined in: [apps/frontend/src/instrumentation.ts:61](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/instrumentation.ts#L61)

Captures request errors using Sentry's captureRequestError function.

This function is a direct reference to Sentry's error capturing mechanism, allowing developers to
log errors that occur during request handling. It can be used in middleware or API routes to
ensure that any unhandled errors are reported to Sentry for monitoring and debugging purposes.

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

The error object to be captured.

## Returns

A promise that resolves when the error has been captured.

## Example

```ts
// Example usage in an API route
export default async function handler(req, res) {
  try {
    // Your request handling logic
  } catch (error) {
    await onRequestError(error);
    res.status(500).json({ message: "Internal Server Error" });
  }
}
```
