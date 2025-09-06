[frontend](../wiki/packages) / [lib/explore/maps](../wiki/lib.explore.maps) / DETERMINISTIC\_TOOL\_MAP

# Variable: DETERMINISTIC\_TOOL\_MAP

> `const` **DETERMINISTIC\_TOOL\_MAP**: `Record`\<[`DeterministicAgentTrigger`](../wiki/lib.explore.constants.Enumeration.DeterministicAgentTrigger), [`Tool`](../wiki/lib.explore.types.Interface.Tool)\>

Defined in: [apps/frontend/src/lib/explore/maps.ts:101](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/maps.ts#L101)

A mapping of deterministic tools triggered by specific agent actions.

## Constant

## Remarks

This map associates deterministic triggers with their corresponding tools, such as:
- `ABORT`: Triggers the final answer tool.
- `RAG_GRAPH_SEARCH`: Triggers the RAG graph search tool.
