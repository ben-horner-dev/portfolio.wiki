[frontend](../wiki/packages) / [lib/explore/tools/ragGraphSearchTool/schema](../wiki/lib.explore.tools.ragGraphSearchTool.schema) / DocumentForRerankSchema

# Variable: DocumentForRerankSchema

> `const` **DocumentForRerankSchema**: `ZodObject`\<\{ `completedDate`: `ZodString`; `complexity`: `ZodString`; `description`: `ZodString`; `impact`: `ZodOptional`\<`ZodNullable`\<`ZodString`\>\>; `matchType`: `ZodEnum`\<\{ `graph`: `"graph"`; `hybrid`: `"hybrid"`; `semantic`: `"semantic"`; \}\>; `patterns`: `ZodString`; `role`: `ZodString`; `skills`: `ZodString`; `technologies`: `ZodString`; `title`: `ZodString`; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/schema.ts:175](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/schema.ts#L175)
