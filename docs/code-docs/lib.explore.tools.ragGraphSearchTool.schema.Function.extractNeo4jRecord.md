[frontend](../wiki/packages) / [lib/explore/tools/ragGraphSearchTool/schema](../wiki/lib.explore.tools.ragGraphSearchTool.schema) / extractNeo4jRecord

# Function: extractNeo4jRecord()

> **extractNeo4jRecord**(`record`): `object`

Defined in: [apps/frontend/src/lib/explore/tools/ragGraphSearchTool/schema.ts:44](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/schema.ts#L44)

Extracts and validates a Neo4j record into a structured object.

## Parameters

### record

`unknown`

The raw Neo4j record to be extracted. It is expected to have a `get` method.

## Returns

`object`

An object conforming to the defined schema.

### achievements?

> `optional` **achievements**: `null` \| `string`[]

### codeSnippets?

> `optional` **codeSnippets**: `null` \| `unknown`[]

### company?

> `optional` **company**: `null` \| `string`

### completedDate

> **completedDate**: `string`

### complexity

> **complexity**: `number`

### description

> **description**: `string`

### fileCount

> **fileCount**: `number`

### githubUrl?

> `optional` **githubUrl**: `null` \| `string`

### id

> **id**: `string`

### impact?

> `optional` **impact**: `null` \| `string`

### liveUrl?

> `optional` **liveUrl**: `null` \| `string`

### patterns

> **patterns**: `string`[]

### position?

> `optional` **position**: `null` \| `string`

### resultType?

> `optional` **resultType**: `null` \| `string`

### role

> **role**: `string`

### score

> **score**: `number`

### skills

> **skills**: `string`[]

### technologies

> **technologies**: `string`[]

### title

> **title**: `string`

## Throws

If the record does not conform to the expected structure, a validation error will be thrown.

## Example

```ts
const record = neo4jRecord.get("someKey");
const result = extractNeo4jRecord(record);
console.log(result);
```
