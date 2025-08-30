[frontend](../wiki/packages) / [components/atoms/button/button](../wiki/components.atoms.button.button) / Button

# Function: Button()

> **Button**(`__namedParameters`): `Element`

Defined in: [apps/frontend/src/components/atoms/button/button.tsx:87](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/atoms/button/button.tsx#L87)

Button component that renders a customizable button element.

## Parameters

### \_\_namedParameters

`ClassAttributes`\<`HTMLButtonElement`\> & `ButtonHTMLAttributes`\<`HTMLButtonElement`\> & `VariantProps`\<(`props?`) => `string`\> & `object`

## Returns

`Element`

A button element with the specified styles and properties.

## Throws

Will throw an error if the variant or size provided is not defined in buttonVariants.

## Examples

```ts
// Basic usage of the Button component
<Button variant="primary" size="lg">Click Me</Button>
```

```ts
// Using the Button component as a child
<Button asChild>
  <Link href="/some-path">Navigate</Link>
</Button>
```
