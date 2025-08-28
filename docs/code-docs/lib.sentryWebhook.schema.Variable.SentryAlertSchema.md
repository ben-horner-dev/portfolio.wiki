[frontend](../wiki/packages) / [lib/sentryWebhook/schema](../wiki/lib.sentryWebhook.schema) / SentryAlertSchema

# Variable: SentryAlertSchema

> `const` **SentryAlertSchema**: `ZodObject`\<\{ `culprit`: `ZodOptional`\<`ZodString`\>; `event`: `ZodObject`\<\{ `environment`: `ZodOptional`\<`ZodString`\>; `event_id`: `ZodString`; `tags`: `ZodOptional`\<`ZodRecord`\<`ZodString`, `ZodString`\>\>; `timestamp`: `ZodString`; `user`: `ZodOptional`\<`ZodObject`\<\{ `email`: `ZodOptional`\<`ZodEmail`\>; `id`: `ZodOptional`\<`ZodString`\>; \}, `$strip`\>\>; \}, `$strip`\>; `id`: `ZodString`; `level`: `ZodEnum`\<*typeof* [`LogLevel`](../wiki/lib.logger.logger.Enumeration.LogLevel)\>; `message`: `ZodString`; `project`: `ZodString`; `url`: `ZodOptional`\<`ZodURL`\>; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/sentryWebhook/schema.ts:88](https://github.com/benhorner-dev/portfolio/blob/f534aaf1f73a04187e6ae751824f0529f9a5b5bb/apps/frontend/src/lib/sentryWebhook/schema.ts#L88)
