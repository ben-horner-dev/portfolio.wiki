[frontend](../wiki/packages) / SentryWebhookTypes

# SentryWebhookTypes

## Remarks

This module defines TypeScript types that are inferred from Zod schemas
related to Sentry webhook payloads and Slack messages. These types are
used to ensure type safety when handling data received from Sentry webhooks
and when formatting messages for Slack.

The types are derived from Zod schemas, which provide runtime validation
and parsing capabilities, ensuring that the data conforms to the expected
structure.

## Type Aliases

- [SentryAlert](../wiki/SentryWebhookTypes.TypeAlias.SentryAlert)
- [SentryWebhookPayload](../wiki/SentryWebhookTypes.TypeAlias.SentryWebhookPayload)
- [SlackMessage](../wiki/SentryWebhookTypes.TypeAlias.SlackMessage)
