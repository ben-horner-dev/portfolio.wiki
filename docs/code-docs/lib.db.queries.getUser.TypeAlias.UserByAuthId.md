[frontend](../wiki/packages) / [lib/db/queries/getUser](../wiki/lib.db.queries.getUser) / UserByAuthId

# Type Alias: UserByAuthId

> **UserByAuthId** = `Awaited`\<`ReturnType`\<*typeof* `_userQueryResult`\>\>

Defined in: [apps/frontend/src/lib/db/queries/getUser.ts:78](https://github.com/benhorner-dev/portfolio/blob/fe1cffc1a57474fcecbd397147851f4a23eedd78/apps/frontend/src/lib/db/queries/getUser.ts#L78)

Type representing the result of the `getUserByAuthId` operation.

This type is derived from the return type of the `_userQueryResult` function,
allowing for type-safe usage throughout the application.
