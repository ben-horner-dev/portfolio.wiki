[frontend](../wiki/packages) / [lib/sentryWebhook](../wiki/lib.sentryWebhook) / extractSentryData

# Function: extractSentryData()

> **extractSentryData**(`webhookData`, `resource`): `null` \| \{ `culprit?`: `string`; `event`: \{ `environment?`: `string`; `event_id`: `string`; `tags?`: `Record`\<`string`, `string`\>; `timestamp`: `string`; `user?`: \{ `email?`: `string`; `id?`: `string`; \}; \}; `id`: `string`; `level`: [`LogLevel`](../wiki/lib.logger.logger.Enumeration.LogLevel); `message`: `string`; `project`: `string`; `url?`: `string`; \}

Defined in: [apps/frontend/src/lib/sentryWebhook/index.ts:197](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/index.ts#L197)

Extracts relevant Sentry alert data from the webhook payload based on the resource type.

## Parameters

### webhookData

The parsed SentryWebhookPayload object.

#### action

`string` = `...`

#### data

\{ `error?`: \{ `culprit?`: `string`; `firstSeen?`: `string`; `id`: `string`; `lastSeen?`: `string`; `level?`: [`INFO`](../wiki/lib.logger.logger.Enumeration.LogLevel#info) \| [`ERROR`](../wiki/lib.logger.logger.Enumeration.LogLevel#error) \| [`WARNING`](../wiki/lib.logger.logger.Enumeration.LogLevel#warning) \| [`DEBUG`](../wiki/lib.logger.logger.Enumeration.LogLevel#debug) \| [`FATAL`](../wiki/lib.logger.logger.Enumeration.LogLevel#fatal); `message?`: `string`; `permalink?`: `string`; `project?`: `string` \| \{ `name`: `string`; \}; `tags?`: `Record`\<`string`, `string`\>; `title?`: `string`; `web_url?`: `string`; \}; `event?`: \{ `culprit?`: `string`; `datetime`: `string`; `event_id`: `string`; `issue_id?`: `string`; `issue_url?`: `string`; `level`: [`LogLevel`](../wiki/lib.logger.logger.Enumeration.LogLevel); `message`: `string`; `project`: `number`; `tags?`: \[`string`, `string`\][]; `title?`: `string`; `url?`: `string`; `user?`: \{ `email?`: `string`; `id`: `string`; `ip_address?`: `string`; \}; `web_url?`: `string`; \}; `issue?`: \{ `culprit?`: `string`; `firstSeen?`: `string`; `id`: `string`; `lastSeen?`: `string`; `level?`: [`INFO`](../wiki/lib.logger.logger.Enumeration.LogLevel#info) \| [`ERROR`](../wiki/lib.logger.logger.Enumeration.LogLevel#error) \| [`WARNING`](../wiki/lib.logger.logger.Enumeration.LogLevel#warning) \| [`DEBUG`](../wiki/lib.logger.logger.Enumeration.LogLevel#debug) \| [`FATAL`](../wiki/lib.logger.logger.Enumeration.LogLevel#fatal); `message?`: `string`; `permalink?`: `string`; `project?`: `string` \| \{ `name`: `string`; \}; `tags?`: `Record`\<`string`, `string`\>; `title?`: `string`; `web_url?`: `string`; \}; `triggered_rule?`: `string`; \} = `...`

#### data.error?

\{ `culprit?`: `string`; `firstSeen?`: `string`; `id`: `string`; `lastSeen?`: `string`; `level?`: [`INFO`](../wiki/lib.logger.logger.Enumeration.LogLevel#info) \| [`ERROR`](../wiki/lib.logger.logger.Enumeration.LogLevel#error) \| [`WARNING`](../wiki/lib.logger.logger.Enumeration.LogLevel#warning) \| [`DEBUG`](../wiki/lib.logger.logger.Enumeration.LogLevel#debug) \| [`FATAL`](../wiki/lib.logger.logger.Enumeration.LogLevel#fatal); `message?`: `string`; `permalink?`: `string`; `project?`: `string` \| \{ `name`: `string`; \}; `tags?`: `Record`\<`string`, `string`\>; `title?`: `string`; `web_url?`: `string`; \} = `...`

#### data.error.culprit?

`string` = `...`

#### data.error.firstSeen?

`string` = `...`

#### data.error.id

`string` = `...`

#### data.error.lastSeen?

`string` = `...`

#### data.error.level?

[`INFO`](../wiki/lib.logger.logger.Enumeration.LogLevel#info) \| [`ERROR`](../wiki/lib.logger.logger.Enumeration.LogLevel#error) \| [`WARNING`](../wiki/lib.logger.logger.Enumeration.LogLevel#warning) \| [`DEBUG`](../wiki/lib.logger.logger.Enumeration.LogLevel#debug) \| [`FATAL`](../wiki/lib.logger.logger.Enumeration.LogLevel#fatal) = `...`

#### data.error.message?

`string` = `...`

#### data.error.permalink?

`string` = `...`

#### data.error.project?

`string` \| \{ `name`: `string`; \} = `...`

#### data.error.tags?

`Record`\<`string`, `string`\> = `...`

#### data.error.title?

`string` = `...`

#### data.error.web_url?

`string` = `...`

#### data.event?

\{ `culprit?`: `string`; `datetime`: `string`; `event_id`: `string`; `issue_id?`: `string`; `issue_url?`: `string`; `level`: [`LogLevel`](../wiki/lib.logger.logger.Enumeration.LogLevel); `message`: `string`; `project`: `number`; `tags?`: \[`string`, `string`\][]; `title?`: `string`; `url?`: `string`; `user?`: \{ `email?`: `string`; `id`: `string`; `ip_address?`: `string`; \}; `web_url?`: `string`; \} = `...`

#### data.event.culprit?

`string` = `...`

#### data.event.datetime

`string` = `...`

#### data.event.event_id

`string` = `...`

#### data.event.issue_id?

`string` = `...`

#### data.event.issue_url?

`string` = `...`

#### data.event.level

[`LogLevel`](../wiki/lib.logger.logger.Enumeration.LogLevel) = `...`

#### data.event.message

`string` = `...`

#### data.event.project

`number` = `...`

#### data.event.tags?

\[`string`, `string`\][] = `...`

#### data.event.title?

`string` = `...`

#### data.event.url?

`string` = `...`

#### data.event.user?

\{ `email?`: `string`; `id`: `string`; `ip_address?`: `string`; \} = `...`

#### data.event.user.email?

`string` = `...`

#### data.event.user.id

`string` = `...`

#### data.event.user.ip_address?

`string` = `...`

#### data.event.web_url?

`string` = `...`

#### data.issue?

\{ `culprit?`: `string`; `firstSeen?`: `string`; `id`: `string`; `lastSeen?`: `string`; `level?`: [`INFO`](../wiki/lib.logger.logger.Enumeration.LogLevel#info) \| [`ERROR`](../wiki/lib.logger.logger.Enumeration.LogLevel#error) \| [`WARNING`](../wiki/lib.logger.logger.Enumeration.LogLevel#warning) \| [`DEBUG`](../wiki/lib.logger.logger.Enumeration.LogLevel#debug) \| [`FATAL`](../wiki/lib.logger.logger.Enumeration.LogLevel#fatal); `message?`: `string`; `permalink?`: `string`; `project?`: `string` \| \{ `name`: `string`; \}; `tags?`: `Record`\<`string`, `string`\>; `title?`: `string`; `web_url?`: `string`; \} = `...`

#### data.issue.culprit?

`string` = `...`

#### data.issue.firstSeen?

`string` = `...`

#### data.issue.id

`string` = `...`

#### data.issue.lastSeen?

`string` = `...`

#### data.issue.level?

[`INFO`](../wiki/lib.logger.logger.Enumeration.LogLevel#info) \| [`ERROR`](../wiki/lib.logger.logger.Enumeration.LogLevel#error) \| [`WARNING`](../wiki/lib.logger.logger.Enumeration.LogLevel#warning) \| [`DEBUG`](../wiki/lib.logger.logger.Enumeration.LogLevel#debug) \| [`FATAL`](../wiki/lib.logger.logger.Enumeration.LogLevel#fatal) = `...`

#### data.issue.message?

`string` = `...`

#### data.issue.permalink?

`string` = `...`

#### data.issue.project?

`string` \| \{ `name`: `string`; \} = `...`

#### data.issue.tags?

`Record`\<`string`, `string`\> = `...`

#### data.issue.title?

`string` = `...`

#### data.issue.web_url?

`string` = `...`

#### data.triggered_rule?

`string` = `...`

### resource

The type of resource (e.g., "event_alert", "issue", "error").

`null` | `string`

## Returns

`null` \| \{ `culprit?`: `string`; `event`: \{ `environment?`: `string`; `event_id`: `string`; `tags?`: `Record`\<`string`, `string`\>; `timestamp`: `string`; `user?`: \{ `email?`: `string`; `id?`: `string`; \}; \}; `id`: `string`; `level`: [`LogLevel`](../wiki/lib.logger.logger.Enumeration.LogLevel); `message`: `string`; `project`: `string`; `url?`: `string`; \}

A SentryAlert object if actionable data is found; otherwise, null.

## Example

```ts
const alertData = extractSentryData(webhookPayload, resource);
```
