[frontend](../wiki/packages) / Typography

# Typography

## Remarks

This module provides a component for rendering a paragraph of text with specific styling.
The `TypographyP` component is designed to be used within a React application to maintain
consistent typography across the application.

The component applies a leading space and margin to paragraphs, ensuring that text is
displayed in a readable format.

## Param

The properties for the TypographyP component.

## Param

The text content to be displayed within the paragraph.

## Throws

Throws an error if the `text` prop is not provided.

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
  const paragraphText = ""; // Edge case: empty text

  return (
    <div>
      {paragraphText ? (
        <TypographyP text={paragraphText} />
      ) : (
        <p>No content available.</p>
      )}
    </div>
  );
}
```

## Functions

- [TypographyP](../wiki/Typography.Function.TypographyP)
