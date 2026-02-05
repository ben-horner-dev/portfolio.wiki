[frontend](../wiki/packages) / [ChatMessagesWrapper](../wiki/ChatMessagesWrapper) / ChatMessagesWrapper

# Function: ChatMessagesWrapper()

> **ChatMessagesWrapper**(`props`): `Element`

Defined in: [components/molecules/chatMessagesWrapper/chatMessagesWrapper.tsx:89](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/molecules/chatMessagesWrapper/chatMessagesWrapper.tsx#L89)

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
// Usage with scroll event handling
import { ChatMessagesWrapper } from './ChatMessagesWrapper';

function Chat() {
  const messagesRef = React.useRef<HTMLDivElement | null>(null);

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

- The `messagesContainerRef` prop is optional but can be useful for
  accessing the DOM element directly, especially for implementing
  features like auto-scrolling to the latest message.
- The `onScroll` prop allows for additional functionality to be added
  when the user scrolls through the messages, such as loading more
  messages or tracking scroll position.
- Ensure that the `children` prop is always provided to avoid
  rendering issues. If no children are passed, the component will
  still render but may not display any content.
