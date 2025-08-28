[frontend](../wiki/packages) / [app/api/sentry-webhook/route](../wiki/app.api.sentry-webhook.route) / POST

# Function: POST()

> **POST**(`request`): `Promise`\<`NextResponse`\<\{ `message`: `string`; `success`: `boolean`; \}\> \| `NextResponse`\<\{ `error`: `string`; `timestamp`: `string`; \}\>\>

Defined in: [apps/frontend/src/app/api/sentry-webhook/route.ts:32](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/app/api/sentry-webhook/route.ts#L32)

Handles incoming POST requests to the Sentry webhook endpoint.
This function retrieves the Slack webhook URL and forwards the request to the `sentryWebhook` function.

## Parameters

### request

`NextRequest`

The incoming request object containing the Sentry webhook payload.

## Returns

`Promise`\<`NextResponse`\<\{ `message`: `string`; `success`: `boolean`; \}\> \| `NextResponse`\<\{ `error`: `string`; `timestamp`: `string`; \}\>\>

A promise that resolves to the response from the `sentryWebhook` function.

## Throws

Throws an error if the processing of the webhook fails.

## Example

```ts
// Example of how to call the POST endpoint
const response = await POST(request);
console.log(await response.json());
```
