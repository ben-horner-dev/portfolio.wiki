[frontend](../wiki/packages) / [MessageWrapper](../wiki/MessageWrapper) / MessageWrapper

# Function: MessageWrapper()

> **MessageWrapper**(`props`): `Element`

Defined in: [apps/frontend/src/components/molecules/message/messageWrapper.tsx:65](https://github.com/benhorner-dev/portfolio/blob/b70adbd0d7fa7fcbd274964f287a4827077e5e47/apps/frontend/src/components/molecules/message/messageWrapper.tsx#L65)

A functional component that wraps message content in a styled container.
It adjusts the layout and appearance based on the sender of the message.

## Parameters

### props

`MessageProps`

The properties for the message wrapper.

## Returns

`Element`

A styled message wrapper component.

## Throws

Throws an error if the `children` prop is not provided.

## Examples

```ts
// Example usage of MessageWrapper
import { MessageWrapper } from './messageWrapper';

function ChatMessage() {
    return (
        <MessageWrapper isUser={true}>
            Hello! How are you?
        </MessageWrapper>
    );
}
```

```ts
// Example usage for a message from another participant
import { MessageWrapper } from './messageWrapper';

function ChatMessage() {
    return (
        <MessageWrapper isUser={false}>
            I'm doing well, thank you!
        </MessageWrapper>
    );
}
```

## Remarks

Important considerations:
- Ensure that the `isUser` prop is a boolean value to avoid unexpected behavior.
- The `children` prop must be provided; otherwise, the component may not render correctly.
- The component uses Tailwind CSS classes for styling, so ensure that Tailwind is properly configured in your project.
