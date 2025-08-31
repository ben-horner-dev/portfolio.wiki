[frontend](../wiki/packages) / [lib/featureFlagWebhook/featureFlagWebhook](../wiki/lib.featureFlagWebhook.featureFlagWebhook) / verifyHeaders

# Function: verifyHeaders()

> **verifyHeaders**(`request`): `Promise`\<\{ `signature`: `string`; `timestamp`: `string`; \}\>

Defined in: [apps/frontend/src/lib/featureFlagWebhook/featureFlagWebhook.ts:89](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/lib/featureFlagWebhook/featureFlagWebhook.ts#L89)

Validates the headers of the incoming Slack request.

## Parameters

### request

`NextRequest`

The incoming NextRequest object from Slack.

## Returns

`Promise`\<\{ `signature`: `string`; `timestamp`: `string`; \}\>

A promise that resolves to an object containing the timestamp and signature.

## Throws

Throws an error if required headers are missing or invalid.

## Example

```ts
const { timestamp, signature } = await verifyHeaders(request);
```
