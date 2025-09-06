[frontend](../wiki/packages) / [ChatMessagesWrapper](../wiki/ChatMessagesWrapper) / ChatMessagesWrapper

# Function: ChatMessagesWrapper()

> **ChatMessagesWrapper**(`props`): `Element`

Defined in: [apps/frontend/src/components/molecules/chatMessagesWrapper/chatMessagesWrapper.tsx:66](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/components/molecules/chatMessagesWrapper/chatMessagesWrapper.tsx#L66)

A functional component that wraps chat messages in a scrollable container.

## Parameters

### props

`ChatMessagesWrapperProps` & `object`

The properties for the ChatMessagesWrapper component.

## Returns

`Element`

A JSX element representing the chat messages container.

## Throws

Throws an error if the `onScroll` prop is not a function when provided.

## Example

```ts
// Example usage of ChatMessagesWrapper
import { ChatMessagesWrapper } from './ChatMessagesWrapper';

function Chat() {
    const messagesRef = useRef<HTMLDivElement>(null);

    const handleScroll = () => {
        console.log('Scrolled!');
    };

    return (
        <ChatMessagesWrapper messagesContainerRef={messagesRef} onScroll={handleScroll}>
            <div>Message 1</div>
            <div>Message 2</div>
            <div>Message 3</div>
        </ChatMessagesWrapper>
    );
}
```

## Remarks

- The `onScroll` prop is optional. If provided, it must be a function. If not a function, an error will be thrown.
- The component applies a fixed height and overflow properties to ensure that the chat messages can be scrolled
  if they exceed the height of the container.
- Ensure that the `messagesContainerRef` is properly assigned to a ref created using `React.useRef` to
  avoid null reference issues.
