[frontend](../wiki/packages) / explore.tools.mockRag

# explore.tools.mockRag

## Remarks

This module serves as an entry point for the mockRag functionality within the explore tools of the application.
It re-exports all exports from the `mockRag` module, allowing for easy access to the mockRag features.

The mockRag functionality is designed to provide a simulated environment for testing and development purposes.
It allows developers to create mock data and interactions that mimic real-world scenarios without the need for
actual backend services.

This module is particularly useful in frontend development where quick iterations and testing are required
without relying on external systems.

## Example

```ts
// Importing everything from the mockRag module
import * as MockRag from 'apps/frontend/src/lib/explore/tools/mockRag';

// Using a function from the mockRag module
const mockData = MockRag.createMockData();
console.log(mockData);
```

## See

./mockRag for detailed documentation on the functions and types provided by the mockRag module.

## References

### mockRagGraphSearchTool

Re-exports [mockRagGraphSearchTool](../wiki/lib.explore.tools.mockRag.mockRag.Variable.mockRagGraphSearchTool)
