[frontend](../wiki/packages) / [lib/logger/logger](../wiki/lib.logger.logger) / Logger

# Interface: Logger

Defined in: [apps/frontend/src/lib/logger/logger.ts:15](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L15)

Logger interface that defines the methods for logging at different levels.

## Properties

### child()

> **child**: (`obj?`) => `Logger`

Defined in: [apps/frontend/src/lib/logger/logger.ts:57](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L57)

Creates a child logger with additional context.

#### Parameters

##### obj?

`unknown`

Optional object containing additional context for the child logger.

#### Returns

`Logger`

A new Logger instance.

***

### debug()

> **debug**: (`msg`, ...`args`) => `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:42](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L42)

Logs a debug message.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`void`

***

### error()

> **error**: (`msg`, ...`args`) => `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:28](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L28)

Logs an error message.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`void`

***

### info()

> **info**: (`msg`, ...`args`) => `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:21](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L21)

Logs an informational message.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`void`

***

### level

> **level**: `string`

Defined in: [apps/frontend/src/lib/logger/logger.ts:62](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L62)

The logging level of the logger.

***

### trace()

> **trace**: (`msg`, ...`args`) => `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:50](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L50)

Logs a trace message.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`void`

#### Throws

NotImplementedError if the method is not implemented.

***

### warn()

> **warn**: (`msg`, ...`args`) => `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:35](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L35)

Logs a warning message.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`void`
