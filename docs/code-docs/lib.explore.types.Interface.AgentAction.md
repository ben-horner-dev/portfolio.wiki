[frontend](../wiki/packages) / [lib/explore/types](../wiki/lib.explore.types) / AgentAction

# Interface: AgentAction

Defined in: [apps/frontend/src/lib/explore/types.ts:32](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L32)

Represents an action taken by the agent, including the tool used and its input.

## Properties

### log

> **log**: `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:38](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L38)

A log message describing the action taken

***

### tool

> **tool**: [`ToolName`](../wiki/lib.explore.types.TypeAlias.ToolName)

Defined in: [apps/frontend/src/lib/explore/types.ts:34](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L34)

The name of the tool used for the action

***

### toolInput

> **toolInput**: [`ToolInput`](../wiki/lib.explore.types.TypeAlias.ToolInput)

Defined in: [apps/frontend/src/lib/explore/types.ts:36](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L36)

The input provided to the tool
