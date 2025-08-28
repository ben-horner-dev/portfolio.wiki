[frontend](../wiki/packages) / [lib/logger/logger](../wiki/lib.logger.logger) / getLogger

# Function: getLogger()

> **getLogger**(`service`, `isProduction?`, `isServer?`): [`Logger`](../wiki/lib.logger.logger.Interface.Logger)

Defined in: [apps/frontend/src/lib/logger/logger.ts:467](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L467)

Retrieves an appropriate logger instance based on the environment.

## Parameters

### service

`string` = `DEFAULT_SERVICE`

The name of the service to be logged. Defaults to "benhorner-portfolio".

### isProduction?

`boolean`

Indicates if the environment is production. Defaults to the value of NODE_ENV.

### isServer?

`boolean`

Indicates if the environment is server-side. Defaults to whether window is undefined.

## Returns

[`Logger`](../wiki/lib.logger.logger.Interface.Logger)

A Logger instance configured for the current environment.

## Example

```ts
const logger = getLogger("my-service", true, true);
logger.info("This is an info message");
```
