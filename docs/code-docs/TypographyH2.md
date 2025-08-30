[frontend](../wiki/packages) / TypographyH2

# TypographyH2

## Remarks

This module exports a single functional component, `TypographyH2`, which is used to render an
HTML `<h2>` element with specific styling. This component is part of the typography system
in the application, designed to maintain consistent text presentation across the frontend.

The `TypographyH2` component accepts text as a prop and applies predefined CSS classes
for styling purposes.

## Param

The properties for the TypographyH2 component.

## Param

The text content to be displayed inside the `<h2>` element.

## Throws

Throws an error if the `text` prop is not provided or is an empty string.

## Examples

```ts
// Basic usage of TypographyH2 component
import { TypographyH2 } from './path/to/h2';

function App() {
    return (
        <div>
            <TypographyH2 text="Welcome to My Website" />
        </div>
    );
}
```

```ts
// Handling edge case where text is not provided
// This will throw an error
import { TypographyH2 } from './path/to/h2';

function App() {
    return (
        <div>
            <TypographyH2 text="" /> // This should be avoided
        </div>
    );
}
```

## Functions

- [TypographyH2](../wiki/TypographyH2.Function.TypographyH2)
