[frontend](../wiki/packages) / [lib/featureFlagWebhook/schema](../wiki/lib.featureFlagWebhook.schema) / EnvSchema

# Variable: EnvSchema

> `const` **EnvSchema**: `ZodObject`\<\{ `SLACK_SIGNING_SECRET`: `ZodString`; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/featureFlagWebhook/schema.ts:139](https://github.com/benhorner-dev/portfolio/blob/e88ca6e54997b0828e3a95d42674c182892948cf/apps/frontend/src/lib/featureFlagWebhook/schema.ts#L139)

Schema for validating environment variables required for Slack integration.

## Remarks

This schema ensures that the `SLACK_SIGNING_SECRET` environment variable is present
and is a non-empty string. This secret is crucial for verifying the authenticity of
incoming requests from Slack.

## Example

```ts
const env = {
  SLACK_SIGNING_SECRET: "your_signing_secret",
};
const result = EnvSchema.parse(env);
```

## Throws

If the `SLACK_SIGNING_SECRET` is missing or empty.
