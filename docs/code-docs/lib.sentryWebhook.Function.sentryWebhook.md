[frontend](../wiki/packages) / [lib/sentryWebhook](../wiki/lib.sentryWebhook) / sentryWebhook

# Function: sentryWebhook()

> **sentryWebhook**(`request`, `slackWebhookUrl?`): `Promise`\<`NextResponse`\<\{ `message`: `string`; `success`: `boolean`; \}\> \| `NextResponse`\<\{ `error`: `string`; `timestamp`: `string`; \}\>\>

Defined in: [apps/frontend/src/lib/sentryWebhook/index.ts:29](https://github.com/benhorner-dev/portfolio/blob/b36122b529094f4aeb10592c7df5ce83d5ce1b44/apps/frontend/src/lib/sentryWebhook/index.ts#L29)

## Parameters

### request

`NextRequest`

### slackWebhookUrl?

`string`

## Returns

`Promise`\<`NextResponse`\<\{ `message`: `string`; `success`: `boolean`; \}\> \| `NextResponse`\<\{ `error`: `string`; `timestamp`: `string`; \}\>\>
