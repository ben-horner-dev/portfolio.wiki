[frontend](../wiki/packages) / SendButton

# SendButton

## Remarks

This module exports the `SendButton` component, which is designed to be used in various parts of the application
where a button for sending data or messages is required. The `SendButton` component encapsulates the functionality
and styling necessary for a consistent user experience across the application.

The `SendButton` is typically used in forms, chat interfaces, or any interactive UI where user input needs to be submitted.

## Example

```tsx
import { SendButton } from 'path/to/components/molecules/sendButton';

const MyComponent = () => {
    const handleSend = () => {
        // Logic for sending data
    };

    return (
        <SendButton onClick={handleSend}>
            Send
        </SendButton>
    );
};
```

## Throws

Throws an error if the button is clicked without a valid action defined.

Important considerations:
- Ensure that the `onClick` prop is provided to handle the button's action.
- The button should be disabled during loading states to prevent multiple submissions.
- Accessibility features should be considered, such as keyboard navigation and screen reader support.

## References

### SendButton

Re-exports [SendButton](../wiki/components.molecules.sendButton.sendButton.Function.SendButton)
