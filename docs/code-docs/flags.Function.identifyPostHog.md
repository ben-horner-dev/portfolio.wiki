[frontend](../wiki/packages) / [flags](../wiki/flags) / identifyPostHog

# Function: identifyPostHog()

> **identifyPostHog**(): `object`

Defined in: [apps/frontend/src/flags.ts:27](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/flags.ts#L27)

Identifies a user for PostHog analytics.

## Returns

`object`

An object containing the user's distinct ID and properties.

### distinctId

> **distinctId**: `string` = `"anonymous-user"`

### properties

> **properties**: `object` = `{}`

## Remarks

This function returns a default identification for anonymous users. It can be extended to include
more user properties if needed.

## Example

```ts
const userIdentification = identifyPostHog();
console.log(userIdentification); // { distinctId: "anonymous-user", properties: {} }
```
