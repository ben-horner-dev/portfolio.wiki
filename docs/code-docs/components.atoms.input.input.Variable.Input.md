[frontend](../wiki/packages) / [components/atoms/input/input](../wiki/components.atoms.input.input) / Input

# Variable: Input

> `const` **Input**: `ForwardRefExoticComponent`\<[`InputProps`](../wiki/components.atoms.input.input.Interface.InputProps) & `RefAttributes`\<`HTMLInputElement`\>\>

Defined in: [apps/frontend/src/components/atoms/input/input.tsx:102](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/atoms/input/input.tsx#L102)

Input component for rendering a styled input field.

## Param

The properties for the Input component.

## Param

The ref to be forwarded to the input element.

## Returns

The rendered input element.

## Throws

Throws an error if the `type` prop is invalid.

## Examples

```ts
// Basic usage of the Input component
<Input placeholder="Enter text here" />
```

```ts
// Using the Input component with a variant and size
<Input variant="error" inputSize="lg" placeholder="Error input" />
```

```ts
// Using the Input component with additional HTML attributes
<Input type="text" required={true} />
```

## Remarks

The Input component supports various props that can be passed directly to the underlying
HTML input element, such as `onChange`, `value`, and `disabled`. The `variant` and `inputSize`
props can be used to customize the appearance of the input based on the application's design
requirements.

Important Considerations:
- Ensure that the `type` prop is set to a valid HTML input type (e.g., "text", "password").
- The component is designed to be flexible and can be used in various contexts, including forms,
  search bars, and more.
