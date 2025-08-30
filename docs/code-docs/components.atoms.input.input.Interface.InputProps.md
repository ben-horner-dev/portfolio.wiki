[frontend](../wiki/packages) / [components/atoms/input/input](../wiki/components.atoms.input.input) / InputProps

# Interface: InputProps

Defined in: [apps/frontend/src/components/atoms/input/input.tsx:65](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/atoms/input/input.tsx#L65)

Props for the Input component.

 InputProps

## Remarks

The InputProps interface extends the standard HTML input attributes to include additional
properties for variant and size customization. This allows users to leverage all standard
input attributes while also applying the defined variants and sizes.

## Extends

- `InputHTMLAttributes`\<`HTMLInputElement`\>.`VariantProps`\<*typeof* [`inputVariants`](../wiki/components.atoms.input.input.Variable.inputVariants)\>

## Properties

### inputSize?

> `optional` **inputSize**: `null` \| `"default"` \| `"sm"` \| `"lg"`

Defined in: [apps/frontend/src/components/atoms/input/input.tsx:40](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/atoms/input/input.tsx#L40)

#### Inherited from

`VariantProps.inputSize`

***

### variant?

> `optional` **variant**: `null` \| `"error"` \| `"success"` \| `"default"`

Defined in: [apps/frontend/src/components/atoms/input/input.tsx:35](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/atoms/input/input.tsx#L35)

#### Inherited from

`VariantProps.variant`
