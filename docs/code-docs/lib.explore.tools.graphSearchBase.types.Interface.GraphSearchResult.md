[frontend](../wiki/packages) / [lib/explore/tools/graphSearchBase/types](../wiki/lib.explore.tools.graphSearchBase.types) / GraphSearchResult

# Interface: GraphSearchResult

Defined in: [lib/explore/tools/graphSearchBase/types.ts:1](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L1)

## Properties

### achievements?

> `optional` **achievements**: `string`[] \| `null`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:126](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L126)

List of achievements related to the result, if applicable.

#### Remarks

This should be an array of strings, each representing an achievement, or null if there are none.

***

### codeSnippets?

> `optional` **codeSnippets**: `unknown`[] \| `null`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:98](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L98)

Code snippets related to the result, if available.

#### Remarks

This can be an array of unknown type or null if there are no code snippets.

***

### company?

> `optional` **company**: `string` \| `null`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:112](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L112)

The company associated with the result, if applicable.

#### Remarks

This can be null if there is no company associated.

***

### completedDate

> **completedDate**: `string`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:42](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L42)

The date when the result was completed.

#### Remarks

This should be formatted as an ISO 8601 string (e.g., "YYYY-MM-DD").

***

### complexity

> **complexity**: `number` \| `null`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:49](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L49)

The complexity level of the result.

#### Remarks

This can be a number representing the complexity, or null if not applicable.

***

### description

> **description**: `string`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:21](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L21)

Detailed description of the graph search result.

#### Remarks

This field can include additional context or information about the result.

***

### fileCount

> **fileCount**: `number` \| `null`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:56](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L56)

The count of files associated with the result.

#### Remarks

This can be a number or null if there are no files.

***

### githubUrl?

> `optional` **githubUrl**: `string` \| `null`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:70](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L70)

URL to the GitHub repository associated with the result, if available.

#### Remarks

This can be null if there is no GitHub URL.

***

### id

> **id**: `string`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:7](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L7)

Unique identifier for the graph search result.

#### Remarks

This ID is used to reference the specific result in further operations or queries.

***

### impact?

> `optional` **impact**: `string` \| `null`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:35](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L35)

The impact of the result, if applicable.

#### Remarks

This field can be used to describe the significance or effect of the result. It can be null or undefined.

***

### liveUrl?

> `optional` **liveUrl**: `string` \| `null`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:63](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L63)

URL to the live version of the result, if available.

#### Remarks

This can be null if there is no live URL.

***

### matchType?

> `optional` **matchType**: `"template"` \| `"semantic"` \| `"graph"` \| `"hybrid"`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:140](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L140)

The match type for the result.

#### Remarks

This can be one of the following: "semantic", "graph", "hybrid", or "template".

***

### patterns

> **patterns**: `string`[]

Defined in: [lib/explore/tools/graphSearchBase/types.ts:91](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L91)

List of patterns associated with the result.

#### Remarks

This should be an array of strings, each representing a pattern.

***

### position?

> `optional` **position**: `string` \| `null`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:119](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L119)

The position related to the result, if applicable.

#### Remarks

This can be null if there is no specific position associated.

***

### resultType

> **resultType**: `string`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:105](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L105)

The type of result returned from the graph search.

#### Remarks

This should be a string that categorizes the result type.

***

### role

> **role**: `string`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:28](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L28)

The role associated with the graph search result.

#### Remarks

This could refer to a job role, a function within a project, or any relevant categorization.

***

### score

> **score**: `number`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:133](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L133)

Score indicating the relevance or quality of the result.

#### Remarks

This should be a numeric value representing the score.

***

### skills

> **skills**: `string`[]

Defined in: [lib/explore/tools/graphSearchBase/types.ts:84](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L84)

List of skills relevant to the result.

#### Remarks

This should be an array of strings, each representing a skill.

***

### technologies

> **technologies**: `string`[]

Defined in: [lib/explore/tools/graphSearchBase/types.ts:77](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L77)

List of technologies used in the result.

#### Remarks

This should be an array of strings, each representing a technology.

***

### title

> **title**: `string`

Defined in: [lib/explore/tools/graphSearchBase/types.ts:14](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/types.ts#L14)

Title of the graph search result.

#### Remarks

This should provide a concise description of the result's content or purpose.
