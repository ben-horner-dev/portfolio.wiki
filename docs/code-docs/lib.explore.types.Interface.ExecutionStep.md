[frontend](../wiki/packages) / [lib/explore/types](../wiki/lib.explore.types) / ExecutionStep

# Interface: ExecutionStep

Defined in: [apps/frontend/src/lib/explore/types.ts:156](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L156)

Represents a step in the execution process of the agent, including actions taken and results obtained.

## Properties

### actions

> **actions**: [`AgentAction`](../wiki/lib.explore.types.Interface.AgentAction)[]

Defined in: [apps/frontend/src/lib/explore/types.ts:158](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L158)

The actions performed during this step

***

### executionType

> **executionType**: [`ExecutionType`](../wiki/lib.explore.constants.Enumeration.ExecutionType)

Defined in: [apps/frontend/src/lib/explore/types.ts:162](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L162)

The type of execution (e.g., synchronous or asynchronous)

***

### results

> **results**: `string`[]

Defined in: [apps/frontend/src/lib/explore/types.ts:160](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L160)

The results obtained from the actions

***

### timestamp?

> `optional` **timestamp**: `number`

Defined in: [apps/frontend/src/lib/explore/types.ts:164](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L164)

Optional timestamp for when the step was executed
