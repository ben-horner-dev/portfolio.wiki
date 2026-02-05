[frontend](../wiki/packages) / [lib/explore/tools/graphSearchBase/schema](../wiki/lib.explore.tools.graphSearchBase.schema) / extractNeo4jRecord

# Function: extractNeo4jRecord()

> **extractNeo4jRecord**(`record`, `matchType`): `object`

Defined in: [lib/explore/tools/graphSearchBase/schema.ts:136](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/schema.ts#L136)

Extracts and validates a Neo4j record based on the provided schema.
This function takes a raw record object, extracts the relevant fields,
and returns a structured object that conforms to the Neo4jRecordExtractorSchema.

## Parameters

### record

`unknown`

The raw record object from Neo4j. Must have a `get` method to access fields.

### matchType

The type of match for the record. Can be "semantic", "graph", "hybrid", or "template".

`"template"` | `"semantic"` | `"graph"` | `"hybrid"`

## Returns

`object`

An object containing the validated and structured record data, including the match type.

### achievements?

> `optional` **achievements**: `string`[] \| `null`

### codeSnippets?

> `optional` **codeSnippets**: `unknown`[] \| `null`

### company?

> `optional` **company**: `string` \| `null`

### completedDate

> **completedDate**: `string`

### complexity

> **complexity**: `number` \| `null`

### description

> **description**: `string`

### fileCount

> **fileCount**: `number` \| `null`

### githubUrl?

> `optional` **githubUrl**: `string` \| `null`

### id

> **id**: `string`

### impact?

> `optional` **impact**: `string` \| `null`

### liveUrl?

> `optional` **liveUrl**: `string` \| `null`

### matchType

> **matchType**: `"template"` \| `"semantic"` \| `"graph"` \| `"hybrid"`

### patterns

> **patterns**: `string`[]

### position?

> `optional` **position**: `string` \| `null`

### resultType

> **resultType**: `string`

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

If the record does not conform to the Neo4jRecordExtractorSchema.

## Example

```ts
const record = {
  get: (key) => {
    const data = {
      id: "1",
      title: "Example",
      description: "An example record",
      // other fields...
    };
    return data[key];
  }
};
const extractedRecord = extractNeo4jRecord(record, "graph");
console.log(extractedRecord); // Outputs the structured record
```
