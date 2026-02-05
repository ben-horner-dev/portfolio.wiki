[frontend](../wiki/packages) / [components/atoms/themeToggle/themeToggle](../wiki/components.atoms.themeToggle.themeToggle) / ThemeToggle

# Function: ThemeToggle()

> **ThemeToggle**(): `Element`

Defined in: [components/atoms/themeToggle/themeToggle.tsx:47](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/atoms/themeToggle/themeToggle.tsx#L47)

ThemeToggle Component

This component renders a button that allows users to toggle between light and dark themes.
The button displays a sun icon when the current theme is dark and a moon icon when the current theme is light.

## Returns

`Element`

The rendered button element for toggling the theme.

## Throws

Throws an error if the theme cannot be set due to an issue with the `next-themes` library.

## Example

```ts
// Usage in a Next.js application
import { ThemeToggle } from '@/components/atoms/themeToggle/themeToggle';

function App() {
  return (
    <div>
      <h1>Welcome to My App</h1>
      <ThemeToggle />
    </div>
  );
}
```

## Remarks

This component uses a local state variable `mounted` to ensure that it only renders after the component has mounted.
This is important to prevent hydration mismatches between the server-rendered HTML and the client-rendered HTML.

Edge Cases:
- If the `next-themes` library is not properly configured, the theme toggle may not function as expected.
- Ensure that the `Button` component used here supports the props being passed to it.
