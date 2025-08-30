[frontend](../wiki/packages) / [components/organisms/chatWrapper/chatClientWrapper](../wiki/components.organisms.chatWrapper.chatClientWrapper) / ChatClientWrapper

# Function: ChatClientWrapper()

> **ChatClientWrapper**(`props`): `Element`

Defined in: [apps/frontend/src/components/organisms/chatWrapper/chatClientWrapper.tsx:90](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/organisms/chatWrapper/chatClientWrapper.tsx#L90)

The ChatClientWrapper component.

## Parameters

### props

`ChatClientWrapperProps`

The properties for the component.

## Returns

`Element`

A React element that encapsulates the chat functionality with error handling and loading states.

## Throws

Will throw an error if the dynamic import of the Chat component fails.

## Remarks

The component uses `ErrorBoundary` from Sentry to catch and report errors that occur during rendering.
It also uses `Suspense` to show a fallback UI while the Chat component is being loaded.

Important considerations:
- Ensure that the `header` prop is a valid React element that conforms to the expected `ChatHeader` component.
- The `placeholderTexts` prop should be structured according to the `ChatInput` schema to avoid runtime errors.

## Example

```tsx
<ChatClientWrapper
  header={<ChatHeader title="Support Chat" />}
  placeholderTexts={{ message: "Enter your message..." }}
/>
```
