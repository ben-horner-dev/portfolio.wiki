[frontend](../wiki/packages) / [lib/explore/schema](../wiki/lib.explore.schema) / RagGraphSearchSchema

# Variable: RagGraphSearchSchema

> `const` **RagGraphSearchSchema**: `ZodObject`\<\{ `chatId`: `ZodString`; `embeddingModelName`: `ZodString`; `query`: `ZodString`; `topK`: `ZodNumber`; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/explore/schema.ts:186](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/schema.ts#L186)

Schema for performing a RAG search without specifying the index name.

## Remarks

This schema is a variant of the RagSearchSchema, omitting the index name to allow for more flexible searches.

## Param

The unique identifier for the chat session.

## Param

The natural language query to search for relevant courses.

## Param

The name of the embeddings model used for generating query embeddings.

## Param

The number of top results to return from the search.
