[frontend](../wiki/packages) / [lib/explore/schema](../wiki/lib.explore.schema) / RagSearchSchema

# Variable: RagSearchSchema

> `const` **RagSearchSchema**: `ZodObject`\<\{ `chatId`: `ZodString`; `embeddingModelName`: `ZodString`; `indexName`: `ZodString`; `query`: `ZodString`; `topK`: `ZodNumber`; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/explore/schema.ts:157](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/schema.ts#L157)

Schema for performing a RAG (Retrieval-Augmented Generation) search.

## Remarks

This schema defines the structure of a search request that includes a chat ID, a natural language
query, and parameters for the embedding model and results to return.

## Param

The unique identifier for the chat session.

## Param

The natural language query to search for relevant courses.

## Param

The name of the embeddings model used for generating query embeddings.

## Param

The number of top results to return from the search.

## Param

The name of the vector index to search.
