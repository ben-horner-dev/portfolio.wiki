[frontend](../wiki/packages) / [lib/hooks/useChatMessages](../wiki/lib.hooks.useChatMessages) / useChatMessages

# Function: useChatMessages()

> **useChatMessages**(`chatService`): `object`

Defined in: [apps/frontend/src/lib/hooks/useChatMessages.ts:33](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/hooks/useChatMessages.ts#L33)

A custom hook that utilizes the provided chat service to manage chat messages.

## Parameters

### chatService

[`ChatService`](../wiki/ChatServiceModule.Interface.ChatService)

An instance of ChatService that handles sending and receiving messages.

## Returns

`object`

An object containing the current messages and a function to send messages.

### messages

> **messages**: `Message`[]

### sendMessage()

> **sendMessage**: (`text`) => `void`

#### Parameters

##### text

`string`

#### Returns

`void`

## Remarks

This hook interacts with a chat store to manage the state of messages and typing status.
It creates a user message, adds it to the store, and then sends it to the chat service.
Upon receiving a response from the chat service, it updates the store with the bot's response.

## Throws

Will throw an error if the chatService is not properly initialized or if sending the message fails.

## Example

```ts
const { messages, sendMessage } = useChatMessages(chatService);

sendMessage("Hello, how are you?");
console.log(messages); // Logs the current messages including the user and bot responses.
```
