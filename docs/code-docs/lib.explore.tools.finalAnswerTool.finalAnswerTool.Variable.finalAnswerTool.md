[frontend](../wiki/packages) / [lib/explore/tools/finalAnswerTool/finalAnswerTool](../wiki/lib.explore.tools.finalAnswerTool.finalAnswerTool) / finalAnswerTool

# Variable: finalAnswerTool

> `const` **finalAnswerTool**: `DynamicStructuredTool`\<`ZodObject`\<\{ `answer`: `ZodString`; `researchSteps`: `ZodString`; `suggestQuestionOne`: `ZodString`; `suggestQuestionThree`: `ZodString`; `suggestQuestionTwo`: `ZodString`; \}, `$strip`\>, `unknown`, `unknown`, `string`\>

Defined in: [apps/frontend/src/lib/explore/tools/finalAnswerTool/finalAnswerTool.ts:43](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/tools/finalAnswerTool/finalAnswerTool.ts#L43)

The final answer tool that processes input arguments and generates a structured final answer.

## Param

The properties required to generate the final answer.

## Returns

A promise that resolves to a JSON string representation of the final answer.

## Throws

Throws an error if the configuration parsing fails or if an error occurs during processing.

## Example

```ts
const answerProps = {
  answer: "The final answer is 42.",
  researchSteps: ["Step 1: Research topic", "Step 2: Analyze data"],
  suggestQuestionOne: "What is the meaning of life?",
  suggestQuestionTwo: "How do we know this?",
  suggestQuestionThree: "What are the implications?",
};

finalAnswerTool(answerProps)
  .then(result => console.log(result))
  .catch(error => console.error(error));
```
