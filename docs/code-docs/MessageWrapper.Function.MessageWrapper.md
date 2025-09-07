[frontend](../wiki/packages) / [MessageWrapper](../wiki/MessageWrapper) / MessageWrapper

# Function: MessageWrapper()

> **MessageWrapper**(`props`): `Element`

Defined in: [apps/frontend/src/components/molecules/message/messageWrapper.tsx:62](https://github.com/benhorner-dev/portfolio/blob/c7bb81944d2f63d8ad1aa8f87d06448057334375/apps/frontend/src/components/molecules/message/messageWrapper.tsx#L62)

A functional component that wraps a message in a styled container.

## Parameters

### props

`MessageProps`

The properties for the component.

## Returns

`Element`

A styled message container.

## Throws

Throws an error if the `children` prop is not provided.

## Example

```ts
// Example usage of MessageWrapper component
import { MessageWrapper } from './messageWrapper';

function Chat() {
    return (
        <div>
            <MessageWrapper isUser={true}>
                Hello, how are you?
            </MessageWrapper>
            <MessageWrapper isUser={false}>
                I'm good, thank you!
            </MessageWrapper>
        </div>
    );
}
```

## Remarks

Important considerations:
- Ensure that the `isUser` prop is a boolean value. Passing any other type may lead to unexpected behavior.
- The `children` prop must be provided; otherwise, an error will be thrown. This is essential for rendering the message content.
- The component uses Tailwind CSS classes for styling, so ensure that Tailwind is properly configured in your project.
