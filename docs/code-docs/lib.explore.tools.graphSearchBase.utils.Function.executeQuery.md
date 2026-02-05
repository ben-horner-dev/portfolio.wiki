[frontend](../wiki/packages) / [lib/explore/tools/graphSearchBase/utils](../wiki/lib.explore.tools.graphSearchBase.utils) / executeQuery

# Function: executeQuery()

> **executeQuery**(`session`, `cypher`, `params`, `matchType`): `Promise`\<[`GraphSearchResult`](../wiki/lib.explore.tools.graphSearchBase.types.Interface.GraphSearchResult)[]\>

Defined in: [lib/explore/tools/graphSearchBase/utils.ts:24](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/utils.ts#L24)

## Parameters

### session

`Session`

### cypher

`string`

### params

`Record`\<`string`, `unknown`\>

### matchType

`"template"` | `"semantic"` | `"graph"` | `"hybrid"`

## Returns

`Promise`\<[`GraphSearchResult`](../wiki/lib.explore.tools.graphSearchBase.types.Interface.GraphSearchResult)[]\>
