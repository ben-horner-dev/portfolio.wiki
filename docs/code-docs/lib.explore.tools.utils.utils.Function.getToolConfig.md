[frontend](../wiki/packages) / [lib/explore/tools/utils/utils](../wiki/lib.explore.tools.utils.utils) / getToolConfig

# Function: getToolConfig()

> **getToolConfig**(`toolName`): `Promise`\<\{ `config?`: `null` \| `Record`\<`string`, `any`\>; `description`: `string`; `name`: `string`; \}\>

Defined in: [apps/frontend/src/lib/explore/tools/utils/utils.ts:64](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/utils/utils.ts#L64)

Asynchronously retrieves the configuration for a specified tool.

This function fetches the agent configuration from a specified path and searches for the tool
configuration by its name. If the tool configuration is not found, it throws an error.
This is essential for ensuring that tools are properly configured before use.

## Parameters

### toolName

`string`

The name of the tool for which to retrieve the configuration.

## Returns

`Promise`\<\{ `config?`: `null` \| `Record`\<`string`, `any`\>; `description`: `string`; `name`: `string`; \}\>

A promise that resolves to the tool configuration object.

## Throws

AgentGraphError - Throws an error if the tool configuration is not found.

## Example

```ts
async function fetchToolConfig() {
  try {
    const config = await getToolConfig('myTool');
    console.log(config);
  } catch (error) {
    console.error(error);
  }
}
```
