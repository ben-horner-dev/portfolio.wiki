[frontend](../wiki/packages) / [ChatServiceModule](../wiki/ChatServiceModule) / ChatService

# Interface: ChatService

Defined in: [apps/frontend/src/lib/services/chatService.ts:63](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/services/chatService.ts#L63)

Interface representing the chat service.

 ChatService

## Remarks

The `ChatService` interface defines the methods available for interacting with the chat system.
It allows sending messages and handling responses.

## Methods

### sendMessage()

> **sendMessage**(`text`, `onResponse`): `void`

Defined in: [apps/frontend/src/lib/services/chatService.ts:86](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/services/chatService.ts#L86)

Sends a message to the chat service.

#### Parameters

##### text

`string`

The text of the message to be sent.

##### onResponse

(`response`) => `void`

A callback function that is invoked when a response is received.
This function receives a `ChatMessage` object representing the response.

#### Returns

`void`

#### Throws

Throws an error if the message fails to send.

#### Example

```ts
const chatService: ChatService = ...; // Assume chatService is initialized

chatService.sendMessage("Hello, how are you?", (response) => {
    console.log("Received response:", response);
});
```

#### Remarks

Ensure that the `text` parameter is not empty before calling this method.
The `onResponse` callback should handle the response appropriately,
including any error handling or UI updates.
