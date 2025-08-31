[frontend](../wiki/packages) / [flags](../wiki/flags) / identifyStatsig

# Variable: identifyStatsig()

> `const` **identifyStatsig**: (...`args`) => `Promise`\<\{ `userID`: `string`; \}\>

Defined in: [apps/frontend/src/flags.ts:86](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/flags.ts#L86)

Identifies a user for Statsig analytics.

## Parameters

### args

...\[\]

## Returns

`Promise`\<\{ `userID`: `string`; \}\>

A promise that resolves to an object containing the user's ID.

## Remarks

This function is deduplicated to ensure that multiple calls return the same user ID
for anonymous users. It can be modified to include more user-specific data as needed.

## Example

```ts
const userIdentification = await identifyStatsig();
console.log(userIdentification); // { userID: "anonymous-user" }
```
