[frontend](../wiki/packages) / TypingIndicator

# TypingIndicator

## Remarks

This module exports the typing indicator component, which is used to visually indicate that a user is currently typing.
It enhances user experience by providing feedback during interactions, particularly in chat applications or collaborative environments.

The typing indicator can be integrated into various components to show real-time typing status of users.

## Example

```ts
import { TypingIndicator } from 'path/to/typingIndicator';

function ChatComponent() {
    return (
        <div>
            <TypingIndicator isTyping={true} />
        </div>
    );
}
```

## Throws

Throws an error if the typing indicator fails to render properly.

## See

[TypingIndicator](../wiki/components.molecules.typingIndicator.typingIndicator.Function.TypingIndicator) for more details on the component's props and usage.

## References

### TypingIndicator

Re-exports [TypingIndicator](../wiki/components.molecules.typingIndicator.typingIndicator.Function.TypingIndicator)
