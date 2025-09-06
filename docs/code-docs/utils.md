[frontend](../wiki/packages) / utils

# utils

## Remarks

This module serves as a central export point for utility functions
used throughout the application. It aggregates and re-exports
utility functions from various utility files, allowing for
cleaner imports in other parts of the application.

The utilities provided in this module are designed to assist
with common tasks, such as data manipulation, formatting,
and other helper functions that enhance code reusability
and maintainability.

## Example

```ts
// Importing all utility functions from this module
import { utilityFunction1, utilityFunction2 } from './utils';

// Using a utility function
const result = utilityFunction1(someInput);
console.log(result);
```

## Throws

Throws an error if the utility functions
cannot be imported correctly due to file structure issues.
Ensure that the file paths are correct and that the utility
files exist in the specified locations.

## References

### addUniqueItems

Re-exports [addUniqueItems](../wiki/lib.explore.tools.utils.utils.Function.addUniqueItems)

***

### getNextItemInHierarchy

Re-exports [getNextItemInHierarchy](../wiki/lib.explore.tools.utils.utils.Function.getNextItemInHierarchy)

***

### getToolConfig

Re-exports [getToolConfig](../wiki/lib.explore.tools.utils.utils.Function.getToolConfig)
