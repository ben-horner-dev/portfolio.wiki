[frontend](../wiki/packages) / TypographyH3

# TypographyH3

## Remarks

The `TypographyH3` component is a functional React component that renders an
HTML `<h3>` element styled with specific typography classes. It is designed
to be used in applications where consistent typography is required.

This component is part of a larger typography system and is intended to
provide a standardized way to display headings at the third level.

## Param

The properties for the TypographyH3 component.

## Param

The text content to be displayed within the `<h3>` element.

## Throws

Throws an error if the `text` prop is not provided.

## Examples

```ts
// Basic usage of the TypographyH3 component
import { TypographyH3 } from './path/to/h3';

function App() {
  return (
    <div>
      <TypographyH3 text="This is a heading level 3" />
    </div>
  );
}
```

```ts
// Usage with dynamic text
import { TypographyH3 } from './path/to/h3';

function App() {
  const headingText = "Dynamic Heading";
  return (
    <div>
      <TypographyH3 text={headingText} />
    </div>
  );
}
```

## Functions

- [TypographyH3](../wiki/TypographyH3.Function.TypographyH3)
