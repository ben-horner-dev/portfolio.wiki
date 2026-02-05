[frontend](../wiki/packages) / [lib/explore/tools/ragGraphCypherSearchTool/schema](../wiki/lib.explore.tools.ragGraphCypherSearchTool.schema) / RagGraphCypherSearchSchema

# Variable: RagGraphCypherSearchSchema

> `const` **RagGraphCypherSearchSchema**: `ZodObject`\<\{ `cypherKey`: `ZodEnum`\<\{\[`key`: `string`\]: `string`; \}\>; `embeddingModelName`: `ZodString`; `query`: `ZodString`; `topK`: `ZodDefault`\<`ZodOptional`\<`ZodNumber`\>\>; \}, `$strip`\>

Defined in: [lib/explore/tools/ragGraphCypherSearchTool/schema.ts:57](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/ragGraphCypherSearchTool/schema.ts#L57)

The RagGraphCypherSearchSchema defines the structure of the input for the graph search tool.
It validates the user's search query, the selected search strategy, the number of results to return,
and the embedding model name.

## Constant

## Throws

Throws an error if the input does not conform to the schema.

## Returns

A Zod object representing the validated schema.

## Examples

```ts
// Example of valid input
const validInput = {
  query: "MATCH (n) RETURN n",
  cypherKey: "SOME_STRATEGY_KEY",
  topK: 5,
  embeddingModelName: "model-v1"
};

const parsedInput = RagGraphCypherSearchSchema.parse(validInput);
```

```ts
// Example of invalid input
const invalidInput = {
  query: 123, // Invalid type
  cypherKey: "INVALID_KEY", // Invalid key
};

try {
  RagGraphCypherSearchSchema.parse(invalidInput);
} catch (e) {
  console.error(e.errors); // Will log validation errors
}
```
