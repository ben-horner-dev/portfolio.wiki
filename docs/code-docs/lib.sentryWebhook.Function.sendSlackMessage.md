[frontend](../wiki/packages) / [lib/sentryWebhook](../wiki/lib.sentryWebhook) / sendSlackMessage

# Function: sendSlackMessage()

> **sendSlackMessage**(`webhookUrl`, `message`, `deps?`): `Promise`\<`void`\>

Defined in: [apps/frontend/src/lib/sentryWebhook/index.ts:321](https://github.com/benhorner-dev/portfolio/blob/a3967d95a59abeea45a067c5fa145955ce77f856/apps/frontend/src/lib/sentryWebhook/index.ts#L321)

## Parameters

### webhookUrl

`string`

### message

#### blocks?

`object`[] = `...`

#### icon_emoji?

`string` = `...`

#### text?

`string` = `...`

#### username?

`string` = `...`

### deps?

#### fetchFn?

\{(`input`, `init?`): `Promise`\<`Response`\>; (`input`, `init?`): `Promise`\<`Response`\>; \}

## Returns

`Promise`\<`void`\>
