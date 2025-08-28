[frontend](../wiki/packages) / [lib/db/queries/getConfig](../wiki/lib.db.queries.getConfig) / getConfigWithEvaluations

# Variable: getConfigWithEvaluations()

> `const` **getConfigWithEvaluations**: (...`args`) => `Promise`\<`undefined` \| \{ `configDetails`: `null` \| `string`; `createdAt`: `Date`; `generationEvaluations`: `object`[]; `humanEvaluations`: `object`[]; `id`: `string`; `retrievalEvaluations`: `object`[]; `systemMetrics`: `object`[]; `updatedAt`: `Date`; \}\>

Defined in: [apps/frontend/src/lib/db/queries/getConfig.ts:24](https://github.com/benhorner-dev/portfolio/blob/326128b6682293056c5e80ff59c89ea804d21cf3/apps/frontend/src/lib/db/queries/getConfig.ts#L24)

## Parameters

### args

...\[`string`, [`Database`](../wiki/lib.db.types.TypeAlias.Database) \| [`ServerLessDatabase`](../wiki/lib.db.types.TypeAlias.ServerLessDatabase)\]

## Returns

`Promise`\<`undefined` \| \{ `configDetails`: `null` \| `string`; `createdAt`: `Date`; `generationEvaluations`: `object`[]; `humanEvaluations`: `object`[]; `id`: `string`; `retrievalEvaluations`: `object`[]; `systemMetrics`: `object`[]; `updatedAt`: `Date`; \}\>
