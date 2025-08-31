[frontend](../wiki/packages) / [lib/featureFlagWebhook/featureFlagWebhook](../wiki/lib.featureFlagWebhook.featureFlagWebhook) / verifySlackSignature

# Function: verifySlackSignature()

> **verifySlackSignature**(`body`, `timestamp`, `signature`, `signingSecret`): `Promise`\<`boolean`\>

Defined in: [apps/frontend/src/lib/featureFlagWebhook/featureFlagWebhook.ts:40](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/lib/featureFlagWebhook/featureFlagWebhook.ts#L40)

Verifies the Slack signature to ensure the request is authentic.

## Parameters

### body

`string`

The raw body of the request as a string.

### timestamp

`string`

The timestamp from the Slack request headers.

### signature

`string`

The signature from the Slack request headers.

### signingSecret

`string`

The signing secret for your Slack app.

## Returns

`Promise`\<`boolean`\>

A promise that resolves to a boolean indicating whether the signature is valid.

## Throws

Throws an error if the timestamp is more than 5 minutes old.

## Example

```ts
const isValid = await verifySlackSignature(body, timestamp, signature, signingSecret);
if (!isValid) {
    throw new Error("Invalid signature");
}
```
