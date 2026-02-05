[frontend](../wiki/packages) / [components/organisms/evaluationForm/evaluationForm](../wiki/components.organisms.evaluationForm.evaluationForm) / EvaluationForm

# Function: EvaluationForm()

> **EvaluationForm**(`props`): `Element`

Defined in: [components/organisms/evaluationForm/evaluationForm.tsx:92](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/organisms/evaluationForm/evaluationForm.tsx#L92)

EvaluationForm component for collecting user feedback on an AI assistant's performance.

## Parameters

### props

`EvaluationFormProps`

The properties for the EvaluationForm component.

## Returns

`Element`

A JSX element representing the evaluation form.

## Throws

Will throw an error if the onSave function fails during execution.

## Example

```tsx
<EvaluationForm onSave={handleSave} />
```
