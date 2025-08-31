[frontend](../wiki/packages) / [lib/featureFlagWebhook/schema](../wiki/lib.featureFlagWebhook.schema) / SlackHeadersSchema

# Variable: SlackHeadersSchema

> `const` **SlackHeadersSchema**: `ZodObject`\<\{ `x-slack-request-timestamp`: `ZodString`; `x-slack-signature`: `ZodString`; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/featureFlagWebhook/schema.ts:29](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/lib/featureFlagWebhook/schema.ts#L29)

Schema for validating Slack headers in incoming requests.

## Remarks

This schema checks for the presence of the required headers:
- `x-slack-request-timestamp`: A timestamp of the request.
- `x-slack-signature`: A signature to verify the authenticity of the request.

## Example

```ts
const headers = {
  "x-slack-request-timestamp": "1234567890",
  "x-slack-signature": "v0=abcdef1234567890",
};
const result = SlackHeadersSchema.parse(headers);
```

## Throws

If the headers do not match the expected format.
