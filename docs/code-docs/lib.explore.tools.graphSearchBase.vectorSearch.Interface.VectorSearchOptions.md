[frontend](../wiki/packages) / [lib/explore/tools/graphSearchBase/vectorSearch](../wiki/lib.explore.tools.graphSearchBase.vectorSearch) / VectorSearchOptions

# Interface: VectorSearchOptions

Defined in: [lib/explore/tools/graphSearchBase/vectorSearch.ts:19](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/vectorSearch.ts#L19)

Options for configuring vector search behavior.

## Properties

### dateRange?

> `optional` **dateRange**: `object`

Defined in: [lib/explore/tools/graphSearchBase/vectorSearch.ts:36](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/vectorSearch.ts#L36)

Date range for filtering results.

#### end

> **end**: `string`

End date in ISO format.

#### start

> **start**: `string`

Start date in ISO format.

#### Default

```ts
undefined
```

***

### includeCode?

> `optional` **includeCode**: `boolean`

Defined in: [lib/explore/tools/graphSearchBase/vectorSearch.ts:24](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/vectorSearch.ts#L24)

If true, include code snippets in the search results.

#### Default

```ts
false
```

***

### minComplexity?

> `optional` **minComplexity**: `number`

Defined in: [lib/explore/tools/graphSearchBase/vectorSearch.ts:30](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/vectorSearch.ts#L30)

Minimum complexity level for the results.

#### Default

```ts
undefined
```

***

### technologies?

> `optional` **technologies**: `string`[]

Defined in: [lib/explore/tools/graphSearchBase/vectorSearch.ts:47](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/vectorSearch.ts#L47)

List of technologies to filter results.

#### Default

```ts
undefined
```
