[frontend](../wiki/packages) / [SentryWebhookConstants](../wiki/SentryWebhookConstants) / USE\_DEV\_LOGGER\_TO\_AVOID\_INFINTE\_LOOP

# Variable: USE\_DEV\_LOGGER\_TO\_AVOID\_INFINTE\_LOOP

> `const` **USE\_DEV\_LOGGER\_TO\_AVOID\_INFINTE\_LOOP**: `false` = `false`

Defined in: [apps/frontend/src/lib/sentryWebhook/constants.ts:25](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/sentryWebhook/constants.ts#L25)

A constant that determines whether to use a development logger to avoid infinite loops.

## Constant

## Default

```ts
false
```

## Remarks

When set to true, this logger is intended for development purposes only and can help
prevent infinite loops that may occur during error logging. It is recommended to keep this
set to false in production environments to ensure that the standard logging behavior is maintained.

## Example

```ts
// Usage in a development environment
if (USE_DEV_LOGGER_TO_AVOID_INFINTE_LOOP) {
    console.log("Using development logger to avoid infinite loops.");
}
```
