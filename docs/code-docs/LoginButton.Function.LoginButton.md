[frontend](../wiki/packages) / [LoginButton](../wiki/LoginButton) / LoginButton

# Function: LoginButton()

> **LoginButton**(`props`): `Element`

Defined in: [apps/frontend/src/components/molecules/loginBtn/loginBtn.tsx:61](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/components/molecules/loginBtn/loginBtn.tsx#L61)

A button component that redirects users to the login page.

## Parameters

### props

`LoginButtonProps`

The properties for the LoginButton component.

## Returns

`Element`

A JSX element representing the LoginButton.

## Throws

Will throw an error if the text prop is not provided.

## Examples

```ts
// Basic usage of the LoginButton component
<LoginButton text="Login" />
```

```ts
// Usage within a larger component
const Header = () => (
  <header>
    <h1>Welcome to Our App</h1>
    <LoginButton text="Login" />
  </header>
);
```

## Remarks

It is important to ensure that the `text` prop is provided, as it is essential
for user understanding of the button's purpose. If the `text` prop is omitted,
the component may not render as expected, leading to a poor user experience.

Additionally, ensure that the application has the necessary routing set up
for the login page at the specified path (`/auth/login`), as this is where
users will be redirected upon clicking the button.
