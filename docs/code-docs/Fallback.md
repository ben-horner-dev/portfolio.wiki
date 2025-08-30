[frontend](../wiki/packages) / Fallback

# Fallback

## Remarks

This module exports the `ChatFallback` component, which serves as a fallback UI
for chat-related functionalities within the application. The `ChatFallback`
component is designed to provide users with a meaningful experience when
the primary chat interface is unavailable or loading.

The purpose of this module is to simplify the import process for the
`ChatFallback` component, allowing developers to easily include it in
their chat-related components or pages.

## Example

```ts
// Usage example of ChatFallback in a chat component
import { ChatFallback } from './fallback';

const ChatComponent = () => {
    const isLoading = true; // Simulating loading state

    return (
        <div>
            {isLoading ? <ChatFallback /> : <ChatInterface />}
        </div>
    );
};

In this example, the `ChatFallback` component is rendered when the chat
is loading, providing a user-friendly message or UI until the chat
interface is ready.
```

## Throws

Throws an error if the fallback component fails to render.

Important considerations:
- Ensure that the `ChatFallback` component is styled appropriately
  to match the overall design of the application.
- Consider implementing additional props for customization of the
  fallback UI, such as loading messages or images.

## References

### ChatFallback

Renames and re-exports [Fallback](../wiki/Fallback.Function.Fallback)
