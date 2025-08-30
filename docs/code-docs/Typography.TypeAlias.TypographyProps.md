[frontend](../wiki/packages) / [Typography](../wiki/Typography) / TypographyProps

# Type Alias: TypographyProps

> **TypographyProps** = `object`

Defined in: [apps/frontend/src/lib/types.ts:38](https://github.com/benhorner-dev/portfolio/blob/c367928643fc13a690ffd597ecd37713c5f666de/apps/frontend/src/lib/types.ts#L38)

Represents the properties for typography components.

## Remarks

The `TypographyProps` type is used to ensure that any component that requires text
rendering adheres to a consistent interface. This promotes reusability and maintainability
of typography-related components throughout the application.

## Example

```ts
// Example usage of TypographyProps in a functional component
const MyTextComponent: React.FC<TypographyProps> = ({ text }) => {
    return <p>{text}</p>;
};

// Usage
<MyTextComponent text="Hello, World!" />
```

## Throws

Throws an error if the `text` property is not a string.
This ensures that the component receives valid data to render.

## Important

Considerations:
- Ensure that the `text` property is always provided when using components that
implement this type, as it is a required field.
- Be cautious with rendering user-generated content to avoid XSS attacks.

## Properties

### text

> **text**: `string`

Defined in: [apps/frontend/src/lib/types.ts:39](https://github.com/benhorner-dev/portfolio/blob/c367928643fc13a690ffd597ecd37713c5f666de/apps/frontend/src/lib/types.ts#L39)

The text content to be displayed. This property is essential
for any typography component, as it defines what will be rendered on the screen.
