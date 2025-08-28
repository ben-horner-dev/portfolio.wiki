[frontend](../wiki/packages) / [app/api/sentry-webhook/route](../wiki/app.api.sentry-webhook.route) / GET

# Function: GET()

> **GET**(): `Promise`\<`NextResponse`\<\{ `message`: `string`; `timestamp`: `string`; \}\>\>

Defined in: [apps/frontend/src/app/api/sentry-webhook/route.ts:49](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/app/api/sentry-webhook/route.ts#L49)

Handles incoming GET requests to the Sentry webhook endpoint.
This function returns a JSON response indicating the health status of the Sentry webhook service.

## Returns

`Promise`\<`NextResponse`\<\{ `message`: `string`; `timestamp`: `string`; \}\>\>

A promise that resolves to a JSON response containing a health message and a timestamp.

## Example

```ts
// Example of how to call the GET endpoint
const response = await GET();
const data = await response.json();
console.log(data.message); // "Sentry webhook endpoint is healthy"
```
