[frontend](../wiki/packages) / [Instrumentation](../wiki/Instrumentation) / register

# Function: register()

> **register**(): `Promise`\<`void`\>

Defined in: [apps/frontend/src/instrumentation.ts:31](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/instrumentation.ts#L31)

Registers the appropriate Sentry configuration based on the current runtime environment.

This function checks the `NEXT_RUNTIME` environment variable to determine if the application is running in
a Node.js or Edge environment, and imports the corresponding Sentry configuration file.
It is essential to call this function during the initialization phase of your application to ensure that
Sentry is properly configured to capture errors and performance data.

## Returns

`Promise`\<`void`\>

## Async

## Throws

Throws an error if the import fails or if the runtime is not recognized.

## Example

```ts
// Call this function in your application's entry point
(async () => {
  try {
    await register();
  } catch (error) {
    console.error("Failed to register Sentry:", error);
  }
})();
```
