[frontend](../wiki/packages) / [lib/explore/schema](../wiki/lib.explore.schema) / AgentConfigSchema

# Variable: AgentConfigSchema

> `const` **AgentConfigSchema**: `ZodObject`\<\{ `answerFormatters`: `ZodArray`\<`ZodObject`\<\{ `name`: `ZodString`; \}, `$strip`\>\>; `defaultAgentActionLog`: `ZodString`; `defaultErrorMessage`: `ZodString`; `embeddingModelName`: `ZodString`; `indexName`: `ZodString`; `initialTools`: `ZodArray`\<`ZodObject`\<\{ `config`: `ZodOptional`\<`ZodNullable`\<`ZodRecord`\<`ZodString`, `ZodAny`\>\>\>; `description`: `ZodString`; `name`: `ZodString`; \}, `$strip`\>\>; `langsmithUrl`: `ZodString`; `llms`: `ZodArray`\<`ZodObject`\<\{ `provider`: `ZodString`; `providerArgs`: `ZodObject`\<\{ `model`: `ZodOptional`\<`ZodString`\>; `response`: `ZodOptional`\<`ZodString`\>; `temperature`: `ZodOptional`\<`ZodNumber`\>; \}, `$strip`\>; \}, `$strip`\>\>; `maxIntermediateSteps`: `ZodNumber`; `systemPrompt`: `ZodString`; `tools`: `ZodArray`\<`ZodObject`\<\{ `config`: `ZodOptional`\<`ZodNullable`\<`ZodRecord`\<`ZodString`, `ZodAny`\>\>\>; `description`: `ZodString`; `name`: `ZodString`; \}, `$strip`\>\>; `vectorResultsTopK`: `ZodNumber`; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/explore/schema.ts:81](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/schema.ts#L81)

Schema for agent configuration.

## Remarks

This schema validates the configuration settings for an agent, including URLs, prompts,
and lists of language models and tools. It also specifies limits on the number of steps
and provides default error messages.

## Param

The URL for the Langsmith service.

## Param

The system prompt to initialize the agent.

## Param

The default log for agent actions.

## Param

An array of language model configurations.

## Param

An array of tool configurations.

## Param

An array of initial tool configurations.

## Param

The maximum number of intermediate steps allowed.

## Param

An array of answer formatter configurations.

## Param

The default error message to display.

## Param

The name of the embedding model to use.

## Param

The number of top K results to return from vector searches.

## Param

The name of the index to use for searches.
