[frontend](../wiki/packages) / [lib/db/queries/getConfig](../wiki/lib.db.queries.getConfig) / getConfigWithEvaluations

# Variable: getConfigWithEvaluations()

> `const` **getConfigWithEvaluations**: (...`args`) => `Promise`\<`undefined` \| \{ `configDetails`: `null` \| `string`; `createdAt`: `Date`; `generationEvaluations`: `object`[]; `humanEvaluations`: `object`[]; `id`: `string`; `retrievalEvaluations`: `object`[]; `systemMetrics`: `object`[]; `updatedAt`: `Date`; \}\>

Defined in: [apps/frontend/src/lib/db/queries/getConfig.ts:24](https://github.com/benhorner-dev/portfolio/blob/0e9d0e504e7eee41beb58859ec8f4465c8293147/apps/frontend/src/lib/db/queries/getConfig.ts#L24)

## Parameters

### args

...\[`string`, [`Database`](../wiki/lib.db.types.TypeAlias.Database) \| [`ServerLessDatabase`](../wiki/lib.db.types.TypeAlias.ServerLessDatabase)\]

## Returns

`Promise`\<`undefined` \| \{ `configDetails`: `null` \| `string`; `createdAt`: `Date`; `generationEvaluations`: `object`[]; `humanEvaluations`: `object`[]; `id`: `string`; `retrievalEvaluations`: `object`[]; `systemMetrics`: `object`[]; `updatedAt`: `Date`; \}\>
