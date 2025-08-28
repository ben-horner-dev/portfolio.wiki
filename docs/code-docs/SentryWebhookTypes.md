[frontend](../wiki/packages) / SentryWebhookTypes

# SentryWebhookTypes

## Remarks

This module defines TypeScript types that are inferred from Zod schemas
related to Sentry webhooks and Slack messages. These types are used to
ensure type safety and validation when handling data received from Sentry
webhooks and when sending messages to Slack.

The types are derived from Zod schemas, which provide runtime validation
and parsing capabilities. This ensures that the data structures conform
to the expected formats, reducing the likelihood of runtime errors.

## Type Aliases

- [SentryAlert](../wiki/SentryWebhookTypes.TypeAlias.SentryAlert)
- [SentryWebhookPayload](../wiki/SentryWebhookTypes.TypeAlias.SentryWebhookPayload)
- [SlackMessage](../wiki/SentryWebhookTypes.TypeAlias.SlackMessage)
