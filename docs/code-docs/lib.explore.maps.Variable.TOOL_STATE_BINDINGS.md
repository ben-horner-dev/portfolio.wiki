[frontend](../wiki/packages) / [lib/explore/maps](../wiki/lib.explore.maps) / TOOL\_STATE\_BINDINGS

# Variable: TOOL\_STATE\_BINDINGS

> `const` **TOOL\_STATE\_BINDINGS**: `Record`\<`string`, [`ToolStateBinding`](../wiki/lib.explore.types.Interface.ToolStateBinding)\>

Defined in: [apps/frontend/src/lib/explore/maps.ts:117](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/maps.ts#L117)

A mapping of tool state bindings, defining the state fields required for specific tools.

## Constant

## Remarks

This map specifies the state fields that are necessary for the `rag_graph_search` tool, including:
- `TOP_K`: The number of top results to retrieve.
- `EMBEDDING_MODEL_NAME`: The name of the embedding model to use.
- `INDEX_NAME`: The name of the index for searching.
- `CHAT_ID`: The identifier for the chat session.
