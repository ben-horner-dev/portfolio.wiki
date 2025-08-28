[frontend](../wiki/packages) / [lib/sentryWebhook](../wiki/lib.sentryWebhook) / verifySignature

# Function: verifySignature()

> **verifySignature**(`body`, `signature`, `secret`): `Promise`\<`boolean`\>

Defined in: [apps/frontend/src/lib/sentryWebhook/index.ts:143](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/sentryWebhook/index.ts#L143)

Verifies the authenticity of the Sentry webhook signature.

## Parameters

### body

`string`

The raw body of the webhook request.

### signature

`string`

The signature provided in the request headers.

### secret

`string`

The secret used to verify the signature.

## Returns

`Promise`\<`boolean`\>

A promise that resolves to a boolean indicating whether the signature is valid.

## Throws

Error if signature verification fails.

## Example

```ts
const isValid = await verifySignature(body, signature, process.env.SENTRY_CLIENT_SECRET);
```
