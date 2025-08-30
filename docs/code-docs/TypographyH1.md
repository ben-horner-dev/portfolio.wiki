[frontend](../wiki/packages) / TypographyH1

# TypographyH1

## Remarks

This module exports a functional component `TypographyH1` that renders an
HTML `<h1>` element styled with specific CSS classes. It is designed to be
used in a React application where typography is an important aspect of the
user interface.

The `TypographyH1` component is useful for displaying main headings in a
visually appealing manner, ensuring consistency in styling across the
application.

## Param

The properties for the TypographyH1 component.

## Param

The text content to be displayed within the `<h1>` element.

## Throws

Throws an error if the `text` prop is not provided or is an empty string.

## Examples

```ts
// Basic usage of TypographyH1 component
import { TypographyH1 } from './path/to/h1';

function App() {
  return (
    <div>
      <TypographyH1 text="Welcome to My Website" />
    </div>
  );
}
```

```ts
// Handling edge case where text is empty
// This will throw an error
<TypographyH1 text="" />
```

## Functions

- [TypographyH1](../wiki/TypographyH1.Function.TypographyH1)
