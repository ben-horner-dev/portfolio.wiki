[frontend](../wiki/packages) / [errors](../wiki/errors) / DomainError

# Class: DomainError

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:18](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/sentryWebhook/errors.ts#L18)

Represents a generic domain error.

## Remarks

The DomainError class is the base class for all domain-related errors.
It allows for the specification of an HTTP status code, which can be useful
for API responses.

## Extends

- `Error`

## Extended by

- [`ConfigurationError`](../wiki/errors.Class.ConfigurationError)
- [`AuthenticationError`](../wiki/errors.Class.AuthenticationError)
- [`SlackApiError`](../wiki/errors.Class.SlackApiError)

## Constructors

### Constructor

> **new DomainError**(`message`, `status?`): `DomainError`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:35](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/sentryWebhook/errors.ts#L35)

Creates an instance of DomainError.

#### Parameters

##### message

`string`

The error message that describes the error.

##### status?

`number` = `500`

The HTTP status code associated with the error. Defaults to 500.

#### Returns

`DomainError`

#### Throws

Throws an error if the message is empty.

#### Example

```ts
const error = new DomainError('An unexpected error occurred', 400);
console.error(error.message); // Output: An unexpected error occurred
console.error(error.status); // Output: 400
```

#### Overrides

`Error.constructor`

## Properties

### status

> **status**: `number`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:23](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/sentryWebhook/errors.ts#L23)

The HTTP status code associated with the error.
