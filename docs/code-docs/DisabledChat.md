[frontend](../wiki/packages) / DisabledChat

# DisabledChat

## Remarks

This module serves as an entry point for the DisabledChat component.
It re-exports everything from the `disabledChat` module, allowing
for a streamlined import process in other parts of the application.

The DisabledChat component is designed to provide a user interface
that indicates the chat functionality is currently disabled. This
can be useful in scenarios where chat features are temporarily
unavailable due to maintenance, user permissions, or other conditions.

Usage of this module allows developers to easily access the
DisabledChat component and its related functionalities without
needing to reference the underlying module directly.

## Example

```ts
import { DisabledChat } from 'components/organisms/disabledChat';

function App() {
  return (
    <div>
      <h1>Welcome to the Chat Application</h1>
      <DisabledChat />
    </div>
  );
}
```

## Throws

Throws an error if the underlying disabledChat module
cannot be found or imported correctly. Ensure that the module exists
and is correctly exported.

## References

### DisabledChat

Re-exports [DisabledChat](../wiki/components.organisms.disabledChat.disabledChat.Function.DisabledChat)
