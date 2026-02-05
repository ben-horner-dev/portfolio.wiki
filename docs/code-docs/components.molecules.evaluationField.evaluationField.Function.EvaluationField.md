[frontend](../wiki/packages) / [components/molecules/evaluationField/evaluationField](../wiki/components.molecules.evaluationField.evaluationField) / EvaluationField

# Function: EvaluationField()

> **EvaluationField**(`props`): `Element`

Defined in: [components/molecules/evaluationField/evaluationField.tsx:77](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/molecules/evaluationField/evaluationField.tsx#L77)

Renders an evaluation field with a label, slider, and optional error message.

## Parameters

### props

`EvaluationFieldProps`

The properties for the EvaluationField component.

## Returns

`Element`

A JSX element representing the evaluation field.

## Throws

Will not throw any errors, but the component will handle invalid states gracefully.

## Example

```ts
// Example usage of EvaluationField component
const MyComponent = () => {
  const [rating, setRating] = useState(3);
  const [error, setError] = useState<string | undefined>(undefined);

  const handleRatingChange = (newRating: number) => {
    setRating(newRating);
    // Add validation logic here if needed
  };

  return (
    <EvaluationField
      label="Rate your experience"
      value={rating}
      onChange={handleRatingChange}
      error={error}
      min={1}
      max={5}
    />
  );
};
```
