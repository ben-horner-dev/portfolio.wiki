[frontend](../wiki/packages) / [components/atoms/button/button](../wiki/components.atoms.button.button) / buttonVariants

# Variable: buttonVariants()

> `const` **buttonVariants**: (`props?`) => `string`

Defined in: [apps/frontend/src/components/atoms/button/button.tsx:33](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/atoms/button/button.tsx#L33)

Defines the variants and styles for the Button component.
The button can have different visual styles (variants) and sizes.

## Parameters

### props?

ConfigVariants\<\{ variant: \{ default: string; destructive: string; outline: string; secondary: string; ghost: string; link: string; \}; size: \{ default: string; sm: string; lg: string; icon: string; \}; \}\> & ClassProp

## Returns

`string`

## Remarks

The available variants are:
- default: Standard button style.
- destructive: Indicates a destructive action (e.g., delete).
- outline: A bordered button style.
- secondary: A secondary action button style.
- ghost: A transparent button style.
- link: A link styled button.

The available sizes are:
- default: Standard size.
- sm: Small size.
- lg: Large size.
- icon: For icon-only buttons.
