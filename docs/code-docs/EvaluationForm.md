[frontend](../wiki/packages) / EvaluationForm

# EvaluationForm

## Remarks

This module serves as an entry point for the Evaluation Form components in the application.
It re-exports components from the `evaluationForm` and `evaluationFormWrapper` modules,
allowing for easier imports and better organization of the codebase.

The Evaluation Form is a crucial part of the user interface, enabling users to submit
evaluations and feedback. This module helps in maintaining a clean structure by
aggregating related components.

## Example

```ts
// Importing Evaluation Form components in another module
import { EvaluationForm, EvaluationFormWrapper } from 'path/to/evaluationForm';

// Using the Evaluation Form component
const MyComponent = () => (
  <EvaluationFormWrapper>
    <EvaluationForm />
  </EvaluationFormWrapper>
);
```

## Throws

Throws an error if the components cannot be found or imported.
This may occur if there are issues with the module paths or if the components
have not been properly defined in their respective files.

## References

### EvaluationForm

Re-exports [EvaluationForm](../wiki/components.organisms.evaluationForm.evaluationForm.Function.EvaluationForm)

***

### EvaluationFormWrapper

Re-exports [EvaluationFormWrapper](../wiki/components.organisms.evaluationForm.evaluationFormWrapper.Function.EvaluationFormWrapper)
