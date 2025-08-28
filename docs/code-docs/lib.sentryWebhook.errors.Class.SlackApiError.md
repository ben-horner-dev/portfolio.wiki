[frontend](../wiki/packages) / [lib/sentryWebhook/errors](../wiki/lib.sentryWebhook.errors) / SlackApiError

# Class: SlackApiError

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:65](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/errors.ts#L65)

## Extends

- [`DomainError`](../wiki/lib.sentryWebhook.errors.Class.DomainError)

## Constructors

### Constructor

> **new SlackApiError**(`message`, `status`): `SlackApiError`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:80](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/errors.ts#L80)

#### Parameters

##### message

`string`

A descriptive message that explains the Slack API error.

##### status

`number` = `502`

An optional HTTP status code associated with the error. Defaults to 502.

#### Returns

`SlackApiError`

#### Remarks

The `SlackApiError` class is a specific type of `DomainError` that indicates
an error that occurs when interacting with the Slack API. This can include
issues such as network errors or API response errors.

#### Example

```ts
const error = new SlackApiError("Failed to send message to Slack", 503);
console.error(error.message); // "Failed to send message to Slack"
console.error(error.status);   // 503
```

#### Overrides

[`DomainError`](../wiki/lib.sentryWebhook.errors.Class.DomainError).[`constructor`](../wiki/lib.sentryWebhook.errors.Class.DomainError#constructor)

## Properties

### status

> **status**: `number`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:20](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/errors.ts#L20)

#### Inherited from

[`DomainError`](../wiki/lib.sentryWebhook.errors.Class.DomainError).[`status`](../wiki/lib.sentryWebhook.errors.Class.DomainError#status)
