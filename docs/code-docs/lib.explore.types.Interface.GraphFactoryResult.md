[frontend](../wiki/packages) / [lib/explore/types](../wiki/lib.explore.types) / GraphFactoryResult

# Interface: GraphFactoryResult

Defined in: [apps/frontend/src/lib/explore/types.ts:178](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L178)

Represents the result of executing a graph factory, including the prompt and tools used.

## Properties

### answerFormatter

> **answerFormatter**: [`AnswerFormatter`](../wiki/lib.explore.types.TypeAlias.AnswerFormatter)

Defined in: [apps/frontend/src/lib/explore/types.ts:184](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L184)

The function to format the final answer

***

### llm

> **llm**: `BaseChatModel`

Defined in: [apps/frontend/src/lib/explore/types.ts:182](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L182)

The language model used for processing

***

### prompt

> **prompt**: `ChatPromptTemplate`

Defined in: [apps/frontend/src/lib/explore/types.ts:180](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L180)

The prompt template used for the chat

***

### tools

> **tools**: [`Tool`](../wiki/lib.explore.types.Interface.Tool)\<`unknown`\>[]

Defined in: [apps/frontend/src/lib/explore/types.ts:186](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L186)

The tools available for use in the execution
