[frontend](../wiki/packages) / [lib/explore/tools/graphSearchBase/factory](../wiki/lib.explore.tools.graphSearchBase.factory) / executeGraphRagSearch

# Function: executeGraphRagSearch()

> **executeGraphRagSearch**\<`TInput`\>(`input`, `config`): `Promise`\<[`GraphSearchResponse`](../wiki/lib.explore.tools.graphSearchBase.types.Interface.GraphSearchResponse)\<`Record`\<`string`, `unknown`\>\>\>

Defined in: [lib/explore/tools/graphSearchBase/factory.ts:73](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/factory.ts#L73)

Executes a graph-based search using both vector search and Cypher queries.

## Type Parameters

### TInput

`TInput` *extends* `object`

The type of input expected by the search function.

## Parameters

### input

`TInput`

The input containing the query and embedding model name.

### config

[`GraphRagToolConfig`](../wiki/lib.explore.tools.graphSearchBase.factory.Interface.GraphRagToolConfig)\<`TInput`\>

The configuration for the GraphRagTool.

## Returns

`Promise`\<[`GraphSearchResponse`](../wiki/lib.explore.tools.graphSearchBase.types.Interface.GraphSearchResponse)\<`Record`\<`string`, `unknown`\>\>\>

A promise that resolves to a GraphSearchResponse containing the search results.

## Throws

Will throw an error if the search execution fails.

## Example

```ts
const input = { query: "Find all related entities", embeddingModelName: "model-v1" };
const config = {
  name: "Graph Search Tool",
  description: "A tool for searching graph data.",
  schema: mySchema,
  selectCypher: (input) => ({ cypher: "MATCH (n) WHERE n.name CONTAINS $query RETURN n", params: { query: input.query } }),
};

const results = await executeGraphRagSearch(input, config);
console.log(results);
```
