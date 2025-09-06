[frontend](../wiki/packages) / [lib/explore/agent/agent](../wiki/lib.explore.agent.agent) / createAgentOrchestrator

# Function: createAgentOrchestrator()

> **createAgentOrchestrator**(`config`, `injectedGraphFactory`, `injectedMaps`, `stateBindings`): `Promise`\<`AgentOrchestrator`\>

Defined in: [apps/frontend/src/lib/explore/agent/agent.ts:607](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/agent/agent.ts#L607)

## Parameters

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

### injectedGraphFactory

*typeof* [`AgentGraphFactory`](../wiki/lib.explore.agent.graphFactory.Class.AgentGraphFactory)

### injectedMaps

`Partial`\<[`InjectedMaps`](../wiki/lib.explore.types.Interface.InjectedMaps)\> = `{}`

### stateBindings

[`InjectedStateBindings`](../wiki/lib.explore.types.Interface.InjectedStateBindings) = `{}`

## Returns

`Promise`\<`AgentOrchestrator`\>
