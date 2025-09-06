[frontend](../wiki/packages) / [lib/explore/types](../wiki/lib.explore.types) / AgentServerAction

# Type Alias: AgentServerAction()

> **AgentServerAction** = (`message`, `config`, `chatHistory`, `chatId`) => `Promise`\<`StreamableValue`\<[`AgentResponse`](../wiki/lib.explore.types.Interface.AgentResponse)\>\>

Defined in: [apps/frontend/src/lib/explore/types.ts:77](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L77)

Represents a server action that processes a message and returns a streamable response.

## Parameters

### message

`string`

The input message from the user.

### config

[`AgentConfig`](../wiki/lib.explore.types.TypeAlias.AgentConfig)

The configuration settings for the agent.

### chatHistory

[`ChatMessage`](../wiki/lib.explore.types.Interface.ChatMessage)[]

The history of chat messages.

### chatId

`string`

The unique identifier for the chat session.

## Returns

`Promise`\<`StreamableValue`\<[`AgentResponse`](../wiki/lib.explore.types.Interface.AgentResponse)\>\>

A promise that resolves to a streamable value of the agent response.

## Throws

Will throw an error if the processing fails.

## Example

```ts
const response = await agentServerAction("Hello, how are you?", agentConfig, chatHistory, chatId);
```
