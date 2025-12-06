[frontend](../wiki/packages) / [FeatureFlagWebhookErrors](../wiki/FeatureFlagWebhookErrors) / FeatureFlagWebhookAuthenticationError

# Class: FeatureFlagWebhookAuthenticationError

Defined in: [apps/frontend/src/lib/featureFlagWebhook/errors.ts:44](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/lib/featureFlagWebhook/errors.ts#L44)

Represents an authentication error that occurs during feature flag webhook processing.

## Remarks

This error class is used to indicate that there was a problem with authentication,
such as invalid credentials or missing authorization tokens.
It allows developers to handle authentication-specific errors separately from other types of errors.

## Example

```ts
const authError = new FeatureFlagWebhookAuthenticationError("Authentication failed.");
console.error(authError.name); // "FeatureFlagWebhookError"
console.error(authError.message); // "Authentication failed."
```

## Extends

- `FeatureFlagWebhookError`

## Constructors

### Constructor

> **new FeatureFlagWebhookAuthenticationError**(`message`): `FeatureFlagWebhookAuthenticationError`

Defined in: [apps/frontend/src/lib/featureFlagWebhook/errors.ts:26](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/lib/featureFlagWebhook/errors.ts#L26)

Creates an instance of FeatureFlagWebhookError.

#### Parameters

##### message

`string`

A descriptive message providing details about the error.

#### Returns

`FeatureFlagWebhookAuthenticationError`

#### Throws

Throws an error if the message is not a string.

#### Example

```ts
const error = new FeatureFlagWebhookError("An error occurred while processing the webhook.");
console.error(error.name); // "FeatureFlagWebhookError"
console.error(error.message); // "An error occurred while processing the webhook."
```

#### Inherited from

`FeatureFlagWebhookError.constructor`
