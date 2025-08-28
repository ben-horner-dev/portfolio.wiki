[frontend](../wiki/packages) / [lib/logger/logger](../wiki/lib.logger.logger) / ClientProductionLogger

# Class: ClientProductionLogger

Defined in: [apps/frontend/src/lib/logger/logger.ts:142](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L142)

Logger implementation for client production environment.

## Extends

- `BaseLogger`

## Constructors

### Constructor

> **new ClientProductionLogger**(): `ClientProductionLogger`

#### Returns

`ClientProductionLogger`

#### Inherited from

`BaseLogger.constructor`

## Properties

### level

> **level**: `LogLevelDefault` = `LogLevelDefault.INFO`

Defined in: [apps/frontend/src/lib/logger/logger.ts:143](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L143)

#### Overrides

`BaseLogger.level`

## Methods

### child()

> **child**(`_obj?`): [`Logger`](../wiki/lib.logger.logger.Interface.Logger)

Defined in: [apps/frontend/src/lib/logger/logger.ts:210](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L210)

Creates a child logger for the client production logger.

#### Parameters

##### \_obj?

`unknown`

Optional object containing additional context.

#### Returns

[`Logger`](../wiki/lib.logger.logger.Interface.Logger)

A new ClientProductionLogger instance.

#### Overrides

`BaseLogger.child`

***

### debug()

> **debug**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:193](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L193)

Logs a debug message if SENTRY_DEBUG is enabled and sends it to Sentry.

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:164](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L164)

Logs an error message, sends it to Sentry, and logs it to the console.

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:150](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L150)

Logs an informational message and sends it to Sentry.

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

> **trace**(`_`, ...`__`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:122](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L122)

Logs a trace message. Throws an error if not implemented.

#### Parameters

##### \_

`unknown`

The message to log.

##### \_\_

...`unknown`[]

Additional arguments to log.

#### Returns

`void`

#### Throws

NotImplementedError

#### Inherited from

`BaseLogger.trace`

***

### warn()

> **warn**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:179](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L179)

Logs a warning message and sends it to Sentry.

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
