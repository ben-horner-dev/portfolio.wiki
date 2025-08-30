[frontend](../wiki/packages) / NavigationButton

# NavigationButton

## Remarks

This module exports the `NavigationButton` component, which is a reusable UI element designed for navigation purposes within an application.
The `NavigationButton` can be used to trigger navigation actions, such as moving to different pages or sections of an application.

The component is styled and can be customized to fit the design requirements of the application.

Usage of this component promotes consistency in navigation elements throughout the application.

## Example

```tsx
import { NavigationButton } from 'path/to/navigationButton';

const App = () => {
  return (
    <div>
      <NavigationButton
        label="Go to Home"
        onClick={() => navigate('/home')}
      />
    </div>
  );
};
```

## Throws

Throws an error if the navigation action fails due to invalid routes or other navigation-related issues.

Important considerations:
- Ensure that the `onClick` handler passed to the `NavigationButton` is properly defined to handle navigation actions.
- The component should be used within a context that provides routing capabilities, such as React Router.

## References

### NavigationButton

Re-exports [NavigationButton](../wiki/components.atoms.navigationButton.navigationButton.Function.NavigationButton)
