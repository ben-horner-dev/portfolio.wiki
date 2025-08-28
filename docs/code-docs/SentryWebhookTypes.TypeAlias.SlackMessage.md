[frontend](../wiki/packages) / [SentryWebhookTypes](../wiki/SentryWebhookTypes) / SlackMessage

# Type Alias: SlackMessage

> **SlackMessage** = `z.infer`\<*typeof* [`SlackMessageSchema`](../wiki/lib.sentryWebhook.schema.Variable.SlackMessageSchema)\>

Defined in: [apps/frontend/src/lib/sentryWebhook/types.ts:65](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/types.ts#L65)

Represents a message structure for sending to Slack.

This type is inferred from the SlackMessageSchema Zod schema.
It defines the structure of messages that can be sent to Slack,
ensuring that the content adheres to Slack's message formatting
requirements.

## Remarks

Using this type helps prevent errors when constructing messages
for Slack, as it enforces the correct structure and types for
message fields.

## Example

```ts
const message: SlackMessage = {
  text: "An error occurred!",
  channel: "#alerts",
  // ... other fields
};
```
