[frontend](../wiki/packages) / [FeatureFlagWebhookErrors](../wiki/FeatureFlagWebhookErrors) / FeatureFlagWebhookAuthenticationError

# Class: FeatureFlagWebhookAuthenticationError

Defined in: [apps/frontend/src/lib/featureFlagWebhook/errors.ts:44](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/lib/featureFlagWebhook/errors.ts#L44)

Represents an authentication error that occurs during feature flag webhook operations.
This error is thrown when there are issues related to authentication, such as
invalid credentials or unauthorized access.

## Remarks

This class extends the `FeatureFlagWebhookError` class to provide a specific
error type for authentication-related issues. It allows developers to catch
and handle authentication errors separately from other types of errors.

## Example

```ts
throw new FeatureFlagWebhookAuthenticationError("Invalid API key provided.");
```

## Extends

- `FeatureFlagWebhookError`

## Constructors

### Constructor

> **new FeatureFlagWebhookAuthenticationError**(`message`): `FeatureFlagWebhookAuthenticationError`

Defined in: [apps/frontend/src/lib/featureFlagWebhook/errors.ts:25](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/lib/featureFlagWebhook/errors.ts#L25)

#### Parameters

##### message

`string`

#### Returns

`FeatureFlagWebhookAuthenticationError`

#### Inherited from

`FeatureFlagWebhookError.constructor`
