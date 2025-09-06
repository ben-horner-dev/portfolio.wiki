[frontend](../wiki/packages) / [lib/explore/types](../wiki/lib.explore.types) / ChatMessage

# Interface: ChatMessage

Defined in: [apps/frontend/src/lib/explore/types.ts:136](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L136)

Represents a chat message exchanged between the user and the agent.

## Properties

### content

> **content**: `null` \| `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:140](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L140)

The content of the message, can be null

***

### id

> **id**: `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:138](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L138)

The unique identifier for the message

***

### inputValue?

> `optional` **inputValue**: `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:150](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L150)

Optional input value related to the message

***

### quickReplies?

> `optional` **quickReplies**: `string`[]

Defined in: [apps/frontend/src/lib/explore/types.ts:146](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L146)

Optional quick replies for the message

***

### thoughts

> **thoughts**: `string`[]

Defined in: [apps/frontend/src/lib/explore/types.ts:148](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L148)

Thoughts or intermediate reasoning from the agent

***

### timestamp?

> `optional` **timestamp**: `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:144](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L144)

Optional timestamp for when the message was sent

***

### type

> **type**: [`InterlocutorType`](../wiki/lib.explore.constants.Enumeration.InterlocutorType)

Defined in: [apps/frontend/src/lib/explore/types.ts:142](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L142)

The type of interlocutor (user or agent)
