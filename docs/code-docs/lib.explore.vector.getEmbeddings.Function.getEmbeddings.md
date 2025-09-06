[frontend](../wiki/packages) / [lib/explore/vector/getEmbeddings](../wiki/lib.explore.vector.getEmbeddings) / getEmbeddings

# Function: getEmbeddings()

> **getEmbeddings**(`embeddingModelName`): `Promise`\<`OpenAIEmbeddings`\>

Defined in: [apps/frontend/src/lib/explore/vector/getEmbeddings.ts:58](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/vector/getEmbeddings.ts#L58)

Retrieves embeddings based on the specified embedding model name.

## Parameters

### embeddingModelName

`string`

The name of the embedding model to use.
This should match one of the keys in the EMBEDDING_STRATEGIES object.

## Returns

`Promise`\<`OpenAIEmbeddings`\>

A promise that resolves to an instance of OpenAIEmbeddings.

## Throws

Throws an error if the OPENAI_API_KEY environment variable is not set.

## Throws

Throws an error if the provided embedding model name is not supported.

## Remarks

This function checks the provided embedding model name against the supported strategies.
If a valid strategy is found, it initializes and returns an instance of the corresponding embeddings class.

## Examples

```ts
// Example usage of getEmbeddings function
(async () => {
  try {
    const embeddings = await getEmbeddings("text-embedding-3-small");
    console.log("Embeddings initialized successfully:", embeddings);
  } catch (error) {
    console.error("Error initializing embeddings:", error);
  }
})();
```

```ts
// Example of handling an unsupported embedding model name
(async () => {
  try {
    const embeddings = await getEmbeddings("unsupported-model");
  } catch (error) {
    console.error("Expected error:", error.message);
  }
})();
```
