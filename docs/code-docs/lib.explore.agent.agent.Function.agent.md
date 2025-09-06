[frontend](../wiki/packages) / [lib/explore/agent/agent](../wiki/lib.explore.agent.agent) / agent

# Function: agent()

> **agent**(`message`, `config`, `chatHistory`, `chatId`, `maps`, `stateBindings`, `callbacks?`, `injectedAgentOrchestrator?`, `injectedGraphFactory?`): `Promise`\<`StreamableValue`\<[`AgentResponse`](../wiki/lib.explore.types.Interface.AgentResponse), `any`\>\>

Defined in: [apps/frontend/src/lib/explore/agent/agent.ts:62](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/agent/agent.ts#L62)

## Parameters

### message

`string`

### config

#### answerFormatters

`object`[] = `...`

#### defaultAgentActionLog

`string` = `...`

#### defaultErrorMessage

`string` = `...`

#### embeddingModelName

`string` = `...`

#### indexName

`string` = `...`

#### initialTools

`object`[] = `...`

#### langsmithUrl

`string` = `...`

#### llms

`object`[] = `...`

#### maxIntermediateSteps

`number` = `...`

#### systemPrompt

`string` = `...`

#### tools

`object`[] = `...`

#### vectorResultsTopK

`number` = `...`

### chatHistory

[`ChatMessage`](../wiki/lib.explore.types.Interface.ChatMessage)[]

### chatId

`string`

### maps

`Partial`\<[`InjectedMaps`](../wiki/lib.explore.types.Interface.InjectedMaps)\> = `{}`

### stateBindings

[`InjectedStateBindings`](../wiki/lib.explore.types.Interface.InjectedStateBindings) = `{}`

### callbacks?

`BaseCallbackHandler`[]

### injectedAgentOrchestrator?

*typeof* `AgentOrchestrator` = `AgentOrchestrator`

### injectedGraphFactory?

*typeof* [`AgentGraphFactory`](../wiki/lib.explore.agent.graphFactory.Class.AgentGraphFactory) = `AgentGraphFactory`

## Returns

`Promise`\<`StreamableValue`\<[`AgentResponse`](../wiki/lib.explore.types.Interface.AgentResponse), `any`\>\>
