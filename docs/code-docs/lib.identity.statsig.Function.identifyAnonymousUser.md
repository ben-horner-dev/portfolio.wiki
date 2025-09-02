[frontend](../wiki/packages) / [lib/identity/statsig](../wiki/lib.identity.statsig) / identifyAnonymousUser

# Function: identifyAnonymousUser()

> **identifyAnonymousUser**(): `Promise`\<`string`\>

Defined in: [apps/frontend/src/lib/identity/statsig.ts:65](https://github.com/benhorner-dev/portfolio/blob/b70adbd0d7fa7fcbd274964f287a4827077e5e47/apps/frontend/src/lib/identity/statsig.ts#L65)

Identifies an anonymous user by returning a constant user ID.
This function is useful for cases where user identification is not necessary,
but a placeholder user ID is required for tracking or analytics purposes.

## Returns

`Promise`\<`string`\>

A Promise that resolves to the string "anonymous-user".

## Example

```ts
identifyAnonymousUser().then(userId => {
    console.log(userId); // Output: "anonymous-user"
});
```

## Remarks

This function does not throw any errors and always resolves successfully.
It is intended for use in scenarios where user identification is not applicable.
