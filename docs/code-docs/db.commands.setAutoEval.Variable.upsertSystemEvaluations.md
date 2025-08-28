[frontend](../wiki/packages) / [db.commands.setAutoEval](../wiki/db.commands.setAutoEval) / upsertSystemEvaluations

# Variable: upsertSystemEvaluations()

> `const` **upsertSystemEvaluations**: (...`args`) => `Promise`\<\{ `agentConfigId`: `string`; `chatId`: `string`; \}\>

Defined in: [apps/frontend/src/lib/db/commands/setAutoEval.ts:107](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/db/commands/setAutoEval.ts#L107)

Upserts a system evaluation into the database.

This function attempts to insert a new system evaluation record.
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
  agentConfigId: "5678",
  chatId: "efgh",
  totalLlmTokens: 1000,
  totalLlmTime: 2.5,
  // other fields...
};
const result = await upsertSystemEvaluations(evaluation, db);
console.log(result); // { agentConfigId: "5678", chatId: "efgh" }
```
