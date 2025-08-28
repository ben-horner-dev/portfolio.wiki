[frontend](../wiki/packages) / [lib/sentryWebhook](../wiki/lib.sentryWebhook) / formatSlackMessage

# Function: formatSlackMessage()

> **formatSlackMessage**(`data`, `action?`): `object`

Defined in: [apps/frontend/src/lib/sentryWebhook/index.ts:217](https://github.com/benhorner-dev/portfolio/blob/af8f40dbe63b02082cb88421ea1239d046a1b24d/apps/frontend/src/lib/sentryWebhook/index.ts#L217)

## Parameters

### data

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

## Returns

`object`

### blocks?

> `optional` **blocks**: `object`[]

### icon\_emoji?

> `optional` **icon\_emoji**: `string`

### text?

> `optional` **text**: `string`

### username?

> `optional` **username**: `string`
