[frontend](../wiki/packages) / [middleware](../wiki/middleware) / config

# Variable: config

> `const` **config**: `object`

Defined in: [apps/frontend/src/middleware.ts:79](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/middleware.ts#L79)

Configuration object for the middleware.

This configuration specifies the path matcher for the middleware to be applied.
In this case, it matches all API routes under the `/api` path.

## Type Declaration

### matcher

> **matcher**: `string` = `"/api/:path*"`

## Example

```ts
// Example configuration usage
export const config = {
  matcher: "/api/:path*",
};
```
