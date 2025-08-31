[frontend](../wiki/packages) / [FeatureFlagWebhookErrors](../wiki/FeatureFlagWebhookErrors) / FeatureFlagWebhookValidationError

# Class: FeatureFlagWebhookValidationError

Defined in: [apps/frontend/src/lib/featureFlagWebhook/errors.ts:59](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/lib/featureFlagWebhook/errors.ts#L59)

Represents a validation error that occurs during feature flag webhook operations.
This error is thrown when the data received from the webhook does not meet
the expected validation criteria.

## Remarks

This class extends the `FeatureFlagWebhookError` class to provide a specific
error type for validation-related issues. It allows developers to catch
and handle validation errors separately from other types of errors.

## Example

```ts
throw new FeatureFlagWebhookValidationError("The payload is missing required fields.");
```

## Extends

- `FeatureFlagWebhookError`

## Constructors

### Constructor

> **new FeatureFlagWebhookValidationError**(`message`): `FeatureFlagWebhookValidationError`

Defined in: [apps/frontend/src/lib/featureFlagWebhook/errors.ts:25](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/lib/featureFlagWebhook/errors.ts#L25)

#### Parameters

##### message

`string`

#### Returns

`FeatureFlagWebhookValidationError`

#### Inherited from

`FeatureFlagWebhookError.constructor`
