[frontend](../wiki/packages) / [flags](../wiki/flags) / identify

# Function: identify()

> **identify**(): `object`

Defined in: [apps/frontend/src/flags.ts:22](https://github.com/benhorner-dev/portfolio/blob/ba76e48a87c32bb87746d3835369953cd7a2ff39/apps/frontend/src/flags.ts#L22)

Identifies a user for feature flag evaluation.

This function returns an object containing a distinct ID and properties for the user.
The default implementation identifies the user as an "anonymous-user" with no additional properties.

## Returns

`object`

An object containing the user's distinct ID and properties.

### distinctId

> **distinctId**: `string` = `"anonymous-user"`

### properties

> **properties**: `object` = `{}`

## Example

```ts
const userIdentification = identify();
console.log(userIdentification); // { distinctId: "anonymous-user", properties: {} }
```
