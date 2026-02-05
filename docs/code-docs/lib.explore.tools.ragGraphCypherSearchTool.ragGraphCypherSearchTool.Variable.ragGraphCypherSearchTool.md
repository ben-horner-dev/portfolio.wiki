[frontend](../wiki/packages) / [lib/explore/tools/ragGraphCypherSearchTool/ragGraphCypherSearchTool](../wiki/lib.explore.tools.ragGraphCypherSearchTool.ragGraphCypherSearchTool) / ragGraphCypherSearchTool

# Variable: ragGraphCypherSearchTool

> `const` **ragGraphCypherSearchTool**: `StructuredToolInterface`\<`ToolInputSchemaBase`, `any`, `any`\>

Defined in: [lib/explore/tools/ragGraphCypherSearchTool/ragGraphCypherSearchTool.ts:101](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/ragGraphCypherSearchTool/ragGraphCypherSearchTool.ts#L101)

The RagGraphCypherSearchTool is an instance of a graph search tool created using the
configuration defined above. It provides an interface for executing Cypher queries
and retrieving results based on the specified parameters.

## Returns

A configured graph search tool that can be utilized for executing searches.

## Example

```ts
const searchTool = ragGraphCypherSearchTool;
const results = await searchTool.execute({ cypherKey: "myStrategy", query: "MATCH (n) RETURN n", topK: 5 });
console.log(results); // Outputs the search results based on the executed query
```
