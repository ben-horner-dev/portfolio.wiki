[frontend](../wiki/packages) / [lib/explore/errors](../wiki/lib.explore.errors) / UnexpectedAgentGraphError

# Class: UnexpectedAgentGraphError

Defined in: [apps/frontend/src/lib/explore/errors.ts:47](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/errors.ts#L47)

## Extends

- [`AgentGraphError`](../wiki/lib.explore.errors.Class.AgentGraphError)

## Constructors

### Constructor

> **new UnexpectedAgentGraphError**(`message`, `traceId?`, `step?`, `originalError?`): `UnexpectedAgentGraphError`

Defined in: [apps/frontend/src/lib/explore/errors.ts:64](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/errors.ts#L64)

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

`UnexpectedAgentGraphError`

#### Overrides

[`AgentGraphError`](../wiki/lib.explore.errors.Class.AgentGraphError).[`constructor`](../wiki/lib.explore.errors.Class.AgentGraphError#constructor)

## Properties

### originalError?

> `optional` **originalError**: `Error`

Defined in: [apps/frontend/src/lib/explore/errors.ts:68](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/errors.ts#L68)

***

### step?

> `optional` **step**: `string`

Defined in: [apps/frontend/src/lib/explore/errors.ts:67](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/errors.ts#L67)

***

### traceId?

> `optional` **traceId**: `string`

Defined in: [apps/frontend/src/lib/explore/errors.ts:66](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/errors.ts#L66)
