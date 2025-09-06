[frontend](../wiki/packages) / [lib/explore/llms/openai/openai](../wiki/lib.explore.llms.openai.openai) / getOpenAiLLM

# Function: getOpenAiLLM()

> **getOpenAiLLM**(`args`): `ChatOpenAI`\<`ChatOpenAICallOptions`\>

Defined in: [apps/frontend/src/lib/explore/llms/openai/openai.ts:57](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/llms/openai/openai.ts#L57)

Creates an instance of the OpenAI language model with the specified arguments.

## Parameters

### args

`OpenAiLLMArgs`

The configuration arguments for the OpenAI model.

## Returns

`ChatOpenAI`\<`ChatOpenAICallOptions`\>

An instance of the ChatOpenAI model configured with the provided arguments.

## Throws

Throws an error if the temperature is not within the valid range of 0 to 1.

## Examples

```ts
const openAiModel = getOpenAiLLM({ model: "gpt-3.5-turbo", temperature: 0.7 });
// Now you can use openAiModel to generate text or perform other tasks.
```

```ts
// Handling invalid temperature
try {
    const invalidModel = getOpenAiLLM({ model: "gpt-3.5-turbo", temperature: 1.5 });
} catch (error) {
    console.error(error.message); // "Temperature must be between 0 and 1"
}
```

## Remarks

It is important to ensure that the temperature value is within the specified range,
as it directly affects the behavior of the model. If the temperature is set outside
of the range [0, 1], an error will be thrown to prevent misconfiguration.
