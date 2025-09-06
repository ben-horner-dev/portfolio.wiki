[frontend](../wiki/packages) / [lib/explore/types](../wiki/lib.explore.types) / AgentResponse

# Interface: AgentResponse

Defined in: [apps/frontend/src/lib/explore/types.ts:49](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L49)

Represents the response from the agent after processing a request.

## Properties

### answer

> **answer**: `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:51](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L51)

The answer provided by the agent

***

### courseLinks

> **courseLinks**: `string`[]

Defined in: [apps/frontend/src/lib/explore/types.ts:59](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L59)

Links to relevant courses or resources

***

### error?

> `optional` **error**: `Error`

Defined in: [apps/frontend/src/lib/explore/types.ts:55](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L55)

Optional error that may have occurred during processing

***

### graphMermaid

> **graphMermaid**: `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:53](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L53)

A string representation of the agent's processing graph in Mermaid format

***

### scratchPad?

> `optional` **scratchPad**: `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:57](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L57)

Optional scratch pad for intermediate results or notes

***

### totalTokens

> **totalTokens**: `number`

Defined in: [apps/frontend/src/lib/explore/types.ts:61](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L61)

Total number of tokens used in the response
