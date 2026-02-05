[frontend](../wiki/packages) / [lib/explore/tools/graphSearchBase/types](../wiki/lib.explore.tools.graphSearchBase.types) / RerankOptions

# Interface: RerankOptions

Defined in: [lib/explore/tools/graphSearchBase/types.ts:173](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L173)

## Properties

### enabled?

> `optional` **enabled**: `boolean`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:179](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L179)

Indicates whether reranking of results is enabled.

#### Remarks

If set to true, the results will be reranked based on the specified criteria.

***

### model?

> `optional` **model**: `string`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:195](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L195)

The model to use for reranking results.

#### Remarks

This should be a string representing the model name or identifier.
If not specified, a default model may be used.

***

### topN?

> `optional` **topN**: `number`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:187](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L187)

The number of top results to consider for reranking.

#### Remarks

This should be a positive integer indicating how many top results to include.
If not specified, a default value may be used.
