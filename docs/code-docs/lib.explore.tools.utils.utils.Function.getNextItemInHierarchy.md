[frontend](../wiki/packages) / [lib/explore/tools/utils/utils](../wiki/lib.explore.tools.utils.utils) / getNextItemInHierarchy

# Function: getNextItemInHierarchy()

> **getNextItemInHierarchy**\<`T`\>(`currentStage`, `itemHierarchy`): `null` \| `T`

Defined in: [apps/frontend/src/lib/explore/tools/utils/utils.ts:32](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/utils/utils.ts#L32)

Retrieves the next item in a given hierarchy based on the current stage.

This function is useful for navigating through a list of items where each item represents a stage
in a process or hierarchy. If the current stage is the last item or does not exist in the hierarchy,
the function will return null.

## Type Parameters

### T

`T`

## Parameters

### currentStage

`T`

The current item in the hierarchy from which to find the next item.

### itemHierarchy

`T`[]

An array representing the hierarchy of items.

## Returns

`null` \| `T`

The next item in the hierarchy or null if there is no next item.

## Throws

Will not throw any errors.

## Examples

```ts
const stages = ['start', 'middle', 'end'];
const nextStage = getNextItemInHierarchy('middle', stages);
console.log(nextStage); // Output: 'end'
```

```ts
const stages = ['start', 'middle', 'end'];
const nextStage = getNextItemInHierarchy('end', stages);
console.log(nextStage); // Output: null
```
