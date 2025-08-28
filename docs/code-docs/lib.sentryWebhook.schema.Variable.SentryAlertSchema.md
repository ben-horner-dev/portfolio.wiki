[frontend](../wiki/packages) / [lib/sentryWebhook/schema](../wiki/lib.sentryWebhook.schema) / SentryAlertSchema

# Variable: SentryAlertSchema

> `const` **SentryAlertSchema**: `ZodObject`\<\{ `culprit`: `ZodOptional`\<`ZodString`\>; `event`: `ZodObject`\<\{ `environment`: `ZodOptional`\<`ZodString`\>; `event_id`: `ZodString`; `tags`: `ZodOptional`\<`ZodRecord`\<`ZodString`, `ZodString`\>\>; `timestamp`: `ZodString`; `user`: `ZodOptional`\<`ZodObject`\<\{ `email`: `ZodOptional`\<`ZodEmail`\>; `id`: `ZodOptional`\<`ZodString`\>; \}, `$strip`\>\>; \}, `$strip`\>; `id`: `ZodString`; `level`: `ZodEnum`\<*typeof* [`LogLevel`](../wiki/lib.logger.logger.Enumeration.LogLevel)\>; `message`: `ZodString`; `project`: `ZodString`; `url`: `ZodOptional`\<`ZodURL`\>; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/sentryWebhook/schema.ts:88](https://github.com/benhorner-dev/portfolio/blob/af8f40dbe63b02082cb88421ea1239d046a1b24d/apps/frontend/src/lib/sentryWebhook/schema.ts#L88)
