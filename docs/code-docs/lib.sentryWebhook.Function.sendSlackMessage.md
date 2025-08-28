[frontend](../wiki/packages) / [lib/sentryWebhook](../wiki/lib.sentryWebhook) / sendSlackMessage

# Function: sendSlackMessage()

> **sendSlackMessage**(`webhookUrl`, `message`, `deps?`): `Promise`\<`void`\>

Defined in: [apps/frontend/src/lib/sentryWebhook/index.ts:321](https://github.com/benhorner-dev/portfolio/blob/b36122b529094f4aeb10592c7df5ce83d5ce1b44/apps/frontend/src/lib/sentryWebhook/index.ts#L321)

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
