[frontend](../wiki/packages) / [SentryWebhookTypes](../wiki/SentryWebhookTypes) / SlackMessage

# Type Alias: SlackMessage

> **SlackMessage** = `z.infer`\<*typeof* [`SlackMessageSchema`](../wiki/lib.sentryWebhook.schema.Variable.SlackMessageSchema)\>

Defined in: [apps/frontend/src/lib/sentryWebhook/types.ts:60](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/lib/sentryWebhook/types.ts#L60)

Represents a Slack message structure.

This type is inferred from the SlackMessageSchema Zod schema.
It defines the format of messages that can be sent to Slack,
ensuring that all required fields are present and correctly typed.

## Remarks

Utilizing this type helps in constructing messages that comply
with Slack's message format, reducing the likelihood of errors
when sending messages to Slack channels.

## Example

```ts
const message: SlackMessage = {
  text: "Hello, Slack!",
  channel: "#general",
  // Additional fields as per the schema
};
```
