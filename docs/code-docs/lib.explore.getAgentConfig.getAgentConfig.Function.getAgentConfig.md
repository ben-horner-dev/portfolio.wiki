[frontend](../wiki/packages) / [lib/explore/getAgentConfig/getAgentConfig](../wiki/lib.explore.getAgentConfig.getAgentConfig) / getAgentConfig

# Function: getAgentConfig()

> **getAgentConfig**(`configPath`): `Promise`\<\{ `answerFormatters`: `object`[]; `defaultAgentActionLog`: `string`; `defaultErrorMessage`: `string`; `embeddingModelName`: `string`; `indexName`: `string`; `initialTools`: `object`[]; `langsmithUrl`: `string`; `llms`: `object`[]; `maxIntermediateSteps`: `number`; `systemPrompt`: `string`; `tools`: `object`[]; `vectorResultsTopK`: `number`; \}\>

Defined in: [apps/frontend/src/lib/explore/getAgentConfig/getAgentConfig.ts:94](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/getAgentConfig/getAgentConfig.ts#L94)

Retrieves the agent configuration using the specified path.

This function acts as a wrapper around the cached agent configuration retrieval
function. It ensures that the configuration is fetched and returned as a promise.

## Parameters

### configPath

The path to the agent configuration file. This should be
                    set as an environment variable. If it is undefined, an
                    error will be thrown.

`undefined` | `string`

## Returns

`Promise`\<\{ `answerFormatters`: `object`[]; `defaultAgentActionLog`: `string`; `defaultErrorMessage`: `string`; `embeddingModelName`: `string`; `indexName`: `string`; `initialTools`: `object`[]; `langsmithUrl`: `string`; `llms`: `object`[]; `maxIntermediateSteps`: `number`; `systemPrompt`: `string`; `tools`: `object`[]; `vectorResultsTopK`: `number`; \}\>

A promise that resolves to the parsed agent configuration object.

## Throws

If the configPath is not set.

## Throws

If there is an error loading or parsing the configuration.

## Example

```ts
// Example usage of getAgentConfig
const configPath = process.env.AGENT_CONFIG_PATH;
getAgentConfig(configPath)
  .then(config => {
    console.log("Agent Config:", config);
  })
  .catch(error => {
    console.error("Error retrieving agent config:", error);
  });
```
