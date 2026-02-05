[frontend](../wiki/packages) / [lib/explore/tools/ragGraphCypherSearchTool/types](../wiki/lib.explore.tools.ragGraphCypherSearchTool.types) / RagGraphCypherSearchArgs

# Interface: RagGraphCypherSearchArgs

Defined in: [lib/explore/tools/ragGraphCypherSearchTool/types.ts:59](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/ragGraphCypherSearchTool/types.ts#L59)

Represents the arguments needed for executing a Cypher search in a graph database.

 RagGraphCypherSearchArgs

## Remarks

This interface is essential for configuring a graph search operation. It allows
users to specify the search query, the strategy for executing the Cypher query,
and additional options for refining the search results.

The `topK` parameter allows for limiting the number of results returned,
while `searchOptions` can be used to customize the behavior of the vector search.

## Param

The Cypher query string that defines the search criteria.

## Param

The key representing the strategy to be used for executing the Cypher query.

## Param

(Optional) The maximum number of results to return from the search.
               If not specified, a default value may be used.

## Param

The name of the embedding model to be utilized for
                            transforming the query into a vector representation.

## Param

(Optional) Additional options for configuring the vector search,
                       such as distance metrics or filtering criteria.

## Throws

Throws an error if the provided query is invalid or if the
                specified embedding model does not exist.

## Example

```ts
const searchArgs: RagGraphCypherSearchArgs = {
  query: "MATCH (n:Person) WHERE n.name = 'Alice' RETURN n",
  cypherKey: "defaultStrategy",
  topK: 5,
  embeddingModelName: "bert-base-embedding",
  searchOptions: {
    distanceMetric: "cosine",
    filter: { age: { $gt: 30 } }
  }
};

// Usage in a search function
function performGraphSearch(args: RagGraphCypherSearchArgs) {
  // Implementation of the search logic using the provided arguments
}

performGraphSearch(searchArgs);
```

## Properties

### cypherKey

> **cypherKey**: [`CypherStrategyKey`](../wiki/lib.explore.tools.graphSearchBase.cypherStrategies.Enumeration.CypherStrategyKey)

Defined in: [lib/explore/tools/ragGraphCypherSearchTool/types.ts:61](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/ragGraphCypherSearchTool/types.ts#L61)

***

### embeddingModelName

> **embeddingModelName**: `string`

Defined in: [lib/explore/tools/ragGraphCypherSearchTool/types.ts:63](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/ragGraphCypherSearchTool/types.ts#L63)

***

### query

> **query**: `string`

Defined in: [lib/explore/tools/ragGraphCypherSearchTool/types.ts:60](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/ragGraphCypherSearchTool/types.ts#L60)

***

### searchOptions?

> `optional` **searchOptions**: [`VectorSearchOptions`](../wiki/lib.explore.tools.graphSearchBase.vectorSearch.Interface.VectorSearchOptions)

Defined in: [lib/explore/tools/ragGraphCypherSearchTool/types.ts:64](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/ragGraphCypherSearchTool/types.ts#L64)

***

### topK?

> `optional` **topK**: `number`

Defined in: [lib/explore/tools/ragGraphCypherSearchTool/types.ts:62](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/ragGraphCypherSearchTool/types.ts#L62)
