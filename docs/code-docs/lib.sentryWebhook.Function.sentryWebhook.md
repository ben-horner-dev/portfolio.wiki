[frontend](../wiki/packages) / [lib/sentryWebhook](../wiki/lib.sentryWebhook) / sentryWebhook

# Function: sentryWebhook()

> **sentryWebhook**(`request`, `slackWebhookUrl?`): `Promise`\<`NextResponse`\<\{ `message`: `string`; `success`: `boolean`; \}\> \| `NextResponse`\<\{ `error`: `string`; `timestamp`: `string`; \}\>\>

Defined in: [apps/frontend/src/lib/sentryWebhook/index.ts:29](https://github.com/benhorner-dev/portfolio/blob/a3967d95a59abeea45a067c5fa145955ce77f856/apps/frontend/src/lib/sentryWebhook/index.ts#L29)

## Parameters

### request

`NextRequest`

### slackWebhookUrl?

`string`

## Returns

`Promise`\<`NextResponse`\<\{ `message`: `string`; `success`: `boolean`; \}\> \| `NextResponse`\<\{ `error`: `string`; `timestamp`: `string`; \}\>\>
