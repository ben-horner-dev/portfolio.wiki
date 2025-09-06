[frontend](../wiki/packages) / [lib/explore/tools/utils/utils](../wiki/lib.explore.tools.utils.utils) / addUniqueItems

# Function: addUniqueItems()

> **addUniqueItems**(`existing`, `newItems?`): `string`[]

Defined in: [apps/frontend/src/lib/explore/tools/utils/utils.ts:99](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/utils/utils.ts#L99)

Adds unique items from a new array to an existing array.

This function is useful for maintaining a list of items while ensuring that duplicates are not added.
If the newItems parameter is not provided, the existing array is returned unchanged.

## Parameters

### existing

`string`[]

An array of existing items.

### newItems?

`string`[]

An optional array of new items to be added.

## Returns

`string`[]

A new array containing the existing items along with any unique new items.

## Examples

```ts
const existingItems = ['apple', 'banana'];
const newItems = ['banana', 'cherry'];
const updatedItems = addUniqueItems(existingItems, newItems);
console.log(updatedItems); // Output: ['apple', 'banana', 'cherry']
```

```ts
const existingItems = ['apple', 'banana'];
const updatedItems = addUniqueItems(existingItems);
console.log(updatedItems); // Output: ['apple', 'banana']
```
