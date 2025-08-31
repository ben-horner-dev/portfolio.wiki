[frontend](../wiki/packages) / [lib/featureFlagWebhook/schema](../wiki/lib.featureFlagWebhook.schema) / SlackRequestSchema

# Variable: SlackRequestSchema

> `const` **SlackRequestSchema**: `ZodDiscriminatedUnion`\<\[`ZodObject`\<\{ `challenge`: `ZodString`; `type`: `ZodLiteral`\<`"url_verification"`\>; \}, `$strip`\>, `ZodObject`\<\{ `event`: `ZodObject`\<\{ `bot_id`: `ZodString`; `channel`: `ZodString`; `subtype`: `ZodLiteral`\<`"bot_message"`\>; `text`: `ZodString`; `ts`: `ZodString`; `type`: `ZodLiteral`\<`"message"`\>; \}, `$strip`\>; `type`: `ZodLiteral`\<`"event_callback"`\>; \}, `$strip`\>\], `"type"`\>

Defined in: [apps/frontend/src/lib/featureFlagWebhook/schema.ts:118](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/lib/featureFlagWebhook/schema.ts#L118)

Schema for validating incoming Slack requests, which can either be a URL verification
request or an event callback request.

## Remarks

This schema uses a discriminated union to differentiate between the two types of
requests based on the `type` property. It ensures that only valid requests are processed,
reducing the risk of errors in handling different Slack interactions.

## Example

```ts
const request = {
  type: "event_callback",
  event: {
    type: "message",
    text: "Hello!",
    subtype: "bot_message",
    bot_id: "B123456",
    channel: "C123456",
    ts: "1234567890.123456",
  },
};
const result = SlackRequestSchema.parse(request);
```

## Throws

If the request does not match either the URL verification or event callback format.
