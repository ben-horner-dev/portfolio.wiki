[frontend](../wiki/packages) / [lib/sentryWebhook/errors](../wiki/lib.sentryWebhook.errors) / ConfigurationError

# Class: ConfigurationError

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:29](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/errors.ts#L29)

## Extends

- [`DomainError`](../wiki/lib.sentryWebhook.errors.Class.DomainError)

## Constructors

### Constructor

> **new ConfigurationError**(`message`): `ConfigurationError`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:42](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/errors.ts#L42)

#### Parameters

##### message

`string`

A descriptive message that explains the configuration error.

#### Returns

`ConfigurationError`

#### Remarks

The `ConfigurationError` class is a specific type of `DomainError` that indicates
an error related to application configuration. This can include issues such as
missing or invalid configuration values.

#### Example

```ts
const error = new ConfigurationError("Missing database configuration");
console.error(error.message); // "Missing database configuration"
```

#### Overrides

[`DomainError`](../wiki/lib.sentryWebhook.errors.Class.DomainError).[`constructor`](../wiki/lib.sentryWebhook.errors.Class.DomainError#constructor)

## Properties

### status

> **status**: `number`

Defined in: [apps/frontend/src/lib/sentryWebhook/errors.ts:20](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/errors.ts#L20)

#### Inherited from

[`DomainError`](../wiki/lib.sentryWebhook.errors.Class.DomainError).[`status`](../wiki/lib.sentryWebhook.errors.Class.DomainError#status)
