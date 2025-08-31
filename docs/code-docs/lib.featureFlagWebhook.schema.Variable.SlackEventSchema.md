[frontend](../wiki/packages) / [lib/featureFlagWebhook/schema](../wiki/lib.featureFlagWebhook.schema) / SlackEventSchema

# Variable: SlackEventSchema

> `const` **SlackEventSchema**: `ZodObject`\<\{ `event`: `ZodObject`\<\{ `bot_id`: `ZodString`; `channel`: `ZodString`; `subtype`: `ZodLiteral`\<`"bot_message"`\>; `text`: `ZodString`; `ts`: `ZodString`; `type`: `ZodLiteral`\<`"message"`\>; \}, `$strip`\>; `type`: `ZodLiteral`\<`"event_callback"`\>; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/featureFlagWebhook/schema.ts:81](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/lib/featureFlagWebhook/schema.ts#L81)

Schema for validating event callback requests from Slack.

## Remarks

This schema is used for incoming event callbacks, specifically for message events
sent by Slack. It validates that the event type is "event_callback" and that the
event contains the necessary properties for a message, including the message text,
subtype, bot ID, channel ID, and timestamp.

## Example

```ts
const eventCallback = {
  type: "event_callback",
  event: {
    type: "message",
    text: "Hello, world!",
    subtype: "bot_message",
    bot_id: "B123456",
    channel: "C123456",
    ts: "1234567890.123456",
  },
};
const result = SlackEventSchema.parse(eventCallback);
```

## Throws

If the event callback request does not match the expected format.
