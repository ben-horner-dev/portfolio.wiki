[frontend](../wiki/packages) / [lib/explore/types](../wiki/lib.explore.types) / AgentState

# Interface: AgentState

Defined in: [apps/frontend/src/lib/explore/types.ts:87](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L87)

Represents the state of the agent, including input, history, and tool usage.

## Properties

### chatHistory

> **chatHistory**: `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:91](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L91)

The history of chat messages as a string

***

### chatId

> **chatId**: `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:95](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L95)

The unique identifier for the chat session

***

### embeddingModelName

> **embeddingModelName**: `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:101](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L101)

The name of the embedding model used

***

### indexName

> **indexName**: `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:99](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L99)

The name of the index used for searching

***

### input

> **input**: `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:89](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L89)

The current input from the user

***

### intermediateSteps

> **intermediateSteps**: [`ExecutionStep`](../wiki/lib.explore.types.Interface.ExecutionStep)[]

Defined in: [apps/frontend/src/lib/explore/types.ts:93](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L93)

Steps taken during the execution of the agent's actions

***

### toolResults

> **toolResults**: `Partial`\<`Record`\<[`ToolName`](../wiki/lib.explore.types.TypeAlias.ToolName), `string`\>\>

Defined in: [apps/frontend/src/lib/explore/types.ts:105](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L105)

Results from the tools used, mapped by tool name

***

### topK

> **topK**: `number`

Defined in: [apps/frontend/src/lib/explore/types.ts:97](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L97)

The number of top results to consider

***

### usedTools

> **usedTools**: `Set`\<[`ToolName`](../wiki/lib.explore.types.TypeAlias.ToolName)\>

Defined in: [apps/frontend/src/lib/explore/types.ts:103](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L103)

A set of tools that have been used during the session
