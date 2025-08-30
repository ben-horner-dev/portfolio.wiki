[frontend](../wiki/packages) / [lib/schema](../wiki/lib.schema) / ChatMessagesSchema

# Variable: ChatMessagesSchema

> `const` **ChatMessagesSchema**: `ZodObject`\<\{ `initial`: `ZodObject`\<\{ `id`: `ZodString`; `quickReplies`: `ZodArray`\<`ZodString`\>; `text`: `ZodString`; \}, `$strip`\>; `placeholder`: `ZodObject`\<\{ `quickReplies`: `ZodArray`\<`ZodString`\>; `text`: `ZodString`; \}, `$strip`\>; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/schema.ts:44](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/schema.ts#L44)

## Schema

ChatMessagesSchema

## Remarks

Represents the schema for chat messages, including an initial message structure and a placeholder for when no messages are present.
