[frontend](../wiki/packages) / [lib/hooks/useChatMessages](../wiki/lib.hooks.useChatMessages) / useMockChatMessages

# Function: useMockChatMessages()

> **useMockChatMessages**(): `object`

Defined in: [apps/frontend/src/lib/hooks/useChatMessages.ts:74](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/hooks/useChatMessages.ts#L74)

A custom hook that provides a mock chat service for testing or development purposes.

## Returns

`object`

An object containing the current messages and a function to send messages using a mock service.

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

This hook is useful for scenarios where a real chat service is not available,
allowing developers to simulate chat interactions without backend dependencies.

## Example

```ts
const { messages, sendMessage } = useMockChatMessages();

sendMessage("Hi there!");
console.log(messages); // Logs the current messages including the mock responses.
```
