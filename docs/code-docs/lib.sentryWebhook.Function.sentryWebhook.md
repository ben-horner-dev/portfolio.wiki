[frontend](../wiki/packages) / [lib/sentryWebhook](../wiki/lib.sentryWebhook) / sentryWebhook

# Function: sentryWebhook()

> **sentryWebhook**(`request`, `slackWebhookUrl?`): `Promise`\<`NextResponse`\<\{ `message`: `string`; `success`: `boolean`; \}\> \| `NextResponse`\<\{ `error`: `string`; `timestamp`: `string`; \}\>\>

Defined in: [apps/frontend/src/lib/sentryWebhook/index.ts:52](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/index.ts#L52)

Processes the incoming Sentry webhook request.

## Parameters

### request

`NextRequest`

The incoming Next.js request containing the Sentry webhook data.

### slackWebhookUrl?

`string`

The URL of the Slack webhook to which alerts should be sent.

## Returns

`Promise`\<`NextResponse`\<\{ `message`: `string`; `success`: `boolean`; \}\> \| `NextResponse`\<\{ `error`: `string`; `timestamp`: `string`; \}\>\>

A NextResponse indicating the success or failure of the operation.

## Throws

ConfigurationError if required environment variables are not set.

## Throws

AuthenticationError if the Sentry signature verification fails.

## Throws

DomainError if the webhook data does not contain actionable information.

## Throws

z.ZodError if the validation of the payload fails.

## Example

```ts
const response = await sentryWebhook(req, process.env.SLACK_WEBHOOK_URL);
```
