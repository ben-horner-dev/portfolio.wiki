[frontend](../wiki/packages) / [lib/explore/parsers/oracleResponseParser/oracleResponseParser](../wiki/lib.explore.parsers.oracleResponseParser.oracleResponseParser) / defaultAnswerFormatter

# Function: defaultAnswerFormatter()

> **defaultAnswerFormatter**(`result`): `string`

Defined in: [apps/frontend/src/lib/explore/parsers/oracleResponseParser/oracleResponseParser.ts:51](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/parsers/oracleResponseParser/oracleResponseParser.ts#L51)

Formats the final answer from the Oracle response.

This function processes the result object, which contains intermediate steps,
and attempts to extract the final answer. If no final answer can be found,
it returns a predefined error message. The function also handles cases where
the output might be empty or improperly formatted.

## Parameters

### result

`any`

The result object containing intermediate steps from the Oracle execution.

## Returns

`string`

A formatted string containing the final answer or an error message.

## Throws

Will log an error if JSON parsing fails and fallback to tool input is used.

## Example

```ts
const response = {
  intermediateSteps: [
    {
      actions: [
        { tool: OracleValues.FINAL_ANSWER, toolInput: { answer: "42", researchSteps: "Step 1: Analyze data." } },
      ],
      results: ['{"answer":"42","researchSteps":"Step 1: Analyze data."}'],
    },
  ],
};
const answer = defaultAnswerFormatter(response);
console.log(answer); // Outputs the formatted answer
```

## Remarks

If the result object does not contain any intermediate steps, or if the final answer
cannot be found, a default error message will be returned. This function is designed to
be resilient against missing or malformed data.
