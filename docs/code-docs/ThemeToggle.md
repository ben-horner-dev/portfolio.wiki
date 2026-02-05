[frontend](../wiki/packages) / ThemeToggle

# ThemeToggle

## Remarks

This module exports the `ThemeToggle` component, which allows users to switch between different themes in the application.
The `ThemeToggle` component is essential for enhancing user experience by providing a way to customize the visual appearance of the application.

The component is designed to be easily integrated into various parts of the application where theme switching is required.

## Example

```tsx
import { ThemeToggle } from 'path/to/themeToggle';

const App = () => {
    return (
        <div>
            <h1>Welcome to My App</h1>
            <ThemeToggle />
        </div>
    );
};
```

## Throws

Throws an error if the theme cannot be changed due to an invalid theme name.

Important Considerations:
- Ensure that the themes you want to toggle between are defined in your application's theme configuration.
- The component should be used within a context that provides the necessary theme management logic.
- Be mindful of accessibility considerations when implementing theme toggling, such as ensuring sufficient contrast between themes.

## References

### ThemeToggle

Re-exports [ThemeToggle](../wiki/components.atoms.themeToggle.themeToggle.Function.ThemeToggle)
