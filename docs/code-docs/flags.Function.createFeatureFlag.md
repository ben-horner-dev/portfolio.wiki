[frontend](../wiki/packages) / [flags](../wiki/flags) / createFeatureFlag

# Function: createFeatureFlag()

> **createFeatureFlag**(`key`): `Flag`\<`boolean`, `StatsigUser`\>

Defined in: [apps/frontend/src/flags.ts:106](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/flags.ts#L106)

Creates a feature flag using Statsig.

## Parameters

### key

[`FeatureFlag`](../wiki/constants.Enumeration.FeatureFlag)

The key for the feature flag to be created.

## Returns

`Flag`\<`boolean`, `StatsigUser`\>

A flag object that can be used to check the feature's status.

## Remarks

This function utilizes the Statsig adapter to create a feature flag that logs exposure
for analytics purposes. The flag will return a boolean indicating whether the feature is enabled.

## Throws

Throws an error if the provided key is invalid or undefined.

## Example

```ts
const myFeatureFlag = createFeatureFlag("my-feature");
const isMyFeatureEnabled = myFeatureFlag();
console.log(isMyFeatureEnabled); // true or false based on feature flag status
```
