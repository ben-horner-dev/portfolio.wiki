[frontend](../wiki/packages) / [lib/sentryWebhook](../wiki/lib.sentryWebhook) / formatSlackMessage

# Function: formatSlackMessage()

> **formatSlackMessage**(`data`, `action?`): `object`

Defined in: [apps/frontend/src/lib/sentryWebhook/index.ts:279](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/index.ts#L279)

Formats a Sentry alert into a Slack message structure.

## Parameters

### data

The SentryAlert object containing alert details.

#### culprit?

`string` = `...`

#### event

\{ `environment?`: `string`; `event_id`: `string`; `tags?`: `Record`\<`string`, `string`\>; `timestamp`: `string`; `user?`: \{ `email?`: `string`; `id?`: `string`; \}; \} = `...`

#### event.environment?

`string` = `...`

#### event.event_id

`string` = `...`

#### event.tags?

`Record`\<`string`, `string`\> = `...`

#### event.timestamp

`string` = `...`

#### event.user?

\{ `email?`: `string`; `id?`: `string`; \} = `...`

#### event.user.email?

`string` = `...`

#### event.user.id?

`string` = `...`

#### id

`string` = `...`

#### level

[`LogLevel`](../wiki/lib.logger.logger.Enumeration.LogLevel) = `...`

#### message

`string` = `...`

#### project

`string` = `...`

#### url?

`string` = `...`

### action?

`string`

An optional action string that describes the context of the alert.

## Returns

`object`

A SlackMessage object formatted for Slack's message API.

### blocks?

> `optional` **blocks**: `object`[]

### icon\_emoji?

> `optional` **icon\_emoji**: `string`

### text?

> `optional` **text**: `string`

### username?

> `optional` **username**: `string`

## Example

```ts
const slackMessage = formatSlackMessage(alertData, "resolved");
```
