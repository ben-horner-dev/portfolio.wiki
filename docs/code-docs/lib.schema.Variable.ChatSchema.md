[frontend](../wiki/packages) / [lib/schema](../wiki/lib.schema) / ChatSchema

# Variable: ChatSchema

> `const` **ChatSchema**: `ZodObject`\<\{ `header`: `ZodObject`\<\{ `subtitle`: `ZodString`; `title`: `ZodString`; \}, `$strip`\>; `input`: `ZodObject`\<\{ `placeholder`: `ZodObject`\<\{ `default`: `ZodString`; `typing`: `ZodString`; \}, `$strip`\>; `sendButton`: `ZodObject`\<\{ `text`: `ZodString`; \}, `$strip`\>; \}, `$strip`\>; `messages`: `ZodObject`\<\{ `initial`: `ZodObject`\<\{ `id`: `ZodString`; `quickReplies`: `ZodArray`\<`ZodString`\>; `text`: `ZodString`; \}, `$strip`\>; `placeholder`: `ZodObject`\<\{ `quickReplies`: `ZodArray`\<`ZodString`\>; `text`: `ZodString`; \}, `$strip`\>; \}, `$strip`\>; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/schema.ts:71](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/schema.ts#L71)

## Schema

ChatSchema

## Remarks

Combines the chat header, input, and messages schemas into a single schema for the chat component.
