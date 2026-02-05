[frontend](../wiki/packages) / [lib/explore/tools/graphSearchBase/types](../wiki/lib.explore.tools.graphSearchBase.types) / GraphSearchResponse

# Interface: GraphSearchResponse\<TMeta\>

Defined in: [lib/explore/tools/graphSearchBase/types.ts:143](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L143)

## Type Parameters

### TMeta

`TMeta` = `Record`\<`string`, `unknown`\>

## Properties

### metadata?

> `optional` **metadata**: `TMeta`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:170](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L170)

Additional metadata related to the graph search response.

#### Remarks

This can be of any shape defined by the generic type TMeta.

***

### query

> **query**: `string`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:149](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L149)

The query string used to perform the graph search.

#### Remarks

This is the input provided by the user to retrieve specific results.

***

### resultCount

> **resultCount**: `number`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:163](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L163)

The total number of results returned from the graph search.

#### Remarks

This provides a count of how many results matched the query.

***

### results

> **results**: [`GraphSearchResult`](../wiki/lib.explore.tools.graphSearchBase.types.Interface.GraphSearchResult)[]

Defined in: [lib/explore/tools/graphSearchBase/types.ts:156](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L156)

An array of results returned from the graph search.

#### Remarks

Each result adheres to the GraphSearchResult interface.
