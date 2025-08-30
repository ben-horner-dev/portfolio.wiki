[frontend](../wiki/packages) / [lib/hooks/useChatInput](../wiki/lib.hooks.useChatInput) / useChatInput

# Function: useChatInput()

> **useChatInput**(): `object`

Defined in: [apps/frontend/src/lib/hooks/useChatInput.ts:32](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/hooks/useChatInput.ts#L32)

## Returns

### handleInputChange()

> **handleInputChange**: (`value`) => `void`

Handles changes to the input field.

#### Parameters

##### value

`string`

The new value of the input field.

#### Returns

`void`

#### Remarks

This function updates the chat input value in the chat store.
It is memoized using `useCallback` to prevent unnecessary re-renders
of components that depend on this function.

### handleSend()

> **handleSend**: () => `boolean`

Handles the sending of a message.

#### Returns

`boolean`

A boolean indicating whether the message was sent successfully.

#### Throws

Will not throw an error but will return false if the input
        is empty or if the user is currently typing.

#### Remarks

This function checks if the input value is non-empty and if the user
is not currently typing before clearing the input and returning true.
It is also memoized using `useCallback` to optimize performance.

#### Example

```ts
const messageSent = handleSend();
if (messageSent) {
  console.log("Message sent!");
} else {
  console.log("Cannot send message.");
}
```

### inputValue

> **inputValue**: `string`

### isTyping

> **isTyping**: `boolean`
