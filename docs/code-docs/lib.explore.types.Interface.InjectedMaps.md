[frontend](../wiki/packages) / [lib/explore/types](../wiki/lib.explore.types) / InjectedMaps

# Interface: InjectedMaps

Defined in: [apps/frontend/src/lib/explore/types.ts:244](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L244)

Represents injected maps for tools, language models, and formatters.

## Properties

### formatterMap?

> `optional` **formatterMap**: `Record`\<`string`, [`AnswerFormatter`](../wiki/lib.explore.types.TypeAlias.AnswerFormatter)\>

Defined in: [apps/frontend/src/lib/explore/types.ts:250](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L250)

An optional mapping of formatter names to their respective formatting functions

***

### llmMap?

> `optional` **llmMap**: `Record`\<`string`, (...`args`) => `unknown`\>

Defined in: [apps/frontend/src/lib/explore/types.ts:248](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L248)

An optional mapping of language model names to their respective functions

***

### toolMap?

> `optional` **toolMap**: `Record`\<[`ToolName`](../wiki/lib.explore.types.TypeAlias.ToolName), [`Tool`](../wiki/lib.explore.types.Interface.Tool)\<`unknown`\>\>

Defined in: [apps/frontend/src/lib/explore/types.ts:246](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L246)

An optional mapping of tool names to tool instances
