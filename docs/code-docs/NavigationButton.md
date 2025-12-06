[frontend](../wiki/packages) / NavigationButton

# NavigationButton

## Remarks

The `NavigationButton` component is a simple and reusable button that serves as a hyperlink.
It is designed to provide a consistent look and feel across the application while allowing users
to navigate to different parts of the application or external links.

This component is particularly useful in navigation menus, call-to-action sections, or anywhere
a link is needed that looks like a button.

## Param

The properties for the NavigationButton component.

## Param

The URL to navigate to when the button is clicked. This should be a valid
                       URL string. If the URL is invalid, the browser may not navigate as expected.

## Param

The text to be displayed on the button. This should be concise and descriptive,
                       providing users with a clear indication of where the button will take them.

## Throws

Throws an error if the `href` prop is not a valid URL string.

## Examples

```ts
// Example usage of the NavigationButton component
import { NavigationButton } from './navigationButton';

function App() {
  return (
    <div>
      <NavigationButton href="https://www.example.com" text="Visit Example" />
      <NavigationButton href="/about" text="About Us" />
    </div>
  );
}
```

```ts
// Edge case: Invalid URL
// If an invalid URL is provided, it is recommended to handle this case
// before passing it to the NavigationButton.
const invalidUrl = "htp://invalid-url"; // This is an invalid URL
// <NavigationButton href={invalidUrl} text="Invalid Link" /> // This may not work as expected.
```

## Functions

- [NavigationButton](../wiki/NavigationButton.Function.NavigationButton)
