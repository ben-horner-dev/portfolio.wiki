[frontend](../wiki/packages) / [lib/explore/tools/graphSearchBase/vectorSearch](../wiki/lib.explore.tools.graphSearchBase.vectorSearch) / embedQuery

# Function: embedQuery()

> **embedQuery**(`embeddingModelName`, `query`): `Promise`\<`number`[]\>

Defined in: [lib/explore/tools/graphSearchBase/vectorSearch.ts:87](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/vectorSearch.ts#L87)

Embeds a query using a specified embedding model.

## Parameters

### embeddingModelName

`string`

The name of the embedding model to use.

### query

`string`

The query string to be embedded.

## Returns

`Promise`\<`number`[]\>

A promise that resolves to an array of numbers representing the embedded query.

## Throws

Error if the embedding process fails.

## Example

```ts
const queryEmbedding = await embedQuery('modelName', 'What is TypeScript?');
```
