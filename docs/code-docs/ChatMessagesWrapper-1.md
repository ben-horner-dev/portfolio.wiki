[frontend](../wiki/packages) / ChatMessagesWrapper

# ChatMessagesWrapper

## Remarks

The `ChatMessagesWrapper` component is a React functional component designed to wrap chat messages
in a scrollable container. It provides a flexible way to display a list of messages while allowing
for smooth scrolling and customizable styling.

This component is particularly useful in chat applications where messages need to be displayed
in a confined space, enabling users to scroll through the chat history without losing context.

## Param

The properties for the `ChatMessagesWrapper` component.

## Param

The child elements to be rendered inside the messages container.
This can include any React nodes, such as message components.

## Param

An optional reference to the HTML div element that wraps
the chat messages. This can be used to programmatically control the scroll position or access
the DOM element directly.

## Throws

Throws a TypeError if the `children` prop is not provided or is of an
unsupported type.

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
// Using ChatMessagesWrapper without a ref
import { ChatMessagesWrapper } from './ChatMessagesWrapper';

function Chat() {
  return (
    <ChatMessagesWrapper>
      <div>Message A</div>
      <div>Message B</div>
    </ChatMessagesWrapper>
  );
}
```

## Important

Considerations:
- Ensure that the `children` prop is always provided to avoid rendering issues.
- When using the `messagesContainerRef`, make sure to handle the ref correctly to avoid
potential null reference errors.
- The component is styled with Tailwind CSS classes; ensure that Tailwind is configured
in your project for the styles to apply correctly.

## Functions

- [ChatMessagesWrapper](../wiki/ChatMessagesWrapper.Function.ChatMessagesWrapper)
