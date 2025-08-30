[frontend](../wiki/packages) / [components/molecules/message/message](../wiki/components.molecules.message.message) / Message

# Function: Message()

> **Message**(`props`): `Element`

Defined in: [apps/frontend/src/components/molecules/message/message.tsx:74](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/molecules/message/message.tsx#L74)

Renders a message in the chat interface.

## Parameters

### props

`MessageProps`

The properties for the message component.

## Returns

`Element`

A JSX element representing the message.

## Throws

Will not throw any errors, but the `onQuickReply` function should be defined to handle replies.

## Example

```ts
// Example usage of the Message component

import { Message } from './path/to/message';

const handleQuickReply = (reply: string) => {
    console.log(`Quick reply selected: ${reply}`);
};

<Message
    msgId="1"
    text="Hello! How can I help you today?"
    isUser={false}
    quickReplies={['I need help', 'Just browsing']}
    onQuickReply={handleQuickReply}
    isTyping={false}
/>
```

## Remarks

- The `quickReplies` prop is optional. If not provided, the quick reply buttons will not be rendered.
- The `isTyping` prop affects the styling of the message, indicating to the user that the other party is typing.
- Ensure that the `onQuickReply` function is properly implemented to handle the user's selection of quick replies.
