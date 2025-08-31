[frontend](../wiki/packages) / [lib/featureFlagWebhook/featureFlagWebhook](../wiki/lib.featureFlagWebhook.featureFlagWebhook) / featureFlagWebhook

# Function: featureFlagWebhook()

> **featureFlagWebhook**(`request`): `Promise`\<`NextResponse`\<\{ `challenge`: `string`; \}\> \| `NextResponse`\<\{ `ok`: `boolean`; \}\>\>

Defined in: [apps/frontend/src/lib/featureFlagWebhook/featureFlagWebhook.ts:184](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/lib/featureFlagWebhook/featureFlagWebhook.ts#L184)

Main handler for processing the feature flag webhook from Slack.

## Parameters

### request

`NextRequest`

The incoming NextRequest object from Slack.

## Returns

`Promise`\<`NextResponse`\<\{ `challenge`: `string`; \}\> \| `NextResponse`\<\{ `ok`: `boolean`; \}\>\>

A promise that resolves to a NextResponse indicating the result of the processing.

## Throws

Throws an error if the signature is invalid.

## Example

```ts
const response = await featureFlagWebhook(request);
return response;
```
