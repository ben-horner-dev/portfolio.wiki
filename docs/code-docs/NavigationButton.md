[frontend](../wiki/packages) / NavigationButton

# NavigationButton

## Remarks

The `NavigationButton` component is a reusable button element that serves as a navigation link.
It is designed to provide a consistent look and feel across the application while allowing users to navigate to different routes or external URLs.

This component accepts two props: `href` and `text`. The `href` prop specifies the destination URL,
while the `text` prop defines the button's label that will be displayed to the user.

The component is styled with Tailwind CSS classes to ensure responsiveness and a modern appearance.

## Param

The properties for the NavigationButton component.

## Param

The URL to navigate to when the button is clicked. This should be a valid URL string.

## Param

The text to be displayed inside the button. This should be a descriptive label for the link.

## Throws

Throws an error if the `href` prop is not a valid URL string.

## Examples

```ts
// Basic usage of the NavigationButton component
import { NavigationButton } from './navigationButton';

function App() {
  return (
    <div>
      <NavigationButton href="https://www.example.com" text="Go to Example" />
    </div>
  );
}
```

```ts
// Usage with internal routing (if using a routing library)
import { NavigationButton } from './navigationButton';

function App() {
  return (
    <div>
      <NavigationButton href="/about" text="About Us" />
    </div>
  );
}
```

## Important

Considerations:
- Ensure that the `href` prop is always provided and is a valid URL to avoid navigation errors.
- The button's appearance can be customized further by modifying the Tailwind CSS classes used.
- This component is designed to be accessible; however, additional accessibility features can be added as needed.

## Functions

- [NavigationButton](../wiki/NavigationButton.Function.NavigationButton)
