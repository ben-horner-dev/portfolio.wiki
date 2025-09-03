[frontend](../wiki/packages) / [lib/db/commands/upsertUser](../wiki/lib.db.commands.upsertUser) / upsertUser

# Variable: upsertUser()

> `const` **upsertUser**: (...`args`) => `Promise`\<\{ `authId`: `string`; `createdAt`: `Date`; `email`: `string`; `id`: `string`; `name`: `null` \| `string`; `tokens`: `number`; `updatedAt`: `Date`; \}\>

Defined in: [apps/frontend/src/lib/db/commands/upsertUser.ts:63](https://github.com/benhorner-dev/portfolio/blob/fe1cffc1a57474fcecbd397147851f4a23eedd78/apps/frontend/src/lib/db/commands/upsertUser.ts#L63)

Upserts a user into the database.

This function attempts to insert a new user into the `users` table. If a user with the same authentication ID
already exists, it updates the existing user's information with the provided values.

## Parameters

### args

...\[`object`, [`Database`](../wiki/lib.db.types.TypeAlias.Database) \| [`ServerLessDatabase`](../wiki/lib.db.types.TypeAlias.ServerLessDatabase)\]

## Returns

`Promise`\<\{ `authId`: `string`; `createdAt`: `Date`; `email`: `string`; `id`: `string`; `name`: `null` \| `string`; `tokens`: `number`; `updatedAt`: `Date`; \}\>

A promise that resolves to the user object that was inserted or updated in the database.

## Throws

An error if the database operation fails, such as due to connection issues or invalid data.

## Example

```typescript
import { upsertUser } from "@/lib/db/commands/upsertUser";

const newUser = {
    authId: "unique-auth-id",
    email: "user@example.com",
    name: "John Doe",
    tokens: ["token1", "token2"],
};

try {
    const user = await upsertUser(newUser, dbInstance);
    console.log("User upserted successfully:", user);
} catch (error) {
    console.error("Error upserting user:", error);
}
```

## Remarks

- Ensure that the `authId` provided in the `user` object is unique to avoid unintended updates to existing users.
- The `tokens` field should be an array of strings, and the `email` and `name` fields should be valid strings.
- The function uses `sql` from `drizzle-orm` to handle SQL operations safely and efficiently.
