[frontend](../wiki/packages) / [lib/sentryWebhook/errors](../wiki/lib.sentryWebhook.errors) / AuthenticationError

# Class: AuthenticationError

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:47](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/errors.ts#L47)

## Extends

- [`DomainError`](../wiki/lib.sentryWebhook.errors.Class.DomainError)

## Constructors

### Constructor

> **new AuthenticationError**(`message`): `AuthenticationError`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:60](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/errors.ts#L60)

#### Parameters

##### message

`string`

A descriptive message that explains the authentication error.

#### Returns

`AuthenticationError`

#### Remarks

The `AuthenticationError` class is a specific type of `DomainError` that indicates
an error related to user authentication. This can include issues such as invalid
credentials or unauthorized access attempts.

#### Example

```ts
const error = new AuthenticationError("Invalid username or password");
console.error(error.message); // "Invalid username or password"
```

#### Overrides

[`DomainError`](../wiki/lib.sentryWebhook.errors.Class.DomainError).[`constructor`](../wiki/lib.sentryWebhook.errors.Class.DomainError#constructor)

## Properties

### status

> **status**: `number`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:20](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/errors.ts#L20)

#### Inherited from

[`DomainError`](../wiki/lib.sentryWebhook.errors.Class.DomainError).[`status`](../wiki/lib.sentryWebhook.errors.Class.DomainError#status)
