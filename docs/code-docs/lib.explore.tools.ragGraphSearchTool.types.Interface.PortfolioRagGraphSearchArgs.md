[frontend](../wiki/packages) / [lib/explore/tools/ragGraphSearchTool/types](../wiki/lib.explore.tools.ragGraphSearchTool.types) / PortfolioRagGraphSearchArgs

# Interface: PortfolioRagGraphSearchArgs

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:27](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L27)

Represents the arguments required for performing a RAG graph search on a portfolio.

 PortfolioRagGraphSearchArgs

## Remarks

This interface encapsulates the parameters needed to execute a search operation,
including the query string, the number of results to return, the embedding model
to use, and optional search options.

## Param

The search query string that will be used to find relevant portfolio items.

## Param

(Optional) The maximum number of results to return. If not specified, a default value may be used.

## Param

The name of the embedding model to be used for processing the search query.

## Param

(Optional) Additional options that refine the search behavior.

## Properties

### embeddingModelName

> **embeddingModelName**: `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:30](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L30)

***

### query

> **query**: `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:28](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L28)

***

### searchOptions?

> `optional` **searchOptions**: [`SearchOptions`](../wiki/lib.explore.tools.ragGraphSearchTool.types.Interface.SearchOptions)

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:31](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L31)

***

### topK?

> `optional` **topK**: `number`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:29](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L29)
