[frontend](../wiki/packages) / [components/atoms/input/input](../wiki/components.atoms.input.input) / inputVariants

# Variable: inputVariants()

> `const` **inputVariants**: (`props?`) => `string`

Defined in: [apps/frontend/src/components/atoms/input/input.tsx:31](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/atoms/input/input.tsx#L31)

Defines the available variants and sizes for the Input component.

## Parameters

### props?

ConfigVariants\<\{ variant: \{ default: string; error: string; success: string; \}; inputSize: \{ default: string; sm: string; lg: string; \}; \}\> & ClassProp

## Returns

`string`

## Remarks

The `inputVariants` function uses the `class-variance-authority` library to create a set of
utility classes based on the specified variant and size. This allows for easy customization
of the Input component's appearance.

Variants:
- `default`: Standard input styling.
- `error`: Styling for input fields that indicate an error state.
- `success`: Styling for input fields that indicate a success state.

Sizes:
- `default`: Standard size for the input.
- `sm`: Smaller size for compact designs.
- `lg`: Larger size for more prominent input fields.
