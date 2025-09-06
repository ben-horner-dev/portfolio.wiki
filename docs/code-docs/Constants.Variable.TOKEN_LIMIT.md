[frontend](../wiki/packages) / [Constants](../wiki/Constants) / TOKEN\_LIMIT

# Variable: TOKEN\_LIMIT

> `const` **TOKEN\_LIMIT**: `number`

Defined in: [apps/frontend/src/lib/constants.ts:56](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/constants.ts#L56)

## Constant

TOKEN_LIMIT

## Remarks

The `TOKEN_LIMIT` constant defines the maximum number of tokens allowed in the application.
It retrieves its value from the environment variable `TOKEN_LIMIT`, defaulting to 10,000 if not set.
This is crucial for controlling resource usage and preventing overloading in token-based operations.

## Example

```ts
// Accessing the TOKEN_LIMIT constant
console.log(TOKEN_LIMIT); // Outputs the token limit as an integer.
```

## Throws

Throws an error if the environment variable is set to a non-numeric value.
