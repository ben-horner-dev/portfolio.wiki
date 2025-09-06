[frontend](../wiki/packages) / [lib/explore/types](../wiki/lib.explore.types) / Errors

# Interface: Errors

Defined in: [apps/frontend/src/lib/explore/types.ts:227](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L227)

Represents a collection of error classes related to agent graph processing.

## Properties

### parentError

> **parentError**: [`ErrorClass`](../wiki/lib.explore.types.TypeAlias.ErrorClass)\<[`AgentGraphError`](../wiki/lib.explore.errors.Class.AgentGraphError)\>

Defined in: [apps/frontend/src/lib/explore/types.ts:229](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L229)

The parent error class for agent graph errors

***

### tracedError

> **tracedError**: [`ErrorClass`](../wiki/lib.explore.types.TypeAlias.ErrorClass)\<[`TracedAgentGraphError`](../wiki/lib.explore.errors.Class.TracedAgentGraphError)\>

Defined in: [apps/frontend/src/lib/explore/types.ts:233](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L233)

The error class for traced errors

***

### unExpectedError

> **unExpectedError**: [`ErrorClass`](../wiki/lib.explore.types.TypeAlias.ErrorClass)\<[`UnexpectedAgentGraphError`](../wiki/lib.explore.errors.Class.UnexpectedAgentGraphError)\>

Defined in: [apps/frontend/src/lib/explore/types.ts:231](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L231)

The error class for unexpected errors
