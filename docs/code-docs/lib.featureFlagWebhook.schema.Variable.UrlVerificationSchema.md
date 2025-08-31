[frontend](../wiki/packages) / [lib/featureFlagWebhook/schema](../wiki/lib.featureFlagWebhook.schema) / UrlVerificationSchema

# Variable: UrlVerificationSchema

> `const` **UrlVerificationSchema**: `ZodObject`\<\{ `challenge`: `ZodString`; `type`: `ZodLiteral`\<`"url_verification"`\>; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/featureFlagWebhook/schema.ts:51](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/lib/featureFlagWebhook/schema.ts#L51)

Schema for validating URL verification requests from Slack.

## Remarks

This schema is used when Slack sends a URL verification request to confirm
that the provided URL is valid. It expects a `type` of "url_verification"
and a `challenge` string that must be returned in the response.

## Example

```ts
const urlVerification = {
  type: "url_verification",
  challenge: "challenge_string",
};
const result = UrlVerificationSchema.parse(urlVerification);
```

## Throws

If the URL verification request does not match the expected format.
