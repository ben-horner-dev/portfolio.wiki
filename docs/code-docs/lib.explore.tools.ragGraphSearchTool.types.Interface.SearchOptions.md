[frontend](../wiki/packages) / [lib/explore/tools/ragGraphSearchTool/types](../wiki/lib.explore.tools.ragGraphSearchTool.types) / SearchOptions

# Interface: SearchOptions

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:48](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L48)

Represents additional options that can be specified to customize the search behavior.

 SearchOptions

## Remarks

This interface allows users to specify various filters and parameters that can
influence the search results, such as complexity, date range, and technology preferences.

## Param

(Optional) A flag indicating whether to include code snippets in the search results.

## Param

(Optional) The minimum complexity level of the portfolio items to be included in the results.

## Param

(Optional) An object defining the start and end dates for filtering results based on completion date.

## Param

(Optional) An array of technology names to filter the results by specific technologies used.

## Param

(Optional) The role type to filter results by, which can be 'personal', 'professional', or 'opensource'.

## Properties

### dateRange?

> `optional` **dateRange**: `object`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:51](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L51)

#### end

> **end**: `string`

#### start

> **start**: `string`

***

### includeCode?

> `optional` **includeCode**: `boolean`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:49](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L49)

***

### minComplexity?

> `optional` **minComplexity**: `number`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:50](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L50)

***

### role?

> `optional` **role**: `"personal"` \| `"professional"` \| `"opensource"`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:56](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L56)

***

### technologies?

> `optional` **technologies**: `string`[]

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts:55](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/types.ts#L55)
