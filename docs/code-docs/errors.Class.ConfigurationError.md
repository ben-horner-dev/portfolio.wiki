[frontend](../wiki/packages) / [errors](../wiki/errors) / ConfigurationError

# Class: ConfigurationError

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:52](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/sentryWebhook/errors.ts#L52)

Represents a configuration error.

## Remarks

The ConfigurationError class is used to indicate issues related to application
configuration. It defaults to a status code of 500.

## Extends

- [`DomainError`](../wiki/errors.Class.DomainError)

## Constructors

### Constructor

> **new ConfigurationError**(`message`): `ConfigurationError`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:61](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/sentryWebhook/errors.ts#L61)

Creates an instance of ConfigurationError.

#### Parameters

##### message

`string`

The error message that describes the configuration issue.

#### Returns

`ConfigurationError`

#### Throws

Throws an error if the message is empty.

#### Example

```ts
const error = new ConfigurationError('Invalid configuration value');
console.error(error.message); // Output: Invalid configuration value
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
