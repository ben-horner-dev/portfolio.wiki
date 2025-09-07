[frontend](../wiki/packages) / TypingIndicator

# TypingIndicator

## Remarks

The `TypingIndicator` component is a visual representation that indicates when a user is typing a message in a chat interface.
It enhances user experience by providing feedback that the chat is active and that a response is being generated.

This component checks if the provided message content is empty, and if so, it displays a typing animation using bouncing dots.

## Param

The properties for the TypingIndicator component.

## Param

The chat message object containing the content to determine if the typing indicator should be displayed.

## Throws

Will not throw any errors as this component is primarily for rendering UI based on the provided props.

## Example

```ts
// Example usage of TypingIndicator component
import { TypingIndicator } from './TypingIndicator';
import type { ChatMessage } from "@/lib/explore/types";

const message: ChatMessage = { content: '' }; // Represents a typing state

function Chat() {
    return (
        <div>
            <TypingIndicator message={message} />
        </div>
    );
}
```

## Important

Considerations:
- Ensure that the `message` prop is always provided and conforms to the `ChatMessage` type to avoid rendering issues.
- The typing indicator will only be displayed when the `content` property of the `message` is an empty string.
- This component relies on CSS classes for styling and animations; ensure that the necessary styles are included in your project.

## Functions

- [TypingIndicator](../wiki/TypingIndicator.Function.TypingIndicator)
