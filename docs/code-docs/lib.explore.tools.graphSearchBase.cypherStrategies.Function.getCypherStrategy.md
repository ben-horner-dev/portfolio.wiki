[frontend](../wiki/packages) / [lib/explore/tools/graphSearchBase/cypherStrategies](../wiki/lib.explore.tools.graphSearchBase.cypherStrategies) / getCypherStrategy

# Function: getCypherStrategy()

> **getCypherStrategy**(`key`): [`CypherStrategy`](../wiki/lib.explore.tools.graphSearchBase.cypherStrategies.Interface.CypherStrategy)

Defined in: [lib/explore/tools/graphSearchBase/cypherStrategies.ts:355](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/explore/tools/graphSearchBase/cypherStrategies.ts#L355)

Retrieves a Cypher strategy based on the provided key.
 getCypherStrategy

## Parameters

### key

[`CypherStrategyKey`](../wiki/lib.explore.tools.graphSearchBase.cypherStrategies.Enumeration.CypherStrategyKey)

The key of the desired Cypher strategy.

## Returns

[`CypherStrategy`](../wiki/lib.explore.tools.graphSearchBase.cypherStrategies.Interface.CypherStrategy)

The Cypher strategy associated with the provided key.

## Throws

Throws an error if the key does not correspond to a valid strategy.

## Example

```ts
const technologyStrategy = getCypherStrategy(CypherStrategyKey.TECHNOLOGY);
console.log(technologyStrategy.description); // Outputs the description of the technology strategy.
```
