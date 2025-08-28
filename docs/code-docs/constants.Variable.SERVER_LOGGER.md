[frontend](../wiki/packages) / [constants](../wiki/constants-1) / SERVER\_LOGGER

# Variable: SERVER\_LOGGER

> `const` **SERVER\_LOGGER**: `true` = `true`

Defined in: [apps/frontend/src/lib/sentryWebhook/constants.ts:50](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/constants.ts#L50)

A constant that indicates whether the server logger is enabled.

When set to `true`, the server logger will capture logs from the application,
which can be useful for monitoring and debugging purposes in production.

## Constant

## Default

```ts
true
```

## Remarks

Enabling the server logger allows for centralized logging of application events,
errors, and other significant information. This is crucial for maintaining
observability in production environments.

## Example

```ts
// To log an error when the server logger is enabled
if (SERVER_LOGGER) {
    console.error("An error occurred while processing the request.");
}
```
