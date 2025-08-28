[frontend](../wiki/packages) / [instrumentation](../wiki/instrumentation) / register

# Function: register()

> **register**(): `Promise`\<`void`\>

Defined in: [apps/frontend/src/instrumentation.ts:34](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/instrumentation.ts#L34)

Registers the Sentry configuration based on the current runtime environment.

This function checks the `NEXT_RUNTIME` environment variable to determine
whether the application is running in a Node.js or Edge environment. It then
dynamically imports the corresponding Sentry configuration file.

## Returns

`Promise`\<`void`\>

## Remarks

This function should be called during the initialization phase of the application
to ensure that Sentry is properly configured before any error tracking occurs.

## Throws

Throws an error if the import fails or if the runtime is not recognized.

## Example

```ts
// Call this function during your application's startup
(async () => {
    try {
        await register();
    } catch (error) {
        console.error("Failed to register Sentry:", error);
    }
})();
```
