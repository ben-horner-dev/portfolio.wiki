[frontend](../wiki/packages) / [constants](../wiki/constants-1) / USE\_DEV\_LOGGER\_TO\_AVOID\_INFINTE\_LOOP

# Variable: USE\_DEV\_LOGGER\_TO\_AVOID\_INFINTE\_LOOP

> `const` **USE\_DEV\_LOGGER\_TO\_AVOID\_INFINTE\_LOOP**: `false` = `false`

Defined in: [apps/frontend/src/lib/sentryWebhook/constants.ts:29](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/constants.ts#L29)

A constant that determines whether to use a development logger.

Setting this to `true` can help avoid infinite loops during logging in development mode,
but it may not be suitable for production environments where performance and logging
behavior need to be optimized.

## Constant

## Default

```ts
false
```

## Remarks

When set to `true`, the application will utilize a development logger that may include
additional debugging information. This is particularly useful during the development
phase to trace issues without causing recursion in logging.

## Example

```ts
// To enable the development logger
if (USE_DEV_LOGGER_TO_AVOID_INFINTE_LOOP) {
    console.log("Development logger is active.");
}
```
