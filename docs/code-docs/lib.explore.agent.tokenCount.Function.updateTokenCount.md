[frontend](../wiki/packages) / [lib/explore/agent/tokenCount](../wiki/lib.explore.agent.tokenCount) / updateTokenCount

# Function: updateTokenCount()

> **updateTokenCount**(`user`, `tokens`): `Promise`\<\{ `authId`: `string`; `createdAt`: `Date`; `email`: `string`; `id`: `string`; `name`: `null` \| `string`; `tokens`: `number`; `updatedAt`: `Date`; \}\>

Defined in: [apps/frontend/src/lib/explore/agent/tokenCount.ts:97](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/agent/tokenCount.ts#L97)

Updates the token count for a user by adding a specified number of tokens.

## Parameters

### user

The User object representing the user whose token count is to be updated.

#### authId

`string`

#### createdAt

`Date`

#### email

`string`

#### id

`string`

#### name

`null` \| `string`

#### tokens

`number`

#### updatedAt

`Date`

### tokens

`number`

The number of tokens to add to the user's current token count.

## Returns

`Promise`\<\{ `authId`: `string`; `createdAt`: `Date`; `email`: `string`; `id`: `string`; `name`: `null` \| `string`; `tokens`: `number`; `updatedAt`: `Date`; \}\>

A promise that resolves to the updated User object after the token count has been modified.

## Throws

If the DATABASE_URL environment variable is not set.

## Remarks

This function connects to the database and updates the user's token count by adding the specified
number of tokens to their current count. It ensures that the updated token count is persisted in
the database.

## Example

```ts
const updatedUser = await updateTokenCount(user, 5);
console.log(updatedUser.tokens); // The user's new token count after addition.
```
