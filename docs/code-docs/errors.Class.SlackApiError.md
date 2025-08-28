[frontend](../wiki/packages) / [errors](../wiki/errors) / SlackApiError

# Class: SlackApiError

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:101](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/sentryWebhook/errors.ts#L101)

Represents an error related to the Slack API.

## Remarks

The SlackApiError class is used to indicate issues when interacting with the
Slack API. It defaults to a status code of 502, which typically indicates a
bad gateway or an issue with the upstream server.

## Extends

- [`DomainError`](../wiki/errors.Class.DomainError)

## Constructors

### Constructor

> **new SlackApiError**(`message`, `status?`): `SlackApiError`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:112](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/sentryWebhook/errors.ts#L112)

Creates an instance of SlackApiError.

#### Parameters

##### message

`string`

The error message that describes the Slack API issue.

##### status?

`number` = `502`

The HTTP status code associated with the error. Defaults to 502.

#### Returns

`SlackApiError`

#### Throws

Throws an error if the message is empty.

#### Example

```ts
const error = new SlackApiError('Failed to connect to Slack API', 503);
console.error(error.message); // Output: Failed to connect to Slack API
console.error(error.status); // Output: 503
```

#### Overrides

[`DomainError`](../wiki/errors.Class.DomainError).[`constructor`](../wiki/errors.Class.DomainError#constructor)

## Properties

### status

> **status**: `number`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:23](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/sentryWebhook/errors.ts#L23)

The HTTP status code associated with the error.

#### Inherited from

[`DomainError`](../wiki/errors.Class.DomainError).[`status`](../wiki/errors.Class.DomainError#status)
