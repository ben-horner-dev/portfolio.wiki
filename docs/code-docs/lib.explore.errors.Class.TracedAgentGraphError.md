[frontend](../wiki/packages) / [lib/explore/errors](../wiki/lib.explore.errors) / TracedAgentGraphError

# Class: TracedAgentGraphError

Defined in: [apps/frontend/src/lib/explore/errors.ts:20](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/errors.ts#L20)

## Extends

- [`AgentGraphError`](../wiki/lib.explore.errors.Class.AgentGraphError)

## Constructors

### Constructor

> **new TracedAgentGraphError**(`message`, `traceId?`, `step?`, `originalError?`): `TracedAgentGraphError`

Defined in: [apps/frontend/src/lib/explore/errors.ts:36](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/errors.ts#L36)

#### Parameters

##### message

`string`

##### traceId?

`string`

##### step?

`string`

##### originalError?

`Error`

#### Returns

`TracedAgentGraphError`

#### Overrides

[`AgentGraphError`](../wiki/lib.explore.errors.Class.AgentGraphError).[`constructor`](../wiki/lib.explore.errors.Class.AgentGraphError#constructor)

## Properties

### originalError?

> `optional` **originalError**: `Error`

Defined in: [apps/frontend/src/lib/explore/errors.ts:40](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/errors.ts#L40)

***

### step?

> `optional` **step**: `string`

Defined in: [apps/frontend/src/lib/explore/errors.ts:39](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/errors.ts#L39)

***

### traceId?

> `optional` **traceId**: `string`

Defined in: [apps/frontend/src/lib/explore/errors.ts:38](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/errors.ts#L38)
