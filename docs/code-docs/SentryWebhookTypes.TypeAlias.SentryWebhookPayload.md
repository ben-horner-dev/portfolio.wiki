[frontend](../wiki/packages) / [SentryWebhookTypes](../wiki/SentryWebhookTypes) / SentryWebhookPayload

# Type Alias: SentryWebhookPayload

> **SentryWebhookPayload** = `z.infer`\<*typeof* [`SentryWebhookPayloadSchema`](../wiki/lib.sentryWebhook.schema.Variable.SentryWebhookPayloadSchema)\>

Defined in: [apps/frontend/src/lib/sentryWebhook/types.ts:38](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/lib/sentryWebhook/types.ts#L38)

Represents the payload structure of a Sentry webhook.

This type is inferred from the SentryWebhookPayloadSchema Zod schema.
It includes all the necessary fields that are expected in a webhook
payload sent by Sentry when an alert is triggered.

## Remarks

This type is crucial for ensuring that the data received from Sentry
adheres to the expected format, allowing for safe access to its properties.

## Example

```ts
const payload: SentryWebhookPayload = {
  // Example payload structure here
};
```
