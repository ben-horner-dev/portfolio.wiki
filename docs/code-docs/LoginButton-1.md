[frontend](../wiki/packages) / LoginButton

# LoginButton

## Remarks

The `LoginButton` component is a reusable button that navigates users to the login page when clicked.
It is designed to be used within applications that require user authentication, providing a clear
call-to-action for users to log in.

This component leverages Next.js's `Link` component for client-side navigation, ensuring a smooth
user experience without full page reloads.

## Param

The properties for the LoginButton component.

## Param

The text to be displayed on the button, indicating the action to the user.

## Throws

Throws an error if the `text` prop is not provided.

## Examples

```ts
// Basic usage of the LoginButton component
import { LoginButton } from './path/to/loginBtn';

const App = () => (
  <div>
    <h1>Welcome to Our Application</h1>
    <LoginButton text="Log In" />
  </div>
);
```

```ts
// Usage with different button text
const AnotherComponent = () => (
  <div>
    <LoginButton text="Sign In" />
  </div>
);
```

## Important

Considerations:
- Ensure that the `text` prop is always provided to avoid runtime errors.
- The button's styles are defined using Tailwind CSS classes, so make sure Tailwind is properly configured in your project.
- The `returnTo` query parameter in the link directs users back to the explore page after logging in, which can be customized as needed.

## Functions

- [LoginButton](../wiki/LoginButton.Function.LoginButton)
