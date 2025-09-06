[frontend](../wiki/packages) / [lib/explore/agent/tokenCount](../wiki/lib.explore.agent.tokenCount) / checkDailyTokenCount

# Function: checkDailyTokenCount()

> **checkDailyTokenCount**(`userAuthId`): `Promise`\<\{ `authId`: `string`; `createdAt`: `Date`; `email`: `string`; `id`: `string`; `name`: `null` \| `string`; `tokens`: `number`; `updatedAt`: `Date`; \}\>

Defined in: [apps/frontend/src/lib/explore/agent/tokenCount.ts:42](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/agent/tokenCount.ts#L42)

Checks the daily token count for a user and determines if they can continue using the chat service.

## Parameters

### userAuthId

`string`

The authentication ID of the user whose token count is being checked.

## Returns

`Promise`\<\{ `authId`: `string`; `createdAt`: `Date`; `email`: `string`; `id`: `string`; `name`: `null` \| `string`; `tokens`: `number`; `updatedAt`: `Date`; \}\>

A promise that resolves to the User object if the user has not exceeded their token limit.

## Throws

If the DATABASE_URL environment variable is not set.

## Throws

If the user is not found in the database.

## Throws

If the user has reached their daily token limit and cannot use the chat.

## Remarks

This function connects to the database, retrieves the user by their authentication ID,
and checks their current token count against the defined TOKEN_LIMIT. If the user has not exceeded
their limit, the function returns the user object. If the user has exceeded their limit, it checks
if the last update was more than 24 hours ago. If so, it resets the token count to zero; otherwise,
it throws an error indicating the user must wait until the next day to use the chat again.

## Example

```ts
const user = await checkDailyTokenCount("auth-id-123");
console.log(user.tokens); // The user's current token count.
```
