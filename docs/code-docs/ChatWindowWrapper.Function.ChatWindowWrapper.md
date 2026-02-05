[frontend](../wiki/packages) / [ChatWindowWrapper](../wiki/ChatWindowWrapper) / ChatWindowWrapper

# Function: ChatWindowWrapper()

> **ChatWindowWrapper**(`props`): `Element`

Defined in: [components/molecules/chatWindowWrapper/chatWindowWrapper.tsx:54](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/molecules/chatWindowWrapper/chatWindowWrapper.tsx#L54)

A functional component that renders a chat window wrapper.

## Parameters

### props

`ChatWindowWrappersProps`

The properties for the component.

## Returns

`Element`

A JSX element representing the chat window wrapper.

## Throws

Throws an error if the children prop is not provided.

## Examples

```ts
// Basic usage with default styling
<ChatWindowWrapper>
  <ChatMessage message="Hello, how can I help you?" />
</ChatWindowWrapper>
```

```ts
// Usage with custom class name for additional styling
<ChatWindowWrapper topLevelClassName="custom-chat-wrapper">
  <ChatMessage message="Welcome to our support chat!" />
</ChatWindowWrapper>
```

## Remarks

It is important to ensure that the `children` prop is always provided, as the component relies on it to render meaningful content.
If no children are passed, the component will render an empty div, which may not be desirable.
Consider using default props or prop validation to handle such cases gracefully.
