[frontend](../wiki/packages) / [types](../wiki/types) / TypographyProps

# Type Alias: TypographyProps

> **TypographyProps** = `object`

Defined in: [apps/frontend/src/lib/types.ts:28](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/lib/types.ts#L28)

Represents the properties for typography components.

## Remarks

This type is used to define the expected properties for typography-related components.
It ensures that any component using this type will receive a valid string for the `text` property.

## Example

```ts
const myTypography: TypographyProps = {
  text: "Hello, World!"
};
```

## Properties

### text

> **text**: `string`

Defined in: [apps/frontend/src/lib/types.ts:29](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/lib/types.ts#L29)

The text content to be displayed in the typography component.
