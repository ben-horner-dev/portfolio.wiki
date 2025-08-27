[frontend](../wiki/packages) / [lib/sentryWebhook](../wiki/lib.sentryWebhook) / sentryWebhook

# Function: sentryWebhook()

> **sentryWebhook**(`request`, `slackWebhookUrl?`): `Promise`\<`NextResponse`\<\{ `message`: `string`; `success`: `boolean`; \}\> \| `NextResponse`\<\{ `error`: `string`; `timestamp`: `string`; \}\>\>

Defined in: [apps/frontend/src/lib/sentryWebhook/index.ts:29](https://github.com/benhorner-dev/portfolio/blob/8efe53e2ff3c6539be33b8aafd4defbb6c2cd8e1/apps/frontend/src/lib/sentryWebhook/index.ts#L29)

## Parameters

### request

`NextRequest`

### slackWebhookUrl?

`string`

## Returns

`Promise`\<`NextResponse`\<\{ `message`: `string`; `success`: `boolean`; \}\> \| `NextResponse`\<\{ `error`: `string`; `timestamp`: `string`; \}\>\>
