[frontend](../wiki/packages) / [ChatMessagesWrapper](../wiki/ChatMessagesWrapper) / ChatMessagesWrapper

# Function: ChatMessagesWrapper()

> **ChatMessagesWrapper**(`props`): `Element`

Defined in: [apps/frontend/src/components/molecules/chatMessagesWrapper/chatMessagesWrapper.tsx:77](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/components/molecules/chatMessagesWrapper/chatMessagesWrapper.tsx#L77)

Renders a scrollable container for chat messages.

## Parameters

### props

`ChatMessagesWrapperProps` & `object`

The properties for the component.

## Returns

`Element`

A JSX element representing the chat messages wrapper.

## Throws

Throws an error if the children prop is not provided.

## Examples

```ts
// Basic usage of ChatMessagesWrapper
import { ChatMessagesWrapper } from './ChatMessagesWrapper';

function Chat() {
  const messagesRef = React.useRef<HTMLDivElement | null>(null);

  return (
    <ChatMessagesWrapper messagesContainerRef={messagesRef}>
      <div>Message 1</div>
      <div>Message 2</div>
      <div>Message 3</div>
    </ChatMessagesWrapper>
  );
}
```

```ts
// Usage with onScroll callback
function ChatWithScroll() {
  const handleScroll = () => {
    console.log('Scrolled!');
  };

  return (
    <ChatMessagesWrapper onScroll={handleScroll}>
      <div>Message A</div>
      <div>Message B</div>
    </ChatMessagesWrapper>
  );
}
```
