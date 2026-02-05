[frontend](../wiki/packages) / [components/organisms/evaluationForm/evaluationFormWrapper](../wiki/components.organisms.evaluationForm.evaluationFormWrapper) / EvaluationFormWrapper

# Function: EvaluationFormWrapper()

> **EvaluationFormWrapper**(`props`): `Element`

Defined in: [components/organisms/evaluationForm/evaluationFormWrapper.tsx:54](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/organisms/evaluationForm/evaluationFormWrapper.tsx#L54)

EvaluationFormWrapper component.

This component renders the EvaluationForm and manages the logic for saving evaluation metrics.
It checks if the application is running in a local development environment and logs the evaluation
data for debugging purposes. In the future, it will implement server-side functionality to persist
evaluations in a database.

## Parameters

### props

`EvaluationFormWrapperProps`

The properties for the EvaluationFormWrapper component.

## Returns

`Element`

A JSX element representing the EvaluationForm component.

## Throws

Will not throw any exceptions, but may log errors to the console in the future.

## Example

```ts
// Example usage of EvaluationFormWrapper
import { EvaluationFormWrapper } from './evaluationFormWrapper';

function App() {
  return (
    <EvaluationFormWrapper
      configId="config123"
      evaluatorId="evaluator456"
      className="custom-class"
    />
  );
}
```
