[frontend](../wiki/packages) / [constants](../wiki/constants-1) / TOKEN\_LIMIT

# Variable: TOKEN\_LIMIT

> `const` **TOKEN\_LIMIT**: `number`

Defined in: [apps/frontend/src/lib/constants.ts:59](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/lib/constants.ts#L59)

## Constant

TOKEN_LIMIT

## Remarks

The `TOKEN_LIMIT` constant defines the maximum number of tokens that can be used in certain operations.
It retrieves its value from the environment variable `TOKEN_LIMIT`, defaulting to 10,000 if not set.
This limit is crucial for managing resource usage and preventing overloading of services.

## Example

```ts
// Accessing the TOKEN_LIMIT constant
console.log(TOKEN_LIMIT); // Outputs the token limit value
```

## Throws

Throws an error if the environment variable is not a valid number.

## Constant
