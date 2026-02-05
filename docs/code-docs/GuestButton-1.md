[frontend](../wiki/packages) / GuestButton

# GuestButton

## Remarks

The `GuestButton` component is a reusable button designed for guest users to access specific features of the application.
It provides a clear call-to-action for users who may want to explore the application without signing in.

This component uses the `Button` component from the atoms directory and wraps it with a `Link` component from Next.js
to facilitate navigation to the guest exploration page.

## Param

The properties for the GuestButton component.

## Param

The text to be displayed on the button, indicating the action to be taken by the user.

## Throws

Throws an error if the `text` prop is not provided or is an empty string.

## Examples

```ts
// Basic usage of the GuestButton component
import { GuestButton } from './path/to/guestBtn';

const App = () => (
  <div>
    <h1>Welcome to Our Application</h1>
    <GuestButton text="Explore as Guest" />
  </div>
);
```

```ts
// Usage with dynamic text
const App = () => {
  const buttonText = "Join as Guest";
  return <GuestButton text={buttonText} />;
};
```

## Important

Considerations:
- Ensure that the `text` prop is always provided to avoid rendering issues.
- The button is styled to be visually distinct and should match the overall theme of the application.
- The link navigates to a specific route with query parameters that may affect the application's state.

## Functions

- [GuestButton](../wiki/GuestButton.Function.GuestButton)
