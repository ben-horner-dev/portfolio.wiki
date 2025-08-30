[frontend](../wiki/packages) / Input

# Input

## Remarks

This module serves as a central export point for the input component
within the atoms directory of the frontend application. It allows
for easy access and reusability of the input component across the
application.

The input component is designed to handle user input in various
forms, such as text, password, and other input types. It is
customizable and can be used in different contexts throughout
the application.

This module simplifies the import process for developers by
re-exporting the input component from its respective file.

## Example

```ts
// Importing the input component from the Input module
import { Input } from 'components/atoms/input';

// Using the Input component in a form
const MyForm = () => (
  <form>
    <Input type="text" placeholder="Enter your name" />
    <Input type="password" placeholder="Enter your password" />
  </form>
);
```

## See

./input for the detailed implementation of the input component.

## References

### Input

Re-exports [Input](../wiki/components.atoms.input.input.Variable.Input)

***

### InputProps

Re-exports [InputProps](../wiki/components.atoms.input.input.Interface.InputProps)

***

### inputVariants

Re-exports [inputVariants](../wiki/components.atoms.input.input.Variable.inputVariants)
