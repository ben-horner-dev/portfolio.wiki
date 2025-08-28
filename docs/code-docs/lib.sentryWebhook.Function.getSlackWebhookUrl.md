[frontend](../wiki/packages) / [lib/sentryWebhook](../wiki/lib.sentryWebhook) / getSlackWebhookUrl

# Function: getSlackWebhookUrl()

> **getSlackWebhookUrl**(): `undefined` \| `string`

Defined in: [apps/frontend/src/lib/sentryWebhook/index.ts:425](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/index.ts#L425)

Retrieves the appropriate Slack webhook URL based on the current environment.

## Returns

`undefined` \| `string`

The Slack webhook URL for production or preview environments, or undefined for others.

## Example

```ts
const webhookUrl = getSlackWebhookUrl();
```
