[frontend](../wiki/packages) / [middleware](../wiki/middleware) / middleware

# Function: middleware()

> **middleware**(`request`): `NextResponse`\<`unknown`\>

Defined in: [apps/frontend/src/middleware.ts:48](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/middleware.ts#L48)

Middleware function that processes incoming requests and applies security headers.

This function is invoked for every API request that matches the configured routes.
It sets several security-related HTTP headers to mitigate common web vulnerabilities.
If the request is identified as a subrequest (using the `x-middleware-subrequest` header),
it responds with a 403 Forbidden status and an error message.

## Parameters

### request

`NextRequest`

The incoming request object of type `NextRequest`.

## Returns

`NextResponse`\<`unknown`\>

A `NextResponse` object that contains the modified response with security headers.

## Throws

Throws an error if the request processing fails unexpectedly.

## Examples

```ts
// Example usage in a Next.js application
import { middleware } from './middleware';

export default function handler(req, res) {
  const response = middleware(req);
  res.writeHead(response.status, response.headers);
  res.end(response.body);
}
```

```ts
// Example of a request that triggers a 403 response
const request = new NextRequest('/api/some-endpoint', {
  headers: {
    'x-middleware-subrequest': 'true',
  },
});
const response = middleware(request);
console.log(response); // { error: "Forbidden" }
```
