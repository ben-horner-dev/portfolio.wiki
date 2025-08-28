[frontend](../wiki/packages) / [SentryWebhookTypes](../wiki/SentryWebhookTypes) / SentryWebhookPayload

# Type Alias: SentryWebhookPayload

> **SentryWebhookPayload** = `z.infer`\<*typeof* [`SentryWebhookPayloadSchema`](../wiki/lib.sentryWebhook.schema.Variable.SentryWebhookPayloadSchema)\>

Defined in: [apps/frontend/src/lib/sentryWebhook/types.ts:42](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/types.ts#L42)

Represents the payload structure of a Sentry webhook.

This type is inferred from the SentryWebhookPayloadSchema Zod schema.
It includes all the necessary fields that are expected in a Sentry
webhook payload, ensuring that any data processed conforms to the
defined structure.

## Remarks

This type is crucial for applications that integrate with Sentry,
as it allows for type-safe handling of incoming webhook data.

## Example

```ts
const payload: SentryWebhookPayload = {
  // Example fields based on the schema
  event: "error",
  project: "my-project",
  // ... other fields
};
```
