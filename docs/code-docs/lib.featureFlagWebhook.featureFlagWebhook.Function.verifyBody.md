[frontend](../wiki/packages) / [lib/featureFlagWebhook/featureFlagWebhook](../wiki/lib.featureFlagWebhook.featureFlagWebhook) / verifyBody

# Function: verifyBody()

> **verifyBody**(`body`): `Promise`\<\{ `challenge`: `string`; `type`: `"url_verification"`; \} \| \{ `event`: \{ `bot_id`: `string`; `channel`: `string`; `subtype`: `"bot_message"`; `text`: `string`; `ts`: `string`; `type`: `"message"`; \}; `type`: `"event_callback"`; \}\>

Defined in: [apps/frontend/src/lib/featureFlagWebhook/featureFlagWebhook.ts:126](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/lib/featureFlagWebhook/featureFlagWebhook.ts#L126)

Validates the body of the incoming Slack request.

## Parameters

### body

`string`

The raw body of the request as a string.

## Returns

`Promise`\<\{ `challenge`: `string`; `type`: `"url_verification"`; \} \| \{ `event`: \{ `bot_id`: `string`; `channel`: `string`; `subtype`: `"bot_message"`; `text`: `string`; `ts`: `string`; `type`: `"message"`; \}; `type`: `"event_callback"`; \}\>

A promise that resolves to the validated request object.

## Throws

Throws an error if the request format is invalid.

## Example

```ts
const validatedRequest = await verifyBody(body);
if (validatedRequest.type === "url_verification") {
    // Handle URL verification
}
```
