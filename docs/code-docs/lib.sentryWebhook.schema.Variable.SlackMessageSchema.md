[frontend](../wiki/packages) / [lib/sentryWebhook/schema](../wiki/lib.sentryWebhook.schema) / SlackMessageSchema

# Variable: SlackMessageSchema

> `const` **SlackMessageSchema**: `ZodObject`\<\{ `blocks`: `ZodOptional`\<`ZodArray`\<`ZodObject`\<\{ `elements`: `ZodOptional`\<`ZodArray`\<`ZodObject`\<\{ `style`: `ZodOptional`\<...\>; `text`: `ZodObject`\<..., ...\>; `type`: `ZodString`; `url`: `ZodURL`; \}, `$strip`\>\>\>; `fields`: `ZodOptional`\<`ZodArray`\<`ZodObject`\<\{ `text`: `ZodString`; `type`: `ZodString`; \}, `$strip`\>\>\>; `text`: `ZodOptional`\<`ZodObject`\<\{ `emoji`: `ZodOptional`\<`ZodBoolean`\>; `text`: `ZodString`; `type`: `ZodString`; \}, `$strip`\>\>; `type`: `ZodString`; \}, `$strip`\>\>\>; `icon_emoji`: `ZodOptional`\<`ZodString`\>; `text`: `ZodOptional`\<`ZodString`\>; `username`: `ZodOptional`\<`ZodString`\>; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/sentryWebhook/schema.ts:81](https://github.com/benhorner-dev/portfolio/blob/a3967d95a59abeea45a067c5fa145955ce77f856/apps/frontend/src/lib/sentryWebhook/schema.ts#L81)
