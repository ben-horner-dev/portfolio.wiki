[frontend](../wiki/packages) / [lib/sentryWebhook](../wiki/lib.sentryWebhook) / sendSlackMessage

# Function: sendSlackMessage()

> **sendSlackMessage**(`webhookUrl`, `message`, `deps?`): `Promise`\<`void`\>

Defined in: [apps/frontend/src/lib/sentryWebhook/index.ts:402](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/index.ts#L402)

Sends a formatted Slack message to the specified webhook URL.

## Parameters

### webhookUrl

`string`

The URL of the Slack webhook to send the message to.

### message

The SlackMessage object to be sent.

#### blocks?

`object`[] = `...`

#### icon_emoji?

`string` = `...`

#### text?

`string` = `...`

#### username?

`string` = `...`

### deps?

Optional dependencies for testing, such as a custom fetch function.

#### fetchFn?

\{(`input`, `init?`): `Promise`\<`Response`\>; (`input`, `init?`): `Promise`\<`Response`\>; \}

## Returns

`Promise`\<`void`\>

A promise that resolves when the message has been sent.

## Throws

SlackApiError if the Slack API responds with an error.

## Example

```ts
await sendSlackMessage(slackWebhookUrl, slackMessage);
```
