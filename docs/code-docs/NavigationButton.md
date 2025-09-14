[frontend](../wiki/packages) / NavigationButton

# NavigationButton

## Remarks

The `NavigationButton` component is a simple, reusable button that serves as a hyperlink.
It is designed to be used in navigation contexts within the application, providing users
with a clear and accessible way to navigate to different pages or sections.

This component leverages Tailwind CSS for styling, ensuring a responsive and visually
appealing design that adapts to various screen sizes.

## Param

The properties for the NavigationButton component.

## Param

The URL that the button will link to. This should be a valid
URL string, and it is required for the button to function correctly.

## Param

The text that will be displayed on the button. This should
be a descriptive label that informs users of the action that will occur when the button is clicked.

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
// Example with an internal link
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

Ensure that the `href` prop is always provided and is a valid URL. Invalid URLs may lead
to unexpected behavior or navigation errors. Consider using a validation library if dynamic
URLs are being used.

## Functions

- [NavigationButton](../wiki/NavigationButton.Function.NavigationButton)
