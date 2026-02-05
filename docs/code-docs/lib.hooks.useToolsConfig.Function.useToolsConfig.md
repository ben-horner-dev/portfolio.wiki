[frontend](../wiki/packages) / [lib/hooks/useToolsConfig](../wiki/lib.hooks.useToolsConfig) / useToolsConfig

# Function: useToolsConfig()

> **useToolsConfig**(`config`, `editedConfig`, `onUpdate`): `UseToolsConfigReturn`

Defined in: [lib/hooks/useToolsConfig.ts:105](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useToolsConfig.ts#L105)

Custom hook for managing tool configurations in an agent system.

## Parameters

### config

The original agent configuration containing available tools.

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

### editedConfig

The current edited configuration that reflects user changes.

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

### onUpdate

(`updates`) => `void`

A callback function to update the agent configuration.

## Returns

`UseToolsConfigReturn`

An object containing methods to manage tool configurations.

## Example

```ts
const { addTool, removeTool, getAvailableTools } = useToolsConfig(config, editedConfig, onUpdate);
addTool("NewTool");
const availableTools = getAvailableTools();
```
