[frontend](../wiki/packages) / [lib/hooks/useLLMConfig](../wiki/lib.hooks.useLLMConfig) / useLLMConfig

# Function: useLLMConfig()

> **useLLMConfig**(`config`, `editedConfig`, `onUpdate`): `UseLLMConfigReturn`

Defined in: [lib/hooks/useLLMConfig.ts:65](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useLLMConfig.ts#L65)

A custom hook that manages the configuration of Language Model (LLM) agents.

## Parameters

### config

The original configuration of the LLMs.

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

The currently edited configuration of the LLMs.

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

A callback function to handle updates to the LLM configuration.

## Returns

`UseLLMConfigReturn`

An object containing methods to select an LLM, update its arguments, and get the current LLM index.

## Throws

Will not throw an error, but will log messages for debugging purposes.

## Example

```ts
const { selectLLM, updateLLMArgs, getCurrentLLMIndex } = useLLMConfig(config, editedConfig, onUpdate);
selectLLM(0); // Selects the first LLM
updateLLMArgs('maxTokens', 100); // Updates the maxTokens argument of the selected LLM
const currentIndex = getCurrentLLMIndex(); // Retrieves the index of the currently selected LLM
```
