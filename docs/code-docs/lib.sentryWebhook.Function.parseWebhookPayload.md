[frontend](../wiki/packages) / [lib/sentryWebhook](../wiki/lib.sentryWebhook) / parseWebhookPayload

# Function: parseWebhookPayload()

> **parseWebhookPayload**(`rawBody`): `object`

Defined in: [apps/frontend/src/lib/sentryWebhook/index.ts:183](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/index.ts#L183)

Parses the raw webhook payload and validates it against the defined schema.

## Parameters

### rawBody

`string`

The raw body of the webhook request as a string.

## Returns

`object`

The parsed and validated SentryWebhookPayload object.

### action

> **action**: `string`

### data

> **data**: `object`

#### data.error?

> `optional` **error**: `object`

#### data.error.culprit?

> `optional` **culprit**: `string`

#### data.error.firstSeen?

> `optional` **firstSeen**: `string`

#### data.error.id

> **id**: `string`

#### data.error.lastSeen?

> `optional` **lastSeen**: `string`

#### data.error.level?

> `optional` **level**: [`INFO`](../wiki/lib.logger.logger.Enumeration.LogLevel#info) \| [`ERROR`](../wiki/lib.logger.logger.Enumeration.LogLevel#error) \| [`WARNING`](../wiki/lib.logger.logger.Enumeration.LogLevel#warning) \| [`DEBUG`](../wiki/lib.logger.logger.Enumeration.LogLevel#debug) \| [`FATAL`](../wiki/lib.logger.logger.Enumeration.LogLevel#fatal)

#### data.error.message?

> `optional` **message**: `string`

#### data.error.permalink?

> `optional` **permalink**: `string`

#### data.error.project?

> `optional` **project**: `string` \| \{ `name`: `string`; \}

#### data.error.tags?

> `optional` **tags**: `Record`\<`string`, `string`\>

#### data.error.title?

> `optional` **title**: `string`

#### data.error.web\_url?

> `optional` **web\_url**: `string`

#### data.event?

> `optional` **event**: `object`

#### data.event.culprit?

> `optional` **culprit**: `string`

#### data.event.datetime

> **datetime**: `string`

#### data.event.event\_id

> **event\_id**: `string`

#### data.event.issue\_id?

> `optional` **issue\_id**: `string`

#### data.event.issue\_url?

> `optional` **issue\_url**: `string`

#### data.event.level

> **level**: [`LogLevel`](../wiki/lib.logger.logger.Enumeration.LogLevel)

#### data.event.message

> **message**: `string`

#### data.event.project

> **project**: `number`

#### data.event.tags?

> `optional` **tags**: \[`string`, `string`\][]

#### data.event.title?

> `optional` **title**: `string`

#### data.event.url?

> `optional` **url**: `string`

#### data.event.user?

> `optional` **user**: `object`

#### data.event.user.email?

> `optional` **email**: `string`

#### data.event.user.id

> **id**: `string`

#### data.event.user.ip\_address?

> `optional` **ip\_address**: `string`

#### data.event.web\_url?

> `optional` **web\_url**: `string`

#### data.issue?

> `optional` **issue**: `object`

#### data.issue.culprit?

> `optional` **culprit**: `string`

#### data.issue.firstSeen?

> `optional` **firstSeen**: `string`

#### data.issue.id

> **id**: `string`

#### data.issue.lastSeen?

> `optional` **lastSeen**: `string`

#### data.issue.level?

> `optional` **level**: [`INFO`](../wiki/lib.logger.logger.Enumeration.LogLevel#info) \| [`ERROR`](../wiki/lib.logger.logger.Enumeration.LogLevel#error) \| [`WARNING`](../wiki/lib.logger.logger.Enumeration.LogLevel#warning) \| [`DEBUG`](../wiki/lib.logger.logger.Enumeration.LogLevel#debug) \| [`FATAL`](../wiki/lib.logger.logger.Enumeration.LogLevel#fatal)

#### data.issue.message?

> `optional` **message**: `string`

#### data.issue.permalink?

> `optional` **permalink**: `string`

#### data.issue.project?

> `optional` **project**: `string` \| \{ `name`: `string`; \}

#### data.issue.tags?

> `optional` **tags**: `Record`\<`string`, `string`\>

#### data.issue.title?

> `optional` **title**: `string`

#### data.issue.web\_url?

> `optional` **web\_url**: `string`

#### data.triggered\_rule?

> `optional` **triggered\_rule**: `string`

## Throws

z.ZodError if the payload does not conform to the expected schema.

## Example

```ts
const webhookPayload = parseWebhookPayload(rawBody);
```
