[frontend](../wiki/packages) / [types](../wiki/types) / SessionUser

# Type Alias: SessionUser

> **SessionUser** = [`Session`](../wiki/types.TypeAlias.Session)\[`"user"`\]

Defined in: [apps/frontend/src/lib/types.ts:73](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/lib/types.ts#L73)

Represents the user information extracted from a session.

## Remarks

This type extracts the `user` property from the Session type, allowing for easier access to user-specific information.
It is useful when you need to work specifically with user data without dealing with the entire session object.

## Example

```ts
const user: SessionUser = {
  id: "123",
  name: "John Doe",
  email: "john@example.com"
};
```
