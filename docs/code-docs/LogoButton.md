[frontend](../wiki/packages) / LogoButton

# LogoButton

## Remarks

This module exports the `LogoButton` component, which is a reusable button
designed to display a logo. It is typically used in navigation bars or as
a branding element in various parts of the application.

The `LogoButton` component enhances user experience by providing a
recognizable logo that can also act as a clickable button,
redirecting users to the homepage or a specified route.

Usage of this component is encouraged in areas where branding is
essential, and it should be styled according to the application's
design guidelines.

## Example

```tsx
import { LogoButton } from 'components/atoms/logoButton';

const App = () => (
  <header>
    <LogoButton onClick={() => console.log('Logo clicked!')} />
  </header>
);
```

## Throws

Throws an error if the `onClick` prop is not a function.

## References

### LogoButton

Re-exports [LogoButton](../wiki/components.atoms.logoButton.logoButton.Function.LogoButton)
