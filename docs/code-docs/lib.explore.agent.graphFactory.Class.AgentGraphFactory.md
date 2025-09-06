[frontend](../wiki/packages) / [lib/explore/agent/graphFactory](../wiki/lib.explore.agent.graphFactory) / AgentGraphFactory

# Class: AgentGraphFactory

Defined in: [apps/frontend/src/lib/explore/agent/graphFactory.ts:30](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/agent/graphFactory.ts#L30)

Interface for creating and executing a graph factory.

## Implements

- [`GraphFactory`](../wiki/lib.explore.types.Interface.GraphFactory)

## Constructors

### Constructor

> **new AgentGraphFactory**(`config`, `injectedMaps`): `AgentGraphFactory`

Defined in: [apps/frontend/src/lib/explore/agent/graphFactory.ts:56](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/agent/graphFactory.ts#L56)

Creates an instance of the AgentGraphFactory.

#### Parameters

##### config

The configuration object for the agent, which includes
                details about tools, LLMs, and answer formatters.

###### answerFormatters

`object`[] = `...`

###### defaultAgentActionLog

`string` = `...`

###### defaultErrorMessage

`string` = `...`

###### embeddingModelName

`string` = `...`

###### indexName

`string` = `...`

###### initialTools

`object`[] = `...`

###### langsmithUrl

`string` = `...`

###### llms

`object`[] = `...`

###### maxIntermediateSteps

`number` = `...`

###### systemPrompt

`string` = `...`

###### tools

`object`[] = `...`

###### vectorResultsTopK

`number` = `...`

##### injectedMaps

`Partial`\<[`InjectedMaps`](../wiki/lib.explore.types.Interface.InjectedMaps)\> = `{}`

Optional partial maps for tools, LLMs, and formatters
                      to override the default maps.

#### Returns

`AgentGraphFactory`

#### Remarks

The constructor merges the default maps with any injected maps provided
to allow for customization of the tools, LLMs, and formatters used by
the factory.

#### Example

```ts
const factory = new AgentGraphFactory(config, {
  toolMap: customToolMap,
  llmMap: customLLMMap,
  formatterMap: customFormatterMap,
});
```

## Methods

### execute()

> **execute**(): [`GraphFactoryResult`](../wiki/lib.explore.types.Interface.GraphFactoryResult)

Defined in: [apps/frontend/src/lib/explore/agent/graphFactory.ts:89](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/agent/graphFactory.ts#L89)

Executes the graph factory to produce a result containing the prompt,
language model, answer formatter, and tools.

#### Returns

[`GraphFactoryResult`](../wiki/lib.explore.types.Interface.GraphFactoryResult)

A `GraphFactoryResult` object containing the constructed prompt,
         LLM, answer formatter, and tools.

#### Throws

If any required configuration is missing or
                           invalid, such as missing tools, LLMs, or
                           answer formatters.

#### Remarks

This method constructs the necessary components based on the provided
configuration. It validates that all required tools, LLMs, and formatters
are present and correctly configured before returning the result.

#### Example

```ts
const result = factory.execute();
console.log(result.prompt); // Logs the constructed prompt
```

#### Throws

If a tool or LLM specified in the configuration
                           does not exist in the provided maps.

#### Implementation of

[`GraphFactory`](../wiki/lib.explore.types.Interface.GraphFactory).[`execute`](../wiki/lib.explore.types.Interface.GraphFactory#execute)
