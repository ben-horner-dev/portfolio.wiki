[frontend](../wiki/packages) / [lib/services/mockChatService](../wiki/lib.services.mockChatService) / MockChatService

# Class: MockChatService

Defined in: [apps/frontend/src/lib/services/mockChatService.ts:10](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/services/mockChatService.ts#L10)

Interface representing the chat service.

 ChatService

## Remarks

The `ChatService` interface defines the methods available for interacting with the chat system.
It allows sending messages and handling responses.

## Implements

- [`ChatService`](../wiki/ChatServiceModule.Interface.ChatService)

## Constructors

### Constructor

> **new MockChatService**(`delay`): `MockChatService`

Defined in: [apps/frontend/src/lib/services/mockChatService.ts:18](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/services/mockChatService.ts#L18)

Creates an instance of the `MockChatService`.

#### Parameters

##### delay

`number` = `3000`

The delay in milliseconds before the mock response is sent.
The default value is 3000 milliseconds (3 seconds).
This delay simulates network latency and allows for a more realistic user experience.

#### Returns

`MockChatService`

## Methods

### sendMessage()

> **sendMessage**(`_`, `onResponse`): `void`

Defined in: [apps/frontend/src/lib/services/mockChatService.ts:68](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/services/mockChatService.ts#L68)

Sends a message to the mock chat service and invokes the provided callback with the response.

#### Parameters

##### \_

`string`

##### onResponse

(`response`) => `void`

A callback function that will be called with the mock bot's response.

#### Returns

`void`

#### Throws

Throws an error if the `onResponse` callback is not provided.

#### Example

```ts
const chatService = new MockChatService();
chatService.sendMessage("Hello!", (response) => {
    console.log(response.text); // Logs the mock bot's response after the specified delay
});
```

#### Remarks

The `sendMessage` method simulates sending a message to the chat service.
After the specified delay, it generates a mock response and calls the `onResponse` callback with that response.
This method is useful for testing the behavior of chat interfaces without needing a real backend service.

Important considerations:
- Ensure that the `onResponse` callback is always provided to avoid runtime errors.
- The delay can be adjusted when creating an instance of `MockChatService` to simulate different network conditions.

#### Implementation of

[`ChatService`](../wiki/ChatServiceModule.Interface.ChatService).[`sendMessage`](../wiki/ChatServiceModule.Interface.ChatService#sendmessage)
