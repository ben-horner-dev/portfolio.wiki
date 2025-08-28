[frontend](../wiki/packages) / [db.commands.setAutoEval](../wiki/db.commands.setAutoEval) / upsertRetrievalEvaluation

# Variable: upsertRetrievalEvaluation()

> `const` **upsertRetrievalEvaluation**: (...`args`) => `Promise`\<\{ `agentConfigId`: `string`; `chatId`: `string`; \}\>

Defined in: [apps/frontend/src/lib/db/commands/setAutoEval.ts:48](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/db/commands/setAutoEval.ts#L48)

Upserts a retrieval evaluation into the database.

This function attempts to insert a new retrieval evaluation record.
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
  agentConfigId: "1234",
  chatId: "abcd",
  contextPrecision: 0.9,
  contextRecall: 0.8,
  // other fields...
};
const result = await upsertRetrievalEvaluation(evaluation, db);
console.log(result); // { agentConfigId: "1234", chatId: "abcd" }
```
