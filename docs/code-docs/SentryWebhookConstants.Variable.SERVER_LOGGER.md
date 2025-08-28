[frontend](../wiki/packages) / [SentryWebhookConstants](../wiki/SentryWebhookConstants) / SERVER\_LOGGER

# Variable: SERVER\_LOGGER

> `const` **SERVER\_LOGGER**: `true` = `true`

Defined in: [apps/frontend/src/lib/sentryWebhook/constants.ts:52](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/sentryWebhook/constants.ts#L52)

A constant that indicates whether the server logger is enabled.

## Constant

## Default

```ts
true
```

## Remarks

This logger is responsible for logging server-side events and errors. When set to true,
it enables the server logger, which is crucial for monitoring and debugging purposes.

## Examples

```ts
// Check if the server logger is enabled
if (SERVER_LOGGER) {
    console.log("Server logger is enabled.");
}
```

```ts
// Example of initializing the server logger
function initializeLogger() {
    if (!SERVER_LOGGER) {
        throw new Error("Server logger is not enabled.");
    }
    // Proceed with logger initialization
}
```

## Throws

Throws an error if the logger fails to initialize.
