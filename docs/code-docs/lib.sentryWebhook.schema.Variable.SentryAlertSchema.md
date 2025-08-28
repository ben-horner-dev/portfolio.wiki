[frontend](../wiki/packages) / [lib/sentryWebhook/schema](../wiki/lib.sentryWebhook.schema) / SentryAlertSchema

# Variable: SentryAlertSchema

> `const` **SentryAlertSchema**: `ZodObject`\<\{ `culprit`: `ZodOptional`\<`ZodString`\>; `event`: `ZodObject`\<\{ `environment`: `ZodOptional`\<`ZodString`\>; `event_id`: `ZodString`; `tags`: `ZodOptional`\<`ZodRecord`\<`ZodString`, `ZodString`\>\>; `timestamp`: `ZodString`; `user`: `ZodOptional`\<`ZodObject`\<\{ `email`: `ZodOptional`\<`ZodEmail`\>; `id`: `ZodOptional`\<`ZodString`\>; \}, `$strip`\>\>; \}, `$strip`\>; `id`: `ZodString`; `level`: `ZodEnum`\<*typeof* [`LogLevel`](../wiki/lib.logger.logger.Enumeration.LogLevel)\>; `message`: `ZodString`; `project`: `ZodString`; `url`: `ZodOptional`\<`ZodURL`\>; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/sentryWebhook/schema.ts:216](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/schema.ts#L216)

Schema representing a Sentry alert.

## Remarks

This schema is used to validate the structure of alerts sent from Sentry.
