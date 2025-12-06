[frontend](../wiki/packages) / [types](../wiki/types) / Session

# Type Alias: Session

> **Session** = `z.infer`\<*typeof* [`SessionSchema`](../wiki/lib.schema.Variable.SessionSchema)\>

Defined in: [apps/frontend/src/lib/types.ts:54](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/lib/types.ts#L54)

Represents a user session inferred from the SessionSchema.

## Remarks

This type is derived from the Zod schema defined in the SessionSchema.
It provides a structured representation of a user session, including user information and session details.

## Throws

Throws an error if the session data does not conform to the schema defined in SessionSchema.

## Example

```ts
const session: Session = {
  user: {
    id: "123",
    name: "John Doe",
    email: "john@example.com"
  },
  expires: new Date(Date.now() + 3600 * 1000) // Expires in 1 hour
};
```
