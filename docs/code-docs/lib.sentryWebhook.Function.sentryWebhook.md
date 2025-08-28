[frontend](../wiki/packages) / [lib/sentryWebhook](../wiki/lib.sentryWebhook) / sentryWebhook

# Function: sentryWebhook()

> **sentryWebhook**(`request`, `slackWebhookUrl?`): `Promise`\<`NextResponse`\<\{ `message`: `string`; `success`: `boolean`; \}\> \| `NextResponse`\<\{ `error`: `string`; `timestamp`: `string`; \}\>\>

Defined in: [apps/frontend/src/lib/sentryWebhook/index.ts:29](https://github.com/benhorner-dev/portfolio/blob/cd20b4d606c18f29feb7cd86063cd20cc62ea1ac/apps/frontend/src/lib/sentryWebhook/index.ts#L29)

## Parameters

### request

`NextRequest`

### slackWebhookUrl?

`string`

## Returns

`Promise`\<`NextResponse`\<\{ `message`: `string`; `success`: `boolean`; \}\> \| `NextResponse`\<\{ `error`: `string`; `timestamp`: `string`; \}\>\>
