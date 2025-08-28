[frontend](../wiki/packages) / [db.commands.setAutoEval](../wiki/db.commands.setAutoEval) / upsertGenerationEvaluations

# Variable: upsertGenerationEvaluations()

> `const` **upsertGenerationEvaluations**: (...`args`) => `Promise`\<\{ `agentConfigId`: `string`; `chatId`: `string`; \}\>

Defined in: [apps/frontend/src/lib/db/commands/setAutoEval.ts:160](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/db/commands/setAutoEval.ts#L160)

Upserts a generation evaluation into the database.

This function attempts to insert a new generation evaluation record.
If a record with the same agentConfigId and chatId already exists, it updates the existing record
with the new values provided in the evaluation object.

## Parameters

### args

...\[`object`, [`Database`](../wiki/lib.db.types.TypeAlias.Database) \| [`ServerLessDatabase`](../wiki/lib.db.types.TypeAlias.ServerLessDatabase)\]

## Returns

`Promise`\<\{ `agentConfigId`: `string`; `chatId`: `string`; \}\>

A promise that resolves to an object containing the agentConfigId and chatId of the evaluation.

## Throws

Will throw an error if the database operation fails.

## Example

```ts
const evaluation = {
  agentConfigId: "91011",
  chatId: "ijkl",
  llmAsJudge: true,
  generatedAnswerSimilarity: 0.85,
  // other fields...
};
const result = await upsertGenerationEvaluations(evaluation, db);
console.log(result); // { agentConfigId: "91011", chatId: "ijkl" }
```
