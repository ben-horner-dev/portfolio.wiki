[frontend](../wiki/packages) / [errors](../wiki/errors) / AuthenticationError

# Class: AuthenticationError

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:76](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/sentryWebhook/errors.ts#L76)

Represents an authentication error.

## Remarks

The AuthenticationError class is used to indicate authentication failures,
such as invalid credentials. It defaults to a status code of 401.

## Extends

- [`DomainError`](../wiki/errors.Class.DomainError)

## Constructors

### Constructor

> **new AuthenticationError**(`message`): `AuthenticationError`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:85](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/sentryWebhook/errors.ts#L85)

Creates an instance of AuthenticationError.

#### Parameters

##### message

`string`

The error message that describes the authentication issue.

#### Returns

`AuthenticationError`

#### Throws

Throws an error if the message is empty.

#### Example

```ts
const error = new AuthenticationError('Invalid username or password');
console.error(error.message); // Output: Invalid username or password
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
