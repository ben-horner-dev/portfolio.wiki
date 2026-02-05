[frontend](../wiki/packages) / [lib/hooks/useEvaluationForm](../wiki/lib.hooks.useEvaluationForm) / useEvaluationForm

# Function: useEvaluationForm()

> **useEvaluationForm**(`options`): [`UseEvaluationFormReturn`](../wiki/lib.hooks.useEvaluationForm.Interface.UseEvaluationFormReturn)

Defined in: [lib/hooks/useEvaluationForm.ts:86](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useEvaluationForm.ts#L86)

A custom hook for managing an evaluation form.

## Parameters

### options

[`UseEvaluationFormOptions`](../wiki/lib.hooks.useEvaluationForm.Interface.UseEvaluationFormOptions)

The options for the evaluation form.

## Returns

[`UseEvaluationFormReturn`](../wiki/lib.hooks.useEvaluationForm.Interface.UseEvaluationFormReturn)

An object containing the form state and handlers.

## Throws

Will throw an error if the save operation fails.

## Example

```ts
const { values, isLoading, saveStatus, errorMessage, setFieldValue, save } = useEvaluationForm({
  initialValues: {
    informationAccuracy: 3,
    responseHelpfulness: 4,
    responseRelevance: 5,
    responseCompleteness: 4,
    conversationalQuality: 5,
    overallSatisfaction: 4,
  },
  onSave: async (values) => {
    // Save the evaluation data to the server
    return await saveEvaluationData(values);
  },
});
```
