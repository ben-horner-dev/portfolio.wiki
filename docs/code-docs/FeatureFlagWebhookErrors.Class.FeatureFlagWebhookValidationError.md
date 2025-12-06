[frontend](../wiki/packages) / [FeatureFlagWebhookErrors](../wiki/FeatureFlagWebhookErrors) / FeatureFlagWebhookValidationError

# Class: FeatureFlagWebhookValidationError

Defined in: [apps/frontend/src/lib/featureFlagWebhook/errors.ts:58](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/lib/featureFlagWebhook/errors.ts#L58)

Represents a validation error that occurs during feature flag webhook processing.

## Remarks

This error class is used to indicate that there was a problem with the validation of
the data received from the webhook, such as missing required fields or invalid data formats.
It allows developers to handle validation-specific errors separately from other types of errors.

## Example

```ts
const validationError = new FeatureFlagWebhookValidationError("Invalid data format.");
console.error(validationError.name); // "FeatureFlagWebhookError"
console.error(validationError.message); // "Invalid data format."
```

## Extends

- `FeatureFlagWebhookError`

## Constructors

### Constructor

> **new FeatureFlagWebhookValidationError**(`message`): `FeatureFlagWebhookValidationError`

Defined in: [apps/frontend/src/lib/featureFlagWebhook/errors.ts:26](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/lib/featureFlagWebhook/errors.ts#L26)

Creates an instance of FeatureFlagWebhookError.

#### Parameters

##### message

`string`

A descriptive message providing details about the error.

#### Returns

`FeatureFlagWebhookValidationError`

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
