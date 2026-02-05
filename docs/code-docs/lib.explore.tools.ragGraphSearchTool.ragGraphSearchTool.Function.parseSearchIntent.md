[frontend](../wiki/packages) / [lib/explore/tools/ragGraphSearchTool/ragGraphSearchTool](../wiki/lib.explore.tools.ragGraphSearchTool.ragGraphSearchTool) / parseSearchIntent

# Function: parseSearchIntent()

> **parseSearchIntent**(`query`): [`CypherStrategyKey`](../wiki/lib.explore.tools.graphSearchBase.cypherStrategies.Enumeration.CypherStrategyKey)

Defined in: [lib/explore/tools/ragGraphSearchTool/ragGraphSearchTool.ts:48](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/ragGraphSearchTool/ragGraphSearchTool.ts#L48)

Parses the search intent from a given query string and determines the corresponding Cypher strategy key.

This function analyzes the input query for specific keywords related to various categories such as employment,
achievements, education, leadership, technology, skills, patterns, and code. It returns a CypherStrategyKey
that indicates the type of search to be performed.

## Parameters

### query

`string`

The search query string input by the user.

## Returns

[`CypherStrategyKey`](../wiki/lib.explore.tools.graphSearchBase.cypherStrategies.Enumeration.CypherStrategyKey)

The corresponding CypherStrategyKey based on the keywords found in the query.

## Throws

Throws an error if the query is empty or invalid.

## Examples

```ts
const intent = parseSearchIntent("Looking for employment opportunities in software development.");
console.log(intent); // Outputs: CypherStrategyKey.EMPLOYMENT
```

```ts
const intent = parseSearchIntent("I achieved a leadership role in my last job.");
console.log(intent); // Outputs: CypherStrategyKey.LEADERSHIP
```
