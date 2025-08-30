[frontend](../wiki/packages) / [components/organisms/chat/chat](../wiki/components.organisms.chat.chat) / Chat

# Function: Chat()

> **Chat**(`props`): `Element`

Defined in: [apps/frontend/src/components/organisms/chat/chat.tsx:73](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/organisms/chat/chat.tsx#L73)

Chat component that renders a chat interface with message display and input functionality.

## Parameters

### props

`ChatProps`

The properties for the Chat component.

## Returns

`Element`

A JSX element representing the chat interface.

## Throws

Will throw an error if the message sending fails.

## Example

```tsx
import { Chat } from './Chat';

const App = () => {
  return (
    <Chat
      header={<ChatHeader title="Chat Room" />}
      placeholderTexts={{ default: "Type a message...", typing: "Typing..." }}
    />
  );
};
```

## Remarks

The Chat component uses several hooks to manage state and behavior:
- `useChatMessages` for handling message data and sending messages.
- `useChatInput` for managing the input field state.
- `useChatScroll` for scrolling behavior in the message container.

The component automatically scrolls to the bottom of the message container whenever new messages are added.

Important considerations:
- Ensure that the `MockChatService` is replaced with a real chat service in production.
- The component assumes that the `header` prop is a valid React element.
