[frontend](../wiki/packages) / [lib/explore/schema](../wiki/lib.explore.schema) / RagSearchConfigSchema

# Variable: RagSearchConfigSchema

> `const` **RagSearchConfigSchema**: `ZodObject`\<\{ `categories`: `ZodString`; `chunkType`: `ZodString`; `contentPreview`: `ZodString`; `courseTitle`: `ZodString`; `deliveryModes`: `ZodString`; `level`: `ZodString`; `provider`: `ZodString`; `similarityScore`: `ZodString`; `subStringLength`: `ZodNumber`; `tags`: `ZodString`; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/explore/schema.ts:206](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/schema.ts#L206)

Schema for RAG search configuration.

## Remarks

This schema defines the configuration for RAG search results, including metadata about the course,
provider, and other relevant information.

## Param

The title of the course.

## Param

The provider of the course.

## Param

The type of content chunk.

## Param

The similarity score of the search result.

## Param

A preview of the content.

## Param

The categories associated with the course.

## Param

Tags related to the course.

## Param

The difficulty level of the course.

## Param

The modes of delivery for the course.

## Param

The length of the substring to return.
