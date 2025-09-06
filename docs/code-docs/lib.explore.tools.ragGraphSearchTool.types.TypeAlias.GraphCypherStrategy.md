[frontend](../wiki/packages) / [lib/explore/tools/ragGraphSearchTool/types](../wiki/lib.explore.tools.ragGraphSearchTool.types) / GraphCypherStrategy

# Type Alias: GraphCypherStrategy()

> **GraphCypherStrategy** = (`params`) => `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:128](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L128)

A function type that defines a strategy for generating Cypher queries for graph searches.

## Parameters

### params

[`GraphSearchParams`](../wiki/lib.explore.tools.ragGraphSearchTool.types.Interface.GraphSearchParams)

The parameters required to construct the Cypher query, represented by GraphSearchParams.

## Returns

`string`

A string representing the Cypher query generated based on the provided parameters.
