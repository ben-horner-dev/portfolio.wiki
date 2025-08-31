[frontend](../wiki/packages) / [app/api/feature-flag-webhook/route](../wiki/app.api.feature-flag-webhook.route) / GET

# Function: GET()

> **GET**(): `Promise`\<`NextResponse`\<\{ `message`: `string`; `timestamp`: `string`; \}\>\>

Defined in: [apps/frontend/src/app/api/feature-flag-webhook/route.ts:92](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/app/api/feature-flag-webhook/route.ts#L92)

Handles incoming GET requests to the feature flag webhook endpoint.

This function responds with a JSON object indicating the health status of the
feature flag webhook endpoint. It can be used for monitoring and health checks
to ensure that the endpoint is operational.

## Returns

`Promise`\<`NextResponse`\<\{ `message`: `string`; `timestamp`: `string`; \}\>\>

A Promise that resolves to a NextResponse object containing a health
status message and a timestamp.

## Example

```ts
// Example of a successful GET request
const response = await GET();
console.log(response); // Logs the health status of the endpoint
```
