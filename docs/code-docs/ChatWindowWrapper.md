[frontend](../wiki/packages) / ChatWindowWrapper

# ChatWindowWrapper

## Remarks

The `ChatWindowWrapper` component is a React functional component designed to provide a styled container for chat-related UI elements.
It allows for flexible customization through props, enabling developers to easily integrate it into their applications.

This component is particularly useful in chat applications where a consistent layout is needed for chat messages, input fields, and other interactive elements.

## Param

The properties for the ChatWindowWrapper component.

## Param

The content to be rendered inside the chat window wrapper. This can include any valid React nodes, such as text, images, or other components.

## Param

An optional additional CSS class name to apply to the wrapper. This allows for further customization of the component's styling.

## Throws

Throws an error if the children prop is not provided, as it is a required field for rendering the component.

## Examples

```ts
// Basic usage of ChatWindowWrapper
import { ChatWindowWrapper } from './ChatWindowWrapper';

function ChatApp() {
  return (
    <ChatWindowWrapper topLevelClassName="custom-class">
      <div>Chat message 1</div>
      <div>Chat message 2</div>
      <input type="text" placeholder="Type a message..." />
    </ChatWindowWrapper>
  );
}
```

```ts
// Usage without additional class name
import { ChatWindowWrapper } from './ChatWindowWrapper';

function SimpleChat() {
  return (
    <ChatWindowWrapper>
      <div>Welcome to the chat!</div>
    </ChatWindowWrapper>
  );
}
```

## Functions

- [ChatWindowWrapper](../wiki/ChatWindowWrapper.Function.ChatWindowWrapper)
