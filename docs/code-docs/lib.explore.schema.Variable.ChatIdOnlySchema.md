[frontend](../wiki/packages) / [lib/explore/schema](../wiki/lib.explore.schema) / ChatIdOnlySchema

# Variable: ChatIdOnlySchema

> `const` **ChatIdOnlySchema**: `ZodObject`\<\{ `chatId`: `ZodString`; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/explore/schema.ts:140](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/schema.ts#L140)

Schema for identifying a chat session.

## Remarks

This schema is used to validate the structure of a request that includes only the chat ID,
which is necessary for fetching the user profile from cache.

## Param

The unique identifier for the chat session.
