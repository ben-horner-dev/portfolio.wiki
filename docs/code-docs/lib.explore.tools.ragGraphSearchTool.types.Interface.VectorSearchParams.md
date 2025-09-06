[frontend](../wiki/packages) / [lib/explore/tools/ragGraphSearchTool/types](../wiki/lib.explore.tools.ragGraphSearchTool.types) / VectorSearchParams

# Interface: VectorSearchParams

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:75](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L75)

Represents the parameters required for performing a vector search.

 VectorSearchParams

## Remarks

This interface defines the parameters needed for executing a vector-based search,
which utilizes numerical representations of queries and items for enhanced search capabilities.

## Param

The query vector represented as an array of numbers.

## Param

The number of nearest neighbors to return, represented as an Integer.

## Param

The upper limit on the number of results to return, also represented as an Integer.

## Param

(Optional) The minimum complexity level for the results to be included.

## Param

(Optional) The start date for filtering results based on completion date.

## Param

(Optional) The end date for filtering results based on completion date.

## Param

(Optional) An array of technology names to filter the results.

## Properties

### endDate?

> `optional` **endDate**: `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:81](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L81)

***

### k

> **k**: `Integer`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:77](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L77)

***

### minComplexity?

> `optional` **minComplexity**: `number`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:79](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L79)

***

### qvec

> **qvec**: `number`[]

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:76](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L76)

***

### startDate?

> `optional` **startDate**: `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:80](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L80)

***

### techFilter?

> `optional` **techFilter**: `string`[]

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:82](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L82)

***

### top

> **top**: `Integer`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:78](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L78)
