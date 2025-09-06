[frontend](../wiki/packages) / [lib/explore/maps](../wiki/lib.explore.maps) / DEFAULT\_TOOL\_MAP

# Variable: DEFAULT\_TOOL\_MAP

> `const` **DEFAULT\_TOOL\_MAP**: `Record`\<[`ToolName`](../wiki/lib.explore.types.TypeAlias.ToolName), [`Tool`](../wiki/lib.explore.types.Interface.Tool)\>

Defined in: [apps/frontend/src/lib/explore/maps.ts:86](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/maps.ts#L86)

A mapping of default tools used in the exploration feature.

## Constant

## Remarks

This map allows for easy access to various tools, including:
- `final_answer`: Tool for generating final answers.
- `rag_graph_search`: Tool for searching within a RAG (Retrieval-Augmented Generation) graph.
- `mock_rag_graph_search`: A mock implementation of the RAG graph search tool for testing.
