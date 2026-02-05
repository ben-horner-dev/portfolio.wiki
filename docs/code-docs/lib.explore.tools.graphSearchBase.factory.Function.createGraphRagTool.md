[frontend](../wiki/packages) / [lib/explore/tools/graphSearchBase/factory](../wiki/lib.explore.tools.graphSearchBase.factory) / createGraphRagTool

# Function: createGraphRagTool()

> **createGraphRagTool**\<`TInput`\>(`config`): `StructuredToolInterface`

Defined in: [lib/explore/tools/graphSearchBase/factory.ts:132](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/factory.ts#L132)

Creates a GraphRagTool based on the provided configuration.

## Type Parameters

### TInput

`TInput` *extends* `object`

The type of input expected by the tool.

## Parameters

### config

[`GraphRagToolConfig`](../wiki/lib.explore.tools.graphSearchBase.factory.Interface.GraphRagToolConfig)\<`TInput`\>

The configuration for the GraphRagTool.

## Returns

`StructuredToolInterface`

A StructuredToolInterface that can be used to perform graph searches.

## Example

```ts
const graphRagTool = createGraphRagTool(config);
const response = await graphRagTool({ query: "example query", embeddingModelName: "model-v1" });
console.log(response);
```
