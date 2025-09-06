[frontend](../wiki/packages) / [lib/explore/tools/ragGraphSearchTool/types](../wiki/lib.explore.tools.ragGraphSearchTool.types) / PortfolioSearchResult

# Interface: PortfolioSearchResult

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:159](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L159)

Represents the result of a portfolio search operation.

 PortfolioSearchResult

## Remarks

This interface defines the structure of the search results returned after executing a portfolio search.
It includes detailed information about each portfolio item, such as its title, description, and associated technologies.

## Param

A unique identifier for the portfolio item.

## Param

The title of the portfolio item.

## Param

A brief description of the portfolio item.

## Param

The role associated with the portfolio item (e.g., developer, designer).

## Param

(Optional) A description of the impact of the portfolio item, if applicable.

## Param

The date when the portfolio item was completed.

## Param

The complexity level of the portfolio item, represented as a number.

## Param

The number of files associated with the portfolio item.

## Param

(Optional) A URL to the live version of the portfolio item, if available.

## Param

(Optional) A URL to the GitHub repository of the portfolio item, if available.

## Param

An array of technology names used in the portfolio item.

## Param

An array of skills demonstrated in the portfolio item.

## Param

An array of patterns utilized in the portfolio item.

## Param

(Optional) An array of code snippets associated with the portfolio item, if available.

## Param

(Optional) The type of result returned (e.g., semantic, graph).

## Param

(Optional) The company associated with the portfolio item, if applicable.

## Param

(Optional) The position held while working on the portfolio item, if applicable.

## Param

(Optional) An array of achievements related to the portfolio item.

## Param

A numerical score representing the relevance or quality of the portfolio item.

## Param

The type of match for the search result, which can be 'semantic', 'graph', or 'hybrid'.

## Properties

### achievements?

> `optional` **achievements**: `null` \| `string`[]

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:177](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L177)

***

### codeSnippets?

> `optional` **codeSnippets**: `null` \| `unknown`[]

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:173](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L173)

***

### company?

> `optional` **company**: `null` \| `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:175](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L175)

***

### completedDate

> **completedDate**: `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:165](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L165)

***

### complexity

> **complexity**: `number`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:166](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L166)

***

### description

> **description**: `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:162](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L162)

***

### fileCount

> **fileCount**: `number`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:167](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L167)

***

### githubUrl?

> `optional` **githubUrl**: `null` \| `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:169](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L169)

***

### id

> **id**: `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:160](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L160)

***

### impact?

> `optional` **impact**: `null` \| `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:164](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L164)

***

### liveUrl?

> `optional` **liveUrl**: `null` \| `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:168](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L168)

***

### matchType

> **matchType**: `"semantic"` \| `"graph"` \| `"hybrid"`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:179](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L179)

***

### patterns

> **patterns**: `string`[]

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:172](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L172)

***

### position?

> `optional` **position**: `null` \| `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:176](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L176)

***

### resultType?

> `optional` **resultType**: `null` \| `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:174](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L174)

***

### role

> **role**: `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:163](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L163)

***

### score

> **score**: `number`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:178](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L178)

***

### skills

> **skills**: `string`[]

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:171](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L171)

***

### technologies

> **technologies**: `string`[]

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:170](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L170)

***

### title

> **title**: `string`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:161](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L161)
