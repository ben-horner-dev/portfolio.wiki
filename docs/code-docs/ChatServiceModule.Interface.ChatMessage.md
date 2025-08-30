[frontend](../wiki/packages) / [ChatServiceModule](../wiki/ChatServiceModule) / ChatMessage

# Interface: ChatMessage

Defined in: [apps/frontend/src/lib/services/chatService.ts:16](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/services/chatService.ts#L16)

Represents a chat message in the application.

 ChatMessage

## Remarks

The `ChatMessage` interface defines the structure of a message exchanged in the chat.
It includes details such as the message ID, content, sender information, timestamp, and optional quick replies.

## Properties

### id

> **id**: `string`

Defined in: [apps/frontend/src/lib/services/chatService.ts:22](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/services/chatService.ts#L22)

Unique identifier for the chat message.

***

### isUser

> **isUser**: `boolean`

Defined in: [apps/frontend/src/lib/services/chatService.ts:36](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/services/chatService.ts#L36)

Indicates whether the message was sent by the user.

***

### quickReplies?

> `optional` **quickReplies**: `string`[]

Defined in: [apps/frontend/src/lib/services/chatService.ts:52](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/services/chatService.ts#L52)

Optional quick replies associated with the message.
This can be used to provide the user with predefined response options.

#### Optional

***

### text

> **text**: `string`

Defined in: [apps/frontend/src/lib/services/chatService.ts:29](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/services/chatService.ts#L29)

The text content of the chat message.

***

### timestamp

> **timestamp**: `Date`

Defined in: [apps/frontend/src/lib/services/chatService.ts:43](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/services/chatService.ts#L43)

The timestamp when the message was sent.
