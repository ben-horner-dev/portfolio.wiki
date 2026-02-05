[frontend](../wiki/packages) / [lib/explore/tools/graphSearchBase/schema](../wiki/lib.explore.tools.graphSearchBase.schema) / Neo4jRecordExtractorSchema

# Variable: Neo4jRecordExtractorSchema

> `const` **Neo4jRecordExtractorSchema**: `ZodObject`\<\{ `achievements`: `ZodOptional`\<`ZodNullable`\<`ZodArray`\<`ZodString`\>\>\>; `codeSnippets`: `ZodOptional`\<`ZodNullable`\<`ZodArray`\<`ZodUnknown`\>\>\>; `company`: `ZodOptional`\<`ZodNullable`\<`ZodString`\>\>; `completedDate`: `ZodPipe`\<`ZodNullable`\<`ZodUnknown`\>, `ZodTransform`\<`string`, `unknown`\>\>; `complexity`: `ZodPipe`\<`ZodNullable`\<`ZodUnknown`\>, `ZodTransform`\<`number` \| `null`, `unknown`\>\>; `description`: `ZodPipe`\<`ZodNullable`\<`ZodString`\>, `ZodTransform`\<`string`, `string` \| `null`\>\>; `fileCount`: `ZodPipe`\<`ZodNullable`\<`ZodUnknown`\>, `ZodTransform`\<`number` \| `null`, `unknown`\>\>; `githubUrl`: `ZodOptional`\<`ZodNullable`\<`ZodString`\>\>; `id`: `ZodPipe`\<`ZodNullable`\<`ZodString`\>, `ZodTransform`\<`string`, `string` \| `null`\>\>; `impact`: `ZodOptional`\<`ZodNullable`\<`ZodString`\>\>; `liveUrl`: `ZodOptional`\<`ZodNullable`\<`ZodString`\>\>; `patterns`: `ZodPipe`\<`ZodNullable`\<`ZodArray`\<`ZodString`\>\>, `ZodTransform`\<`string`[], `string`[] \| `null`\>\>; `position`: `ZodOptional`\<`ZodNullable`\<`ZodString`\>\>; `resultType`: `ZodPipe`\<`ZodNullable`\<`ZodString`\>, `ZodTransform`\<`string`, `string` \| `null`\>\>; `role`: `ZodPipe`\<`ZodNullable`\<`ZodString`\>, `ZodTransform`\<`string`, `string` \| `null`\>\>; `score`: `ZodPipe`\<`ZodNullable`\<`ZodUnknown`\>, `ZodTransform`\<`number`, `unknown`\>\>; `skills`: `ZodPipe`\<`ZodNullable`\<`ZodArray`\<`ZodString`\>\>, `ZodTransform`\<`string`[], `string`[] \| `null`\>\>; `technologies`: `ZodPipe`\<`ZodNullable`\<`ZodArray`\<`ZodString`\>\>, `ZodTransform`\<`string`[], `string`[] \| `null`\>\>; `title`: `ZodPipe`\<`ZodNullable`\<`ZodString`\>, `ZodTransform`\<`string`, `string` \| `null`\>\>; \}, `$strip`\>

Defined in: [lib/explore/tools/graphSearchBase/schema.ts:47](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/schema.ts#L47)

Schema for extracting and validating Neo4j records using Zod.
This schema defines the expected structure of a Neo4j record and includes
transformations for nullable fields and default values.

## Example

```ts
const validRecord = Neo4jRecordExtractorSchema.parse({
  id: "123",
  title: "Sample Title",
  description: "Sample Description",
  // other fields...
});
```
