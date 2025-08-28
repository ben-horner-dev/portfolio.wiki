[frontend](../wiki/packages) / [lib/sentryWebhook/errors](../wiki/lib.sentryWebhook.errors) / SlackApiError

# Class: SlackApiError

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:22](https://github.com/benhorner-dev/portfolio/blob/a3967d95a59abeea45a067c5fa145955ce77f856/apps/frontend/src/lib/sentryWebhook/errors.ts#L22)

## Extends

- [`DomainError`](../wiki/lib.sentryWebhook.errors.Class.DomainError)

## Constructors

### Constructor

> **new SlackApiError**(`message`, `status`): `SlackApiError`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:23](https://github.com/benhorner-dev/portfolio/blob/a3967d95a59abeea45a067c5fa145955ce77f856/apps/frontend/src/lib/sentryWebhook/errors.ts#L23)

#### Parameters

##### message

`string`

##### status

`number` = `502`

#### Returns

`SlackApiError`

#### Overrides

[`DomainError`](../wiki/lib.sentryWebhook.errors.Class.DomainError).[`constructor`](../wiki/lib.sentryWebhook.errors.Class.DomainError#constructor)

## Properties

### status

> **status**: `number`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:2](https://github.com/benhorner-dev/portfolio/blob/a3967d95a59abeea45a067c5fa145955ce77f856/apps/frontend/src/lib/sentryWebhook/errors.ts#L2)

#### Inherited from

[`DomainError`](../wiki/lib.sentryWebhook.errors.Class.DomainError).[`status`](../wiki/lib.sentryWebhook.errors.Class.DomainError#status)
