[frontend](../wiki/packages) / [lib/explore/tools/graphSearchBase/vectorSearch](../wiki/lib.explore.tools.graphSearchBase.vectorSearch) / performVectorSearch

# Function: performVectorSearch()

> **performVectorSearch**(`session`, `qvec`, `topK`, `options`): `Promise`\<[`GraphSearchResult`](../wiki/lib.explore.tools.graphSearchBase.types.Interface.GraphSearchResult)[]\>

Defined in: [lib/explore/tools/graphSearchBase/vectorSearch.ts:117](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/vectorSearch.ts#L117)

Performs a vector search in the Neo4j database using the provided session.

## Parameters

### session

`Session`

The Neo4j session to use for executing the query.

### qvec

`number`[]

The query vector for the search.

### topK

`number`

The number of top results to return.

### options

[`VectorSearchOptions`](../wiki/lib.explore.tools.graphSearchBase.vectorSearch.Interface.VectorSearchOptions) = `{}`

Optional parameters to customize the search behavior.

## Returns

`Promise`\<[`GraphSearchResult`](../wiki/lib.explore.tools.graphSearchBase.types.Interface.GraphSearchResult)[]\>

A promise that resolves to an array of search results.

## Throws

AgentGraphError if the search fails due to a database error.

## Example

```ts
const results = await performVectorSearch(session, [0.1, 0.2, 0.3], 10, {
  includeCode: true,
  minComplexity: 5,
  dateRange: { start: '2023-01-01', end: '2023-12-31' },
  technologies: ['JavaScript', 'TypeScript'],
});
```
