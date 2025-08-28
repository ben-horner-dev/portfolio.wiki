[frontend](../wiki/packages) / [lib/sentryWebhook/errors](../wiki/lib.sentryWebhook.errors) / DomainError

# Class: DomainError

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:1](https://github.com/benhorner-dev/portfolio/blob/f534aaf1f73a04187e6ae751824f0529f9a5b5bb/apps/frontend/src/lib/sentryWebhook/errors.ts#L1)

## Extends

- `Error`

## Extended by

- [`ConfigurationError`](../wiki/lib.sentryWebhook.errors.Class.ConfigurationError)
- [`AuthenticationError`](../wiki/lib.sentryWebhook.errors.Class.AuthenticationError)
- [`SlackApiError`](../wiki/lib.sentryWebhook.errors.Class.SlackApiError)

## Constructors

### Constructor

> **new DomainError**(`message`, `status`): `DomainError`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:3](https://github.com/benhorner-dev/portfolio/blob/f534aaf1f73a04187e6ae751824f0529f9a5b5bb/apps/frontend/src/lib/sentryWebhook/errors.ts#L3)

#### Parameters

##### message

`string`

##### status

`number` = `500`

#### Returns

`DomainError`

#### Overrides

`Error.constructor`

## Properties

### status

> **status**: `number`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:2](https://github.com/benhorner-dev/portfolio/blob/f534aaf1f73a04187e6ae751824f0529f9a5b5bb/apps/frontend/src/lib/sentryWebhook/errors.ts#L2)
