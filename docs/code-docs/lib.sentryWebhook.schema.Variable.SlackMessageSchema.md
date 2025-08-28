[frontend](../wiki/packages) / [lib/sentryWebhook/schema](../wiki/lib.sentryWebhook.schema) / SlackMessageSchema

# Variable: SlackMessageSchema

> `const` **SlackMessageSchema**: `ZodObject`\<\{ `blocks`: `ZodOptional`\<`ZodArray`\<`ZodObject`\<\{ `elements`: `ZodOptional`\<`ZodArray`\<`ZodObject`\<\{ `style`: `ZodOptional`\<...\>; `text`: `ZodObject`\<..., ...\>; `type`: `ZodString`; `url`: `ZodURL`; \}, `$strip`\>\>\>; `fields`: `ZodOptional`\<`ZodArray`\<`ZodObject`\<\{ `text`: `ZodString`; `type`: `ZodString`; \}, `$strip`\>\>\>; `text`: `ZodOptional`\<`ZodObject`\<\{ `emoji`: `ZodOptional`\<`ZodBoolean`\>; `text`: `ZodString`; `type`: `ZodString`; \}, `$strip`\>\>; `type`: `ZodString`; \}, `$strip`\>\>\>; `icon_emoji`: `ZodOptional`\<`ZodString`\>; `text`: `ZodOptional`\<`ZodString`\>; `username`: `ZodOptional`\<`ZodString`\>; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/sentryWebhook/schema.ts:188](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/schema.ts#L188)

Schema representing a Slack message.

## Remarks

This schema is used to validate the structure of messages sent to Slack.
