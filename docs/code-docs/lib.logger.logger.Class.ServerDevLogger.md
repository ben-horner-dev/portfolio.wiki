[frontend](../wiki/packages) / [lib/logger/logger](../wiki/lib.logger.logger) / ServerDevLogger

# Class: ServerDevLogger

Defined in: [apps/frontend/src/lib/logger/logger.ts:381](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L381)

Logger implementation for server development environment.

## Extends

- `BaseLogger`

## Constructors

### Constructor

> **new ServerDevLogger**(): `ServerDevLogger`

#### Returns

`ServerDevLogger`

#### Inherited from

`BaseLogger.constructor`

## Properties

### level

> **level**: `LogLevelDefault` = `LogLevelDefault.DEBUG`

Defined in: [apps/frontend/src/lib/logger/logger.ts:382](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L382)

#### Overrides

`BaseLogger.level`

## Methods

### child()

> **child**(`_obj?`): [`Logger`](../wiki/lib.logger.logger.Interface.Logger)

Defined in: [apps/frontend/src/lib/logger/logger.ts:435](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L435)

Creates a child logger for the server development logger.

#### Parameters

##### \_obj?

`unknown`

Optional object containing additional context.

#### Returns

[`Logger`](../wiki/lib.logger.logger.Interface.Logger)

A new ServerDevLogger instance.

#### Overrides

`BaseLogger.child`

***

### debug()

> **debug**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:417](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L417)

Logs a debug message to the console.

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

> **error**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:399](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L399)

Logs an error message to the console.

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:390](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L390)

Logs an informational message to the console.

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:426](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L426)

Logs a trace message to the console.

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:408](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L408)

Logs a warning message to the console.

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
