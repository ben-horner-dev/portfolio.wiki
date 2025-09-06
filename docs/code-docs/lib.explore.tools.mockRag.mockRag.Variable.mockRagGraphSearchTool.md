[frontend](../wiki/packages) / [lib/explore/tools/mockRag/mockRag](../wiki/lib.explore.tools.mockRag.mockRag) / mockRagGraphSearchTool

# Variable: mockRagGraphSearchTool

> `const` **mockRagGraphSearchTool**: `DynamicStructuredTool`\<`ZodObject`\<\{ `chatId`: `ZodString`; `embeddingModelName`: `ZodString`; `query`: `ZodString`; `topK`: `ZodNumber`; \}, `$strip`\>, `unknown`, `unknown`, `string`\>

Defined in: [apps/frontend/src/lib/explore/tools/mockRag/mockRag.ts:47](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/mockRag/mockRag.ts#L47)

**`Function`**

A mock implementation of a RAG graph search tool.

This function simulates the behavior of a RAG graph search by returning a predefined string.
It is primarily intended for use in testing scenarios where a real implementation is not necessary.

## Async

mockRagGraphSearchTool

## Param

An unused parameter, included for compatibility with the tool interface.

## Returns

A promise that resolves to a string indicating the mock response.

## Throws

Throws an error if the tool encounters an unexpected state (not applicable in this mock).

## Example

```ts
// Usage example of the mock RAG graph search tool
(async () => {
  const result = await mockRagGraphSearchTool();
  console.log(result); // Output: "mock rag graph search"
})();
```

## Remarks

This tool does not perform any actual search operations and is not intended for production use.
It is essential to replace this mock implementation with a real RAG graph search tool when moving to
a production environment.
