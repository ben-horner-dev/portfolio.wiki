[frontend](../wiki/packages) / MessageWrapper

# MessageWrapper

## Remarks

The `MessageWrapper` component is a React functional component that serves as a wrapper for displaying messages in a chat interface.
It visually differentiates messages sent by the user from those sent by others, providing a user-friendly experience.

This component is styled to resemble a terminal interface, with animations and responsive design considerations.

## Param

The properties for the MessageWrapper component.

## Param

A flag indicating whether the message is sent by the user.
If true, the message will be aligned to the right; otherwise, it will be aligned to the left.

## Param

The content to be displayed inside the message wrapper.
This can be any valid React node, including strings, JSX elements, or other components.

## Throws

Throws an error if the `children` prop is not provided, as it is required for rendering the message content.

## Examples

```ts
// Example usage of the MessageWrapper component
import { MessageWrapper } from './messageWrapper';

function ChatMessage() {
  return (
    <MessageWrapper isUser={true}>
      Hello, how are you?
    </MessageWrapper>
  );
}
```

```ts
// Example of a message from another user
import { MessageWrapper } from './messageWrapper';

function OtherUserMessage() {
  return (
    <MessageWrapper isUser={false}>
      I'm doing well, thank you!
    </MessageWrapper>
  );
}
```

## Functions

- [MessageWrapper](../wiki/MessageWrapper.Function.MessageWrapper)
