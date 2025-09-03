[frontend](../wiki/packages) / [lib/db/queries/getUser](../wiki/lib.db.queries.getUser) / getUserByAuthId

# Variable: getUserByAuthId()

> `const` **getUserByAuthId**: (...`args`) => `Promise`\<`undefined` \| \{ `authId`: `string`; `createdAt`: `Date`; `email`: `string`; `id`: `string`; `name`: `null` \| `string`; `tokens`: `number`; `updatedAt`: `Date`; \}\>

Defined in: [apps/frontend/src/lib/db/queries/getUser.ts:70](https://github.com/benhorner-dev/portfolio/blob/fe1cffc1a57474fcecbd397147851f4a23eedd78/apps/frontend/src/lib/db/queries/getUser.ts#L70)

A higher-order function that wraps the `_userQueryResult` function to provide
additional database operation handling. This function is exported for use
in other parts of the application.

## Parameters

### args

...\[`string`, [`Database`](../wiki/lib.db.types.TypeAlias.Database) \| [`ServerLessDatabase`](../wiki/lib.db.types.TypeAlias.ServerLessDatabase)\]

## Returns

`Promise`\<`undefined` \| \{ `authId`: `string`; `createdAt`: `Date`; `email`: `string`; `id`: `string`; `name`: `null` \| `string`; `tokens`: `number`; `updatedAt`: `Date`; \}\>

## Example

```ts
const user = await getUserByAuthId("auth123");
if (user) {
    console.log(`User found: ${user.name}`);
} else {
    console.log("No user found with the given authentication ID.");
}
```
