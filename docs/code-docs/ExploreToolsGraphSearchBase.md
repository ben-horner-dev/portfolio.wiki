[frontend](../wiki/packages) / ExploreToolsGraphSearchBase

# ExploreToolsGraphSearchBase

## Remarks

This module serves as an entry point for various functionalities related to graph search operations.
It aggregates and re-exports components from several sub-modules, allowing for a streamlined import
experience when utilizing graph search tools in the application.

The modules included in this export are:
- Cypher strategies for query formulation
- Factory methods for creating graph search instances
- Schema definitions for graph structures
- Type definitions for TypeScript support
- Utility functions for common operations
- Vector search algorithms for enhanced search capabilities

This modular approach promotes code reusability and maintainability, enabling developers to
easily access the necessary components for implementing graph search features.

## Example

```ts
// Importing the entire graph search base module
import * as GraphSearch from 'path/to/explore/tools/graphSearchBase';

// Using a specific utility function from the module
const result = GraphSearch.someUtilityFunction(args);

// Creating a new graph search instance using the factory
const searchInstance = GraphSearch.createGraphSearchInstance(config);
```

## Throws

Throws an error if the sub-modules fail to load or are not properly defined.

## See

 - ./cypherStrategies for query strategies.
 - ./factory for instance creation methods.
 - ./schema for graph structure definitions.
 - ./types for TypeScript type definitions.
 - ./utils for utility functions.
 - ./vectorSearch for vector search algorithms.

## References

### buildRerankDocument

Re-exports [buildRerankDocument](../wiki/lib.explore.tools.graphSearchBase.utils.Function.buildRerankDocument)

***

### createGraphRagTool

Re-exports [createGraphRagTool](../wiki/lib.explore.tools.graphSearchBase.factory.Function.createGraphRagTool)

***

### createNeo4jSession

Re-exports [createNeo4jSession](../wiki/lib.explore.tools.graphSearchBase.utils.Function.createNeo4jSession)

***

### CYPHER\_STRATEGIES

Re-exports [CYPHER_STRATEGIES](../wiki/lib.explore.tools.graphSearchBase.cypherStrategies.Variable.CYPHER_STRATEGIES)

***

### CypherSelection

Re-exports [CypherSelection](../wiki/lib.explore.tools.graphSearchBase.factory.Interface.CypherSelection)

***

### CypherStrategy

Re-exports [CypherStrategy](../wiki/lib.explore.tools.graphSearchBase.cypherStrategies.Interface.CypherStrategy)

***

### CypherStrategyKey

Re-exports [CypherStrategyKey](../wiki/lib.explore.tools.graphSearchBase.cypherStrategies.Enumeration.CypherStrategyKey)

***

### embedQuery

Re-exports [embedQuery](../wiki/lib.explore.tools.graphSearchBase.vectorSearch.Function.embedQuery)

***

### executeGraphRagSearch

Re-exports [executeGraphRagSearch](../wiki/lib.explore.tools.graphSearchBase.factory.Function.executeGraphRagSearch)

***

### executeQuery

Re-exports [executeQuery](../wiki/lib.explore.tools.graphSearchBase.utils.Function.executeQuery)

***

### extractNeo4jRecord

Re-exports [extractNeo4jRecord](../wiki/lib.explore.tools.graphSearchBase.schema.Function.extractNeo4jRecord)

***

### generateStrategyDescription

Re-exports [generateStrategyDescription](../wiki/lib.explore.tools.graphSearchBase.cypherStrategies.Function.generateStrategyDescription)

***

### getCypherStrategy

Re-exports [getCypherStrategy](../wiki/lib.explore.tools.graphSearchBase.cypherStrategies.Function.getCypherStrategy)

***

### GraphRagToolConfig

Re-exports [GraphRagToolConfig](../wiki/lib.explore.tools.graphSearchBase.factory.Interface.GraphRagToolConfig)

***

### GraphSearchResponse

Re-exports [GraphSearchResponse](../wiki/lib.explore.tools.graphSearchBase.types.Interface.GraphSearchResponse)

***

### GraphSearchResult

Re-exports [GraphSearchResult](../wiki/lib.explore.tools.graphSearchBase.types.Interface.GraphSearchResult)

***

### mergeSearchResults

Re-exports [mergeSearchResults](../wiki/lib.explore.tools.graphSearchBase.vectorSearch.Function.mergeSearchResults)

***

### Neo4jRecordExtractorSchema

Re-exports [Neo4jRecordExtractorSchema](../wiki/lib.explore.tools.graphSearchBase.schema.Variable.Neo4jRecordExtractorSchema)

***

### performVectorSearch

Re-exports [performVectorSearch](../wiki/lib.explore.tools.graphSearchBase.vectorSearch.Function.performVectorSearch)

***

### RerankOptions

Re-exports [RerankOptions](../wiki/lib.explore.tools.graphSearchBase.types.Interface.RerankOptions)

***

### rerankResults

Re-exports [rerankResults](../wiki/lib.explore.tools.graphSearchBase.utils.Function.rerankResults)

***

### VectorSearchOptions

Re-exports [VectorSearchOptions](../wiki/lib.explore.tools.graphSearchBase.vectorSearch.Interface.VectorSearchOptions)
