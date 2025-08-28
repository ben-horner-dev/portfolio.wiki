[frontend](../wiki/packages) / [lib/logger/logger](../wiki/lib.logger.logger) / ServerProductionLogger

# Class: ServerProductionLogger

Defined in: [apps/frontend/src/lib/logger/logger.ts:280](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L280)

Logger implementation for server production environment using Pino.

## Extends

- `BaseLogger`

## Constructors

### Constructor

> **new ServerProductionLogger**(`pinoLogger`): `ServerProductionLogger`

Defined in: [apps/frontend/src/lib/logger/logger.ts:288](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L288)

Creates an instance of ServerProductionLogger.

#### Parameters

##### pinoLogger

`Logger`

The Pino logger instance to use for logging.

#### Returns

`ServerProductionLogger`

#### Overrides

`BaseLogger.constructor`

## Properties

### level

> **level**: `string`

Defined in: [apps/frontend/src/lib/logger/logger.ts:282](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L282)

#### Overrides

`BaseLogger.level`

## Methods

### child()

> **child**(`obj?`): [`Logger`](../wiki/lib.logger.logger.Interface.Logger)

Defined in: [apps/frontend/src/lib/logger/logger.ts:372](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L372)

Creates a child logger for the server production logger.

#### Parameters

##### obj?

`unknown`

Optional object containing additional context.

#### Returns

[`Logger`](../wiki/lib.logger.logger.Interface.Logger)

A new ServerProductionLogger instance.

#### Overrides

`BaseLogger.child`

***

### debug()

> **debug**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:344](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L344)

Logs a debug message using Pino if SENTRY_DEBUG is enabled and sends it to Sentry.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`void`

#### Overrides

`BaseLogger.debug`

***

### error()

> **error**(`msg`, ...`args`): `undefined` \| `string`

Defined in: [apps/frontend/src/lib/logger/logger.ts:314](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L314)

Logs an error message using Pino, sends it to Sentry, and logs it to the console.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`undefined` \| `string`

#### Overrides

`BaseLogger.error`

***

### formatMessage()

> `protected` **formatMessage**(`msg`, `args`): `string`

Defined in: [apps/frontend/src/lib/logger/logger.ts:132](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L132)

Formats a message and its arguments into a single string.

#### Parameters

##### msg

`unknown`

The main message.

##### args

`unknown`[]

Additional arguments.

#### Returns

`string`

A formatted string.

#### Inherited from

`BaseLogger.formatMessage`

***

### info()

> **info**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:299](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L299)

Logs an informational message using Pino and sends it to Sentry.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`void`

#### Overrides

`BaseLogger.info`

***

### trace()

> **trace**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:362](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L362)

Logs a trace message using Pino.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`void`

#### Overrides

`BaseLogger.trace`

***

### warn()

> **warn**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:329](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L329)

Logs a warning message using Pino and sends it to Sentry.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`void`

#### Overrides

`BaseLogger.warn`
