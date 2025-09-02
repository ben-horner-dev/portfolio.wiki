[frontend](../wiki/packages) / [lib/identity/statsig](../wiki/lib.identity.statsig) / identifyStatsig

# Function: identifyStatsig()

> **identifyStatsig**(`userIdGetter`): (...`args`) => `Promise`\<`undefined` \| \{ `userID`: `string`; \}\>

Defined in: [apps/frontend/src/lib/identity/statsig.ts:43](https://github.com/benhorner-dev/portfolio/blob/b70adbd0d7fa7fcbd274964f287a4827077e5e47/apps/frontend/src/lib/identity/statsig.ts#L43)

Identifies a user for Statsig by retrieving their user ID asynchronously.
This function uses a deduplication mechanism to ensure that multiple calls
to identify the same user do not result in redundant processing.

## Parameters

### userIdGetter

() => `Promise`\<`undefined` \| `string`\>

A function that returns a Promise resolving to the user's ID or undefined.

## Returns

A deduplicated function that, when called, returns a Promise resolving to an object containing the user ID,
         or undefined if no user ID is available.

> (...`args`): `Promise`\<`undefined` \| \{ `userID`: `string`; \}\>

### Parameters

#### args

...\[\]

### Returns

`Promise`\<`undefined` \| \{ `userID`: `string`; \}\>

## Throws

Will throw an error if the userIdGetter function fails to resolve.

## Examples

```ts
const userIdGetter = async () => {
    // Simulate fetching user ID from a database or API
    return "user-123";
};

const identifyUser = identifyStatsig(userIdGetter);
identifyUser().then(user => {
    console.log(user); // Output: { userID: "user-123" }
});
```

```ts
const userIdGetter = async () => {
    // Simulate a case where user ID is not available
    return undefined;
};

const identifyUser = identifyStatsig(userIdGetter);
identifyUser().then(user => {
    console.log(user); // Output: undefined
});
```
