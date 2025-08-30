[frontend](../wiki/packages) / TypographyP

# TypographyP

## Remarks

The `TypographyP` component is a functional React component that renders a paragraph (`<p>`) element.
It is designed to be used within a typography system to maintain consistent styling across text elements.
The component accepts a `text` prop, which is the content to be displayed within the paragraph.

This component is part of a larger typography system that aims to standardize text presentation
across the application, ensuring readability and visual hierarchy.

## Param

The properties for the TypographyP component.

## Param

The text content to be displayed within the paragraph.

## Throws

Throws an error if the `text` prop is not provided or is not a string.

## Examples

```ts
// Basic usage of TypographyP component
import { TypographyP } from './path/to/TypographyP';

function App() {
    return (
        <div>
            <TypographyP text="This is a sample paragraph." />
        </div>
    );
}
```

```ts
// Handling edge cases
import { TypographyP } from './path/to/TypographyP';

function App() {
    const text = null; // This will cause an error if not handled
    return (
        <div>
            {text ? <TypographyP text={text} /> : <p>No content available.</p>}
        </div>
    );
}
```

## Functions

- [TypographyP](../wiki/TypographyP.Function.TypographyP)
