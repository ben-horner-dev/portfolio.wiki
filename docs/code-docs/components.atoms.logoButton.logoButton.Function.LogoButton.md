[frontend](../wiki/packages) / [components/atoms/logoButton/logoButton](../wiki/components.atoms.logoButton.logoButton) / LogoButton

# Function: LogoButton()

> **LogoButton**(`props`): `Element`

Defined in: [apps/frontend/src/components/atoms/logoButton/logoButton.tsx:62](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/atoms/logoButton/logoButton.tsx#L62)

Renders a logo button that navigates to the specified URL when clicked.

## Parameters

### props

`LogoButtonProps`

The properties for the LogoButton component.

## Returns

`Element`

A JSX element representing the logo button.

## Throws

Throws an error if the href is not a valid URL.

## Examples

```ts
// Basic usage of the LogoButton component
function App() {
  return (
    <div>
      <LogoButton href="https://www.example.com" />
    </div>
  );
}
```

```ts
// Using a relative URL
function App() {
  return (
    <div>
      <LogoButton href="/about" />
    </div>
  );
}
```

## Important

Ensure that the `href` prop is a valid URL to avoid navigation errors.
Consider using a validation library to check the URL format before passing it to the component.
