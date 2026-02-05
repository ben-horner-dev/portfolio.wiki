[frontend](../wiki/packages) / [lib/hooks/useConfigState](../wiki/lib.hooks.useConfigState) / useConfigState

# Function: useConfigState()

> **useConfigState**(`config`, `branchUrl`, `setEditedConfig`, `editedConfig`): `UseConfigStateReturn`

Defined in: [lib/hooks/useConfigState.ts:124](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useConfigState.ts#L124)

Custom hook for managing agent configuration state.

## Parameters

### config

The original agent configuration.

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

### branchUrl

The URL of the branch being evaluated, if applicable.

`string` | `undefined`

### setEditedConfig

`Dispatch`\<`SetStateAction`\<\{ `answerFormatters`: `object`[]; `defaultAgentActionLog`: `string`; `defaultErrorMessage`: `string`; `embeddingModelName`: `string`; `indexName`: `string`; `initialTools`: `object`[]; `langsmithUrl`: `string`; `llms`: `object`[]; `maxIntermediateSteps`: `number`; `systemPrompt`: `string`; `tools`: `object`[]; `vectorResultsTopK`: `number`; \}\>\>

A state setter function for updating the edited configuration.

### editedConfig

The current edited configuration.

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

## Returns

`UseConfigStateReturn`

An object containing methods and state related to the configuration.

## Throws

Will throw an error if the configuration is invalid or if evaluation fails.

## Example

```ts
const { updateField, handleEvaluate, resetConfig } = useConfigState(originalConfig, branchUrl, setEditedConfig, editedConfig);

// Update a specific field in the configuration
updateField('someField', newValue);

// Start the evaluation process
handleEvaluate(50);

// Reset the configuration to its original state
resetConfig();
```
