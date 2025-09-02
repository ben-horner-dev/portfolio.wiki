[frontend](../wiki/packages) / ChatWindowWrapper

# ChatWindowWrapper

## Remarks

The `ChatWindowWrapper` component is a React functional component that serves as a container for chat-related UI elements.
It provides a structured layout with customizable styling through class names, allowing for easy integration into various parts of a chat application.

This component is designed to enhance the user experience by providing a consistent and responsive layout for chat windows.

## Param

The properties for the `ChatWindowWrapper` component.

## Param

The child elements to be rendered inside the chat window wrapper. This can include messages, input fields, or any other chat-related components.

## Param

An optional additional CSS class name that can be applied to the wrapper for further customization. This allows developers to override or extend the default styling.

## Throws

Throws an error if the `children` prop is not provided, as it is a required prop for rendering the component.

## Examples

```ts
// Basic usage of ChatWindowWrapper
import { ChatWindowWrapper } from './ChatWindowWrapper';

function ChatComponent() {
    return (
        <ChatWindowWrapper topLevelClassName="bg-gray-100">
            <div>Message 1</div>
            <div>Message 2</div>
            <input type="text" placeholder="Type your message here..." />
        </ChatWindowWrapper>
    );
}
```

```ts
// Usage with additional styling
import { ChatWindowWrapper } from './ChatWindowWrapper';

function CustomStyledChat() {
    return (
        <ChatWindowWrapper topLevelClassName="border border-gray-300 rounded-lg shadow-lg">
            <div>Welcome to the chat!</div>
            <div>How can I assist you today?</div>
        </ChatWindowWrapper>
    );
}
```

## Functions

- [ChatWindowWrapper](../wiki/ChatWindowWrapper.Function.ChatWindowWrapper)
