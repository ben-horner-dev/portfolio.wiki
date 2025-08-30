[frontend](../wiki/packages) / [lib/stores/chatStore](../wiki/lib.stores.chatStore) / useChatStore

# Variable: useChatStore

> `const` **useChatStore**: `UseBoundStore`\<`StoreApi`\<`ChatState`\>\>

Defined in: [apps/frontend/src/lib/stores/chatStore.ts:105](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/stores/chatStore.ts#L105)

Custom hook to access and manage the chat state.
This hook provides methods to interact with the chat store.

## Returns

An object containing the chat state and methods to manipulate it.

## Example

```ts
const { messages, inputValue, setInputValue, addMessage, resetChat } = useChatStore();

// To update the input value
setInputValue("Hello!");

// To add a new message
addMessage({ id: "2", text: "Hello!", isUser: true, timestamp: new Date() });

// To reset the chat
resetChat();
```
