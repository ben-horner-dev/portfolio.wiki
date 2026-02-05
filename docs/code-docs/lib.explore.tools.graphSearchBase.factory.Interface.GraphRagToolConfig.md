[frontend](../wiki/packages) / [lib/explore/tools/graphSearchBase/factory](../wiki/lib.explore.tools.graphSearchBase.factory) / GraphRagToolConfig

# Interface: GraphRagToolConfig\<TInput\>

Defined in: [lib/explore/tools/graphSearchBase/factory.ts:33](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/factory.ts#L33)

Configuration options for the GraphRagTool.

## Type Parameters

### TInput

`TInput` *extends* `object`

The type of input expected by the tool, which must include a query and an embedding model name.

## Properties

### description

> **description**: `string`

Defined in: [lib/explore/tools/graphSearchBase/factory.ts:39](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/factory.ts#L39)

A description of the tool's functionality.

***

### getTopK()?

> `optional` **getTopK**: (`input`) => `number` \| `undefined`

Defined in: [lib/explore/tools/graphSearchBase/factory.ts:45](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/factory.ts#L45)

An optional function to determine the number of top results to return. Defaults to 10.

#### Parameters

##### input

`TInput`

#### Returns

`number` \| `undefined`

***

### getVectorSearchOptions()?

> `optional` **getVectorSearchOptions**: (`input`) => [`VectorSearchOptions`](../wiki/lib.explore.tools.graphSearchBase.vectorSearch.Interface.VectorSearchOptions) \| `undefined`

Defined in: [lib/explore/tools/graphSearchBase/factory.ts:47](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/factory.ts#L47)

An optional function to get vector search options based on the input.

#### Parameters

##### input

`TInput`

#### Returns

[`VectorSearchOptions`](../wiki/lib.explore.tools.graphSearchBase.vectorSearch.Interface.VectorSearchOptions) \| `undefined`

***

### name

> **name**: `string`

Defined in: [lib/explore/tools/graphSearchBase/factory.ts:37](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/factory.ts#L37)

The name of the tool.

***

### schema

> **schema**: `ZodType`\<`TInput`\>

Defined in: [lib/explore/tools/graphSearchBase/factory.ts:41](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/factory.ts#L41)

A Zod schema for validating the input.

***

### selectCypher()

> **selectCypher**: (`input`) => [`CypherSelection`](../wiki/lib.explore.tools.graphSearchBase.factory.Interface.CypherSelection)

Defined in: [lib/explore/tools/graphSearchBase/factory.ts:43](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/factory.ts#L43)

A function that selects the Cypher query and parameters based on the input.

#### Parameters

##### input

`TInput`

#### Returns

[`CypherSelection`](../wiki/lib.explore.tools.graphSearchBase.factory.Interface.CypherSelection)
