[frontend](../wiki/packages) / [lib/explore/schema](../wiki/lib.explore.schema) / FinalAnswerSchema

# Variable: FinalAnswerSchema

> `const` **FinalAnswerSchema**: `ZodObject`\<\{ `answer`: `ZodString`; `researchSteps`: `ZodString`; `suggestQuestionOne`: `ZodString`; `suggestQuestionThree`: `ZodString`; `suggestQuestionTwo`: `ZodString`; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/explore/schema.ts:109](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/schema.ts#L109)

Schema for the final answer structure.

## Remarks

This schema defines the structure of the final answer returned to the user, including
the answer text, research steps taken, and suggested follow-up questions.

## Param

The final answer to the user's question.

## Param

A bullet point list explaining the research steps taken.

## Param

A unique suggested first next question.

## Param

A unique suggested second next question.

## Param

A unique suggested third next question.
