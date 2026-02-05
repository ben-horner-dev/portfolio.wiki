[frontend](../wiki/packages) / [lib/explore/tools/graphSearchBase/vectorSearch](../wiki/lib.explore.tools.graphSearchBase.vectorSearch) / mergeSearchResults

# Function: mergeSearchResults()

> **mergeSearchResults**(`vectorResults`, `graphResults`): [`GraphSearchResult`](../wiki/lib.explore.tools.graphSearchBase.types.Interface.GraphSearchResult)[]

Defined in: [lib/explore/tools/graphSearchBase/vectorSearch.ts:271](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/vectorSearch.ts#L271)

Merges results from vector and graph searches into a single array.

## Parameters

### vectorResults

[`GraphSearchResult`](../wiki/lib.explore.tools.graphSearchBase.types.Interface.GraphSearchResult)[]

The results obtained from the vector search.

### graphResults

[`GraphSearchResult`](../wiki/lib.explore.tools.graphSearchBase.types.Interface.GraphSearchResult)[]

The results obtained from the graph search.

## Returns

[`GraphSearchResult`](../wiki/lib.explore.tools.graphSearchBase.types.Interface.GraphSearchResult)[]

An array of merged search results, sorted by score in descending order.

## Example

```ts
const mergedResults = mergeSearchResults(vectorResults, graphResults);
```
