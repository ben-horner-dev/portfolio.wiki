[frontend](../wiki/packages) / ChatMessagesWrapper

# ChatMessagesWrapper

## Remarks

The `ChatMessagesWrapper` component is a React functional component that serves as a container for chat messages.
It provides a scrollable area for displaying messages, allowing for better user experience in chat applications.
This component can be used to wrap any child components that represent chat messages.

## Param

The properties for the ChatMessagesWrapper component.

## Param

The child elements to be rendered inside the chat messages wrapper.

## Param

An optional ref to the messages container div,
which can be used to programmatically access the DOM element for scrolling or other manipulations.

## Param

An optional callback function that is triggered on scroll events within the container.

## Throws

Throws an error if the component fails to render correctly due to invalid props.

## Examples

```ts
// Basic usage of ChatMessagesWrapper
import React, { useRef } from 'react';
import { ChatMessagesWrapper } from './ChatMessagesWrapper';

const ChatComponent = () => {
  const messagesRef = useRef<HTMLDivElement | null>(null);

  return (
    <ChatMessagesWrapper messagesContainerRef={messagesRef}>
      <div>Message 1</div>
      <div>Message 2</div>
      <div>Message 3</div>
    </ChatMessagesWrapper>
  );
};
```

```ts
// Usage with onScroll callback
const ChatComponentWithScroll = () => {
  const messagesRef = useRef<HTMLDivElement | null>(null);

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
};
```

## Functions

- [ChatMessagesWrapper](../wiki/ChatMessagesWrapper.Function.ChatMessagesWrapper)
